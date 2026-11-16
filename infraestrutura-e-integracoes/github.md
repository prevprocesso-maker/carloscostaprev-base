---
title: GitHub
domain: infraestrutura-e-integracoes
type: integracao
status: current
source: gh auth status e gh repo list em 15/11/2026
updated_at: 2026-11-16
last_verified_at: 2026-11-16
sensitivity: interna
---

# GitHub

- **Conta:** `prevprocesso-maker`. Login do `gh` feito no Windows (credencial no cofre do sistema; nunca impressa).
- **Push a partir do WSL:** o WSL não tem login. O push usa o token do `gh` do Windows passado por cabeçalho HTTP em tempo de execução, sem gravar o token em arquivo ou no remoto.
- **Repositórios privados relevantes:** CarlosCostaPrev-Sistema, sistemaprev, marketing-prev, CarlosCostaPrev, carloscostaprev-jarvis, fabrica-de-videos, alexandredelrio-site, central_operacoes_hermes, carloscostaprev-base. Outros repositórios (muitos públicos, de estudo ou de terceiros) não foram documentados.
- **Regra:** nunca push sem aprovação do Carlos; antes do push, varredura de segredos e de padrões de dado de cliente.
