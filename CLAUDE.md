# MoneyPrinterTurbo — checkout homelab-ai

> **Setup montado (Fases 1–4 do plano).** Roteiro/decisões em **`SETUP-NOTES.md`**.
> Plano original: `~/homelab-ai/docs/superpowers/plans/2026-08-29-moneyprinterturbo-setup.md`.

## Subir / usar

```bash
cd /home/fabiano/AI/MoneyPrinterTurbo
cp config.homelab.toml config.toml     # 1ª vez — depois preencha pexels_api_keys
docker compose up -d                    # webui :8501, api :8081 (só 127.0.0.1)
```

- **WebUI:** http://127.0.0.1:8501 · **API:** http://127.0.0.1:8081/docs
- `docker-compose.override.yml` (versionado) põe a API em `:8081` (o `:8080` é do SearXNG),
  liga os contêineres à rede `docker_default` do homelab p/ falar com `ollama:11434`,
  limita 6 GB e usa mirrors oficiais no build.
- `config.toml` e `.pexels-key` são **gitignored** — a chave Pexels nunca é versionada.
  A base commitada é `config.homelab.toml` (placeholder no lugar da chave).

## O que é este diretório

`/home/fabiano/AI/MoneyPrinterTurbo` — irmão de `~/AI/ComfyUI` e `~/AI/ollama`, **fora** do
repo `homelab-ai`. Clone de `harry0703/MoneyPrinterTurbo` (MIT, branch `main`), com fork
próprio em `fabianobr/MoneyPrinterTurbo` guardando o overlay do homelab.

## O homelab-ai e seus serviços

Repo de infra em **`/home/fabiano/homelab-ai`** (público no GitHub: `fabianobr/homelab-ai`).
Leia o `CLAUDE.md` dele antes de mexer na stack. Stack via
`docker compose --env-file homelab.env -f infra/docker/docker-compose.yml` (env-file é
`homelab.env` na raiz, **não** `.env`).

Serviços de pé agora (todos em `127.0.0.1`, atrás de profile):

| Serviço | Host | De dentro de container | Profile |
|---|---|---|---|
| Ollama | `http://127.0.0.1:11434` | `http://ollama:11434` | `media-pipeline` |
| LiteLLM (gateway) | `http://127.0.0.1:4000` | `http://litellm:4000` | `optional` |
| ComfyUI | `http://127.0.0.1:8188` | `http://comfyui:8188` | `media-pipeline` |
| n8n | `http://127.0.0.1:5678` | `http://n8n:5678` | `optional` |
| SearXNG | `http://127.0.0.1:8080` | — | `optional` |
| open-webui | `http://127.0.0.1:3000` | — | `interactive` |

**`:8080` do host já é do SearXNG** — a API do MPT (`:8080` interno) não pode publicar nessa
porta no host. Ver Fase 2b do plano.

Modelos Ollama: conferir na hora com `curl -s http://localhost:11434/api/tags`.
Hoje: `qwen3.8:27b-mtp-q4_K_M`.

## Restrições desta máquina

- **Sem TTY: `sudo` falha.** Passo de root → entregue o comando pro usuário rodar (`! comando`).
- **Automação de browser não alcança `127.0.0.1`** — validar WebUI por `curl`/logs, não browser.
- **Arquivos dentro de container são de root** — editar via `docker exec`.
- **RAM apertada** (~26/29 GB) e **disco em 81%**. Render MoviePy+FFmpeg é pesado:
  `max_concurrent_tasks = 1`, limite de memória no serviço, e política de retenção de MP4.
- **Antes de commitar no `homelab-ai`:** `pre-commit run --all-files` (gitleaks; repo público).
  `pre-commit` está em `~/.venvs/tools/bin` (fora do PATH).
- **GPU:** RTX 5060 Ti 16 GB compartilhada com ComfyUI/Ollama. O MPT no modo `subtitle_provider=edge`
  (default) **não** usa GPU — manter assim na v1.

## Convenções ao tocar o homelab-ai

Commits em PT-BR, conventional commits. Serviço/porta/profile novo entra no **mesmo commit**
em: `CLAUDE.md` (mapa + tabela de portas), `infra/SERVICES.md`, `README.md`, seção "Portas
nunca expostas", e `docs/moneyprinterturbo.md` (a criar).

## Contexto de origem

Diagnóstico de viabilidade que motivou este trabalho:
`https://claude.ai/code/artifact/1f73bf19-8504-497e-9f03-a8215f237e3d`
