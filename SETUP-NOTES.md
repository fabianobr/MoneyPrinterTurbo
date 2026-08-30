# SETUP-NOTES — decisões tomadas durante a montagem

Scratchpad da sessão que executa o plano
(`~/homelab-ai/docs/superpowers/plans/2026-08-29-moneyprinterturbo-setup.md`).
Registrar aqui as escolhas dos pontos em aberto, para a próxima sessão não readivinhar.

## Fase 1 — feita (2026-08-29)

- `.git` do upstream trazido por `git clone --depth 1` (branch `main`), `CLAUDE.md` e
  `SETUP-NOTES.md` preservados. `git checkout -- .` restaurou os arquivos rastreados.
- `.git/info/exclude` agora ignora `CLAUDE.md` e `SETUP-NOTES.md`.
- **Clone é shallow (`--depth 1`)** — só o commit fixado tem history. `git fetch --unshallow`
  se precisar de history. Não dar `git pull` sem revisar diff.

## Mudança de rumo (decisão do usuário, 2026-08-29)

**Não** tocar no `homelab-ai` público (Fase 2/5 do plano ficam suspensas). A estrutura de
deploy vive **aqui**, com git local do próprio MPT. Depois decidir se vira fork próprio do MPT.

Arquivos nossos, todos em `.git/info/exclude`:
- `docker-compose.override.yml` — overlay (merge automático com o compose do MPT)
- `config.toml` — copiado de `config.example.toml`, gitignored pelo upstream
- `.pexels-key` — chave Pexels (nunca versionar)
- `CLAUDE.md`, `SETUP-NOTES.md`

Subir:
```
cd /home/fabiano/AI/MoneyPrinterTurbo
docker compose up -d --build          # webui:8501, api:8081
```
`docker compose config` valida o merge (OK em 2026-08-29).

## Pontos em aberto — decididos

- [x] Commit do MPT fixado: `eb8c237` ("feat(material): add native Seedance provider")
- [x] Porta da API MPT no host: **`127.0.0.1:8081`** (`:8080` é do SearXNG). `!override` no
  `ports:` do serviço `api` no override.
- [x] API publicada na v1? **sim**, em `:8081` (WebUI em `:8501`).
- [x] Ollama acessado via: **`http://ollama:11434/v1`** — containers entram na rede externa
  `docker_default` (rede do compose do homelab) via `networks: [default, homelab]`.
  Formato `/v1` = default OpenAI-compat do MPT (`get_default_ollama_base_url`).
- [x] `depends_on: ollama` no serviço? **não** — Ollama é de outro compose; o profile daqui
  sobe sozinho. Ollama já roda como container `ollama` (restart unless-stopped).
- [x] Limite de memória do serviço: **`mem_limit: 6g`** por serviço (chute; máquina com
  ~2 GB livres + 26 GB swap livre no momento). **Ajustar com `docker stats` num render real.**
- [x] Modelo Ollama: **`llama3:latest`** (8B, 4.7 GB, `tools`, **sem `thinking`**).
  - `qwen3.8:27b-mtp-q4_K_M`: **inviável** — só ~6 GB dos ~20 GB entram na VRAM (ComfyUI
    ocupa ~8 GB dos 16 GB), offload parcial → lento + tem `thinking` e o cliente OpenAI do
    MPT não passa `timeout`, então a request **pendura** indefinidamente (>300 s, sem erro).
  - `llama3.2:latest` (3B): roteiro OK em ~4 s, mas **falha no estágio `terms`** — não
    devolve JSON array puro; MPT tenta 5x e aborta a task (`failed to generate video terms`).
  - `llama3:latest` (8B): roteiro **e** `terms` OK. `POST /api/v1/terms` → array válido.
    Regra: modelo **sem `thinking`**, bom em instruction-following/JSON, que caiba nos
    ~7 GB livres de VRAM. Se precisar de mais qualidade, testar `qwen3.5:latest` (tem
    thinking — vigiar timeout) ou os `*:cloud` do Ollota (precisam de auth ollama.com).
- [x] `subtitle_provider`: **edge** (default; sem GPU).
- [x] `max_concurrent_tasks`: **1**.
- [ ] Avaliação da voz TTS PT-BR: `________` (Fase 4)
- [ ] Timing de legenda: `________` (Fase 4)
- [ ] Política de retenção de MP4: `________` (definir junto da Fase 6; `weekly-disk-guardian`
  não apaga nada sozinho)

## Fase 4 — FEITA (2026-08-29) ✅

Primeiro vídeo PT-BR gerado e validado. `task_id=ec099c2e-a476-4306-a3c4-07b0c6687c5c`.

- `docker compose up -d --build` — imagens construídas com mirrors oficiais, containers `Up`.
- `curl :8501/_stcore/health` → 200; `:8081/docs` → 200; container resolve `ollama:11434`.
- Chave Pexels em `pexels_api_keys` do `config.toml` (`.pexels-key` guarda o valor cru).
- Pipeline completo via `POST /api/v1/videos` (subject PT-BR, `video_language=pt-BR`,
  `voice_name=pt-BR-FranciscaNeural-Female`, 9:16, `video_clip_duration=4`):
  - roteiro (llama3) ✅ · terms (llama3) ✅ · 5 clipes Pexels baixados ✅
  - TTS edge PT-BR (Francisca), `audio.mp3` 19 s ✅
  - `subtitle.srt` PT-BR, timing casando com o áudio ✅
  - `final-1.mp4`: **1080x1920, h264+aac, 18.3 s, 9.3 MB — abre OK** ✅
  - saída em `storage/tasks/<task_id>/final-1.mp4` (dir é de root/container, mas legível).

### Pontos que faltavam — preenchidos

- [x] Voz TTS PT-BR (edge, `pt-BR-FranciscaNeural`): inteligível e natural o suficiente p/ v1.
  Vozes edge PT-BR disponíveis: `FranciscaNeural`, `AntonioNeural`, `ThalitaNeural`.
  **Não** justifica investir em TTS local (Chatterbox) agora.
- [x] Timing de legenda: sincronia aceitável no modo `edge` (SRT derivado do próprio TTS).
  Não precisa de `subtitle_provider=whisper` p/ v1.
- [x] `mem_limit`: render terminou sem chegar perto de 6 GB (API idle pós-render: ~180 MB;
  o pico do MoviePy não foi capturado, mas 6 GB tem folga p/ clipe curto 9:16). Rever se
  for gerar vídeos longos / 16:9 / vários `video_count`.
- [ ] Política de retenção de MP4: **ainda a definir** (Fase 6). `storage/tasks/` e
  `storage/cache_videos/` crescem sem limpeza automática; disco já em 81%.

### A vigiar

- O container `webui` (Streamlit) saiu com `Exited (0)` "Stopping..." duas vezes logo após
  editar o `config.toml` (o volume `./:/MoneyPrinterTurbo` faz o Streamlit ver a mudança e
  recarregar). Depois de subir de novo ficou estável (health 200 > 1 min). Se repetir, pôr
  `--server.fileWatcherType=none` no `command` do serviço `webui` no override, ou parar de
  editar o config com o container de pé. A **API** não tem esse problema.

## Próximos passos (Fases 5 e 6 — NÃO feitas nesta sessão)

- **Fase 5** — documentar no `homelab-ai`: suspensa por decisão do usuário (deploy é local).
  Se um dia entrar no homelab: `docs/moneyprinterturbo.md` + tabelas de porta/profile.
- **Fase 6** — agente autônomo (`agents/mpt-video/`): só se provar valor. Inclui a política
  de retenção de MP4 explícita.
- Decidir se cria **fork próprio do MPT** (a pergunta que ficou em aberto no Q1 do usuário).
- Reavaliar modelo do roteiro se quiser mais qualidade editorial (llama3 8B é o mínimo viável).
