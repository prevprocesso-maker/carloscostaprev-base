---
title: Central de Operações
domain: infraestrutura-e-integracoes
type: integracao
status: current
source: verificado em 15/11/2026 (curl, ss, git)
updated_at: 2026-11-16
last_verified_at: 2026-11-16
sensitivity: interna
---

# Central de Operações

- **O que é:** página inicial local para indexar dashboards, relatórios, conteúdos, pesquisas, demandas, módulos, tarefas, acompanhamentos e rotinas. Hoje só tem a página de boas-vindas; as seções estão vazias.
- **Onde:** pasta `~/central_operacoes_hermes` no WSL; repositório privado `prevprocesso-maker/central_operacoes_hermes`.
- **Como roda:** nginx de usuário, sem sudo, escutando só em `127.0.0.1:8080`, com basic auth (usuário `carloscostaprev`). `scripts/serve.sh start|stop|reload`.
- **Credencial:** fora do repositório.
- **Verificado:** sem login responde 401 e com login 200; ETag em tudo; `no-cache, must-revalidate` em `css/`, `js/` e `data/`.
- **Limites:** não sobe sozinha com o Windows; design é uma aproximação do estilo Meta (o Carlos não mandou o link do design).
- **Regra:** a central nunca recebe dado de cliente.
