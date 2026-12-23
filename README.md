# qwen-gateway

Endpoint único (`qwen.ia.ime.usp.br`) para o serviço de inferência, com
load balance transparente e escolha de "nível" de modelo pelo usuário.

```
Usuários (API OpenAI-compatible)
        │
        ▼
qwen.ia.ime.usp.br     (DNS → máquina da borda; TLS via Let's Encrypt)
        │
   Traefik :443        (borda; playbook wgnann/traefik-deploy, sem Docker)
        │  HTTP interno — firewall libera :4000 só para a borda
        ▼
   VM do gateway (servidor de aplicação)
   ├── LiteLLM :4000   (balanceamento + roteamento por modelo)
   └── Postgres        (keys, usuários, limites, histórico)
        │
      ┌─┴─────────┬─────────────┐
      ▼           ▼             ▼
    5090      A6000 (VM)    V100 (VM)   ← pool "qwen4-35b"
```

- **Load balance transparente:** as entradas com `model_name: qwen4-35b`
  (5090, A6000 e V100, com pesos 3/2/1) formam um pool; o LiteLLM distribui
  com *weighted pick*, tira do ar backends que falham (cooldown) e faz
  retry/fallback automático.
- **Níveis:** usuários escolhem o modelo pelo campo `model`
  (`qwen4-35b`, futuro `deepseek-flash`, `qwen4-max`, ...). Listar os
  disponíveis: `GET /v1/models`.
- **Autenticação:** keys virtuais por usuário/time (Postgres + Admin UI);
  toda request exige `Authorization: Bearer sk-...`.
- **Escalar:** adicionar servidor = nova entrada em `model_list` + restart.

## Mapa da frota

Máquinas nomeadas pela GPU principal:

| Máquina   | Hardware                             | Estado hoje                  | Papel no serviço                                             |
|-----------|--------------------------------------|------------------------------|--------------------------------------------------------------|
| **L40S**  | 1,5 TB RAM, 2× L40S 48 GB            | vazia; vai receber PVE       | futuro `deepseek-flash`; depois tier "parrudo" (MI350P)      |
| **5090**  | Ryzen 9, 128 GB, RTX 5090 32 GB      | llama.cpp dedicado           | baseline estável do pool `qwen4-35b`; laboratório de testes  |
| **V100**  | dual Xeon 6334, 512 GB, V100 16 GB   | bare metal (Strata)          | pool com peso baixo; vira PVE antes de liberar para usuários |
| **A6000** | Threadripper, 512 GB, 2× A6000 48 GB | PVE (Strata no host)         | 2 VMs: **LLM** (Strata + A6000 #1) e **users** (A6000 #2)    |

### Decisões registradas

- **Padrão PVE na frota**: overhead medido < 5% em CPU; GPU via passthrough
  VFIO (~nativo). Ganhos: snapshots (upgrade com rollback em segundos), VMs
  gêmeas administrativas, reconstrução padronizada e garantias de recursos
  (`cpulimit`/`cpuunits`/pinagem).
- **VMs de LLM**: memória fixa (balloon desligado, mínimo = máximo),
  `cpuunits` alto, `qemu-guest-agent` instalado; na **V100**, pinar vCPU +
  memória a um único nó NUMA (o offload é limitado por banda de memória).
- **Gateway**: VM separada no servidor de aplicação (LiteLLM + Postgres;
  2–4 vCPU, 4–8 GB RAM). A borda TLS é o Traefik já operado pela equipe
  (playbook `wgnann/traefik-deploy`, binário nativo sem Docker), em
  máquina separada: o LiteLLM escuta em `GATEWAY_BIND_IP:4000` e o
  firewall libera essa porta só para a borda. Os `api_base` do
  `config.yaml` passam a ser IPs de VMs PVE.
- **Backups**: agendar `vzdump` (ou um Proxmox Backup Server) — VMs gêmeas
  descartáveis não substituem backup de verdade.
- **DeepSeek (motor na L40S)**: decidir pelo formato do modelo — só GGUF →
  llama.cpp; safetensors/HF → vLLM. Se a L40S migrar para MI350P antes
  disso, confirmar suporte ROCm à MI350 no stack escolhido (backlog).
- **Assistente**: consome inference de um backend via rede; trocar de
  backend é uma linha de config, sem implicação de infra.

## Arquivos

| Arquivo                | Papel                                              |
|------------------------|----------------------------------------------------|
| `config.yaml`          | Backends, pools por modelo, políticas de roteamento |
| `docker-compose.yml`   | LiteLLM Proxy + Postgres                           |
| `traefik/qwen.yml`     | Config dinâmica da borda → copiar para `/etc/traefik/dynamic/` |
| `.env.example`         | Segredos + IP de bind → copiar para `.env` (não versionar o `.env`) |

## Setup

Envolve duas máquinas: a **VM do gateway** (este diretório) e a
**máquina da borda** (Traefik via playbook Ansible `wgnann/traefik-deploy`).

### VM do gateway (LiteLLM + Postgres)

Requisitos: Ubuntu 22.04+/Debian 12+, Docker, acesso de rede aos backends.

```bash
# 1. Docker
curl -fsSL https://get.docker.com | sudo sh

# 2. Deploy
cp .env.example .env    # defina POSTGRES_PASSWORD, LITELLM_MASTER_KEY
                        # e GATEWAY_BIND_IP (IP interno desta VM)
docker compose up -d    # o LiteLLM roda as migrações do banco no primeiro boot

# 3. Firewall: :4000 apenas para a máquina da borda; nada mais entra
sudo ufw allow from <IP_TRAEFIK> to any port 4000 proto tcp
sudo ufw enable
```

### Máquina da borda (Traefik)

O playbook `wgnann/traefik-deploy` já instala o Traefik nativo (sem Docker)
com Let's Encrypt via HTTP challenge. Para este serviço, basta a config
dinâmica:

```bash
# o file provider está com watch: true — não precisa reiniciar o Traefik
sudo cp traefik/qwen.yml /etc/traefik/dynamic/qwen.yml
```

## DNS

Criar registro `qwen` na zona `ime.usp.br`:

- **A** `qwen.ia.ime.usp.br` → IP da **máquina da borda** (a que roda o
  Traefik), público ou interno conforme o alcance desejado.

O Traefik emite/renova o Let's Encrypt sozinho via HTTP challenge — exige
que a porta 80 da borda seja alcançável publicamente (para o cenário
intermediário de acesso só interno, ver abaixo).

## Acesso restrito (primeiro momento: túnel de rede interna)

O HTTP challenge exige a porta 80 pública na borda. Se a janela inicial for
de acesso só interno:

- **DNS-01** (se a zona `ime.usp.br` suportar API/plugin): o certificado
  sai sem expor portas; ou
- certificado próprio (CA institucional) entregue pelo file provider
  (`tls.certificates`).

O registro DNS `qwen` pode apontar para o IP interno (DNS interno da
instituição) ou os usuários acessam via `ssh -L` para a borda. Quando a
borda for publicada, o fluxo padrão do playbook resolve o TLS sozinho.

## Configurar os backends

1. Descubra o nome de modelo que cada backend anuncia:
   ```bash
   curl http://<IP_BACKEND>:8080/v1/models
   ```
2. Ajuste `model:` (e `api_base:`) de cada entrada em `config.yaml`.
   Alternativa: configurar um alias no próprio backend para que todos
   reportem o mesmo nome.
3. `docker compose restart litellm`

**Dica de segurança:** se possível, restrinja nos backends (firewall) o
acesso às portas 8080 apenas ao IP da VM do gateway, para forçar o uso do
endpoint único.

## Uso

```bash
# Nível padrão (pool Qwen4 35B A3B) — a key virtual é obtida com o admin
curl https://qwen.ia.ime.usp.br/v1/chat/completions \
  -H "Authorization: Bearer sk-SUA-KEY-VIRTUAL" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen4-35b",
    "messages": [{"role": "user", "content": "Olá!"}]
  }'

# Níveis futuros (exemplo)
#   "model": "deepseek-flash"   (quando o DeepSeek ficar pronto na L40S)
#   "model": "qwen4-max"        (L40S pós-upgrade para MI350P)
```

Funciona com qualquer cliente OpenAI-compatible (openai-python, LangChain,
codex, etc.): `base_url` = `https://qwen.ia.ime.usp.br/v1` e a key virtual
como `api_key`. Streaming (SSE) funciona normalmente.

## Autenticação e administração (keys por usuário)

Toda request exige uma key no header `Authorization: Bearer sk-...`.
Existem dois tipos de credencial:

- **Master key** (`LITELLM_MASTER_KEY`, definida no `.env`): credencial de
  **administração** — senha do Admin UI e da API administrativa. Guarde-a
  como senha mestra; quem a possui controla tudo.
- **Keys virtuais** (`sk-...`, uma por usuário/time): o que as pessoas usam
  no dia a dia. Criadas no Admin UI ou via API.

### Admin UI

Acesse o endereço do gateway (ex.: `https://qwen.ia.ime.usp.br`) num
navegador e faça login com a master key. Nele você:

- cria **usuários** e **times** (ex.: um time por grupo de pesquisa);
- gera **keys** com: modelos permitidos (controle de "nível": a key do
  aluno só conhece `qwen4-35b`; a do grupo de pesquisa também `qwen4-max`),
  rate limits (RPM/TPM), expiração e budget;
- acompanha **uso**: tokens, latência e gasto por key/usuário/time;
- **revoga** keys na hora (pela UI ou `/key/delete`).

### Criar key pela API (sem UI)

```bash
curl -X POST https://qwen.ia.ime.usp.br/key/generate \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "models": ["qwen4-35b"],
    "rpm_limit": 60,
    "duration": "90d"
  }'
```

### Observações

- **Budgets** são calculados em USD com preços de mercado por token. Para
  serviço interno sem cobrança, prefira **rate limits (RPM/TPM)** como
  cota, ou defina um preço nominal por modelo via `model_info`.
- **Backup do banco** (keys e histórico de uso):

  ```bash
  docker exec litellm_db pg_dump -U litellm litellm | gzip \
    > "litellm-$(date +%F).sql.gz"
  ```

- **Superfície administrativa:** Admin UI e endpoints `/key/*`, `/user/*`,
  `/team/*` ficam no mesmo endereço público, protegidos pela master key.
  Para endurecer, o Traefik permite um router separado com o middleware
  `ipAllowList` restringindo esses caminhos a redes administrativas.

## Operações do dia a dia

```bash
docker compose ps                    # status
docker logs -f litellm               # logs
docker compose restart litellm       # aplicar mudança no config.yaml
curl http://<IP_DA_VM>:4000/health/liveliness   # health do gateway
curl http://<IP_DA_VM>:4000/v1/models           # modelos/níveis disponíveis
```

## Evolução futura

- **Métricas:** LiteLLM expõe métricas Prometheus (`litellm_settings:
  callbacks: ["prometheus"]`) para dashboards/Grafana.
- **Novos backends/níveis:** ver "Configurar os backends" acima — uma
  entrada por servidor no `model_list`.
