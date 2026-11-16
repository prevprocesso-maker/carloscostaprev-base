---
title: MarketingPrev
domain: projetos
type: projeto
status: current
source: repo prevprocesso-maker/marketing-prev (README lido em 15/11/2026)
updated_at: 2026-11-16
last_verified_at: 2026-11-16
sensitivity: interna
---

# MarketingPrev

- **O que é:** central de marketing de conteúdo para os dois sites: gera, revisa, agenda e publica conteúdo. Uso local, single-tenant, sem login (proteção só nas rotas `/api/*`).
- **Stack (README):** Next.js 16, React 19, PostgreSQL no Supabase (projeto separado do SistemaPrev) com Prisma, SDK da Anthropic; publicação por HTML estático gravado no repositório do site e deploy no Cloudflare Pages; escuta só em `127.0.0.1:3003`.
- **Repositório:** `prevprocesso-maker/marketing-prev` (privado).
- **Estado:** não consta como marco do plano do ciclo; sem status verificado nesta base.
- **Regras:** todo texto gerado segue [as regras de marketing e OAB](../marketing-e-conteudo/regras-de-marketing-e-oab.md).
