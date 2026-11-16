---
title: Ambiente de trabalho
domain: infraestrutura-e-integracoes
type: referencia
status: current
source: verificado em 15 e 16/11/2026 por comandos no host
updated_at: 2026-11-16
last_verified_at: 2026-11-16
sensitivity: interna
---

# Ambiente de trabalho

**Verificado em 15 e 16/11/2026:**
- Host Windows 11 chamado NIKE, com WSL2 Ubuntu (usuário `nike`). Git, nginx e gitleaks instalados no Ubuntu; o Ubuntu não tem `gh` nem login no GitHub.
- Hermes Agent v0.23.1 instalado no Windows (pasta de dados `C:\Users\NIKE\AppData\Local\hermes`).

**Dito pelo Carlos (não verificado):** o Hermes que importa roda no Ubuntu do WSL, em `~/.hermes`, com o pack inicial v2 (SOUL, USER, MEMORY e 3 skills). Esta base fica em `~/carloscostaprev-base` dentro do WSL, nunca em `/mnt/c`.

**Regras:** só o Hermes fala com o Carlos; chaves e `.env` ele mesmo edita; nunca no chat; banco só local.
