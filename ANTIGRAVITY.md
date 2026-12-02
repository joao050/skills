# Engineering Craft for Google Antigravity

> **Attribution & Non-Endorsement (MIT License):**  
> This repository is a community fork of **[mattpocock/skills](https://github.com/mattpocock/skills)** (Copyright (c) 2026 Matt Pocock, MIT License), adding a curated, conflict-free **Google Antigravity plugin** at [`plugins/engineering-craft/`](./plugins/engineering-craft/). All upstream directories (`skills/`, `.claude-plugin/`, `docs/`, `scripts/`) remain untouched so upstream updates merge cleanly. Not officially endorsed by Matt Pocock.

---

## 🇬🇧 English Guide

### Why a Curated Antigravity Plugin?

Google Antigravity already includes built-in workflows such as `/grill-me`, `/plan`, `/compact`, `generative_ui`, and the `research` subagent. Loading all ~30 upstream Claude Code skills directly causes trigger collisions, references non-existent Claude tools (`Call the Skill tool`), and shells out to OS `$TMPDIR` openers blocked by the terminal sandbox.

[`plugins/engineering-craft/`](./plugins/engineering-craft/) packages the highest-leverage engineering disciplines adapted natively for Antigravity:

1. **`grill-with-docs`** — Multi-round frontier design interview that builds `GLOSSARY.md` and `docs/adr/` inline.
2. **`to-spec`** — Synthesizes design discussions into seam-first specifications (`docs/specs/<slug>.md`) with zero tracker lock-in.
3. **`tdd`** — Vertical-slice *Red -> Green -> Refactor* loop at agreed public seams (`pytest`, `vitest`, `jest`, etc.).
4. **`improve-codebase-architecture`** — Surveys hotspots for shallow modules and renders sandbox-safe Mermaid artifacts + standalone HTML before/after reports.
5. **`domain-modeling`** & **`codebase-design`** — Reusable ubiquitous-language and deep-module design primitives.

### Token-Smart & Universal Workspace Support

- Works **out of the box** on any repository with zero setup.
- If your project includes `PROJECT_MAP.md`, `PROJECT_TASKS.md`, `GEMINI.md`, or `.agent/rules/`, the skills automatically detect them for surgical, low-token navigation, sensitive-file protection, and backlog synchronization.

### Installation (30 Seconds)

#### Option A — Global Installation via `plugins.json` (Recommended: easy `git pull` updates)

1. Clone this repository anywhere on your machine:
   ```bash
   git clone https://github.com/joao050/skills.git ~/antigravity-plugins/skills
   ```
2. Add its `plugins` directory to `~/.gemini/config/plugins.json`:
   ```json
   {
     "entries": [
       { "path": "~/antigravity-plugins/skills/plugins" }
     ]
   }
   ```

#### Option B — Direct Copy into Global Plugins Directory

Copy `plugins/engineering-craft` directly into `~/.gemini/config/plugins/engineering-craft`. It will appear automatically in Antigravity's **Customizations -> Plugins** UI where you can toggle it on or off live.

---

## 🇧🇷 Guia em Português (pt-BR)

### O que este fork entrega para o Google Antigravity?

Este fork preserva 100% dos arquivos originais de **[mattpocock/skills](https://github.com/mattpocock/skills)** (facilitando `git merge upstream/main` sem conflitos) e adiciona em [`plugins/engineering-craft/`](./plugins/engineering-craft/) um **Plugin Nativo para o Google Antigravity**, contendo 6 skills cirúrgicas sem colisão com comandos nativos (`/grill-me`, `/plan`, `/compact`):

- **`grill-with-docs`**: Sabatina de arquitetura em árvore de decisão que já constrói e atualiza o `GLOSSARY.md` e ADRs (`docs/adr/`) em tempo real.
- **`to-spec`**: Transforma o alinhamento da conversa em especificação formal orientada a costuras de teste (*seams*) em `docs/specs/<slug>.md` (integrando automaticamente ao `PROJECT_TASKS.md` se existir no projeto!).
- **`tdd`**: Ciclo disciplinado *Red -> Green -> Refactor* em fatias verticais curtas (`pytest`, `vitest`, `jest`, etc.), respeitando regras pedagógicas como *Zero Caixa-Preta*.
- **`improve-codebase-architecture`**: Identifica módulos rasos (*shallow modules*) e vazamentos de acoplamento, gerando artefato visual Mermaid + relatório HTML standalone seguro para o sandbox do Antigravity.
- **`domain-modeling`** e **`codebase-design`**: Vocabulário e templates de base para *Deep Modules* (John Ousterhout) e modelagem de domínio.

### Instalação Rápida

1. Clone o repositório:
   ```bash
   git clone https://github.com/joao050/skills.git ~/antigravity-plugins/skills
   ```
2. Registre o caminho da pasta `plugins` em `~/.gemini/config/plugins.json` (ou copie a pasta `plugins/engineering-craft` para `~/.gemini/config/plugins/engineering-craft`). O plugin aparecerá imediatamente na aba **Customizations** do Antigravity!
