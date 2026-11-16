---
title: Matriz de gatilhos de atualização
domain: processos-e-skills
type: processo
status: current
source: decisão do Carlos em 16/11/2026
updated_at: 2026-11-16
last_verified_at: 2026-11-16
sensitivity: interna
---

# Matriz de gatilhos

| Gatilho | O que atualizar |
|---|---|
| Novo projeto ou mudança de arquitetura | nota do projeto em `projetos/`, infraestrutura e índices |
| Nova integração | `infraestrutura-e-integracoes/`: finalidade, fonte oficial, estado, autenticação sem segredo, permissões, teste feito |
| Decisão do Carlos | nota datada em `decisoes/` e o estado vigente na nota canônica |
| Novo processo recorrente | documentar em `processos-e-skills/` e avaliar criar uma skill |
| Mudança de rotina ou estudos | criar o domínio `rotina-e-estudos` quando houver material |
| Correção do Carlos | investigar a origem, corrigir a fonte canônica, preservar o histórico |
| Dado de cliente aparece | não gravar; pedir reenvio só com apelido |
| Dado temporário, log ou tarefa pontual | fica na sessão ou no Trello |

Só entra fato durável e validado (Regra 3). A atualização acontece no mesmo fluxo em que a mudança é confirmada, seguida de commit e, com aprovação, push.
