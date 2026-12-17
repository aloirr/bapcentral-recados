---
id: R-20261217-062201-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-17T06:22:01-04:00
---
# Diretriz do Alexandre (17/12/2026): Caminho B 100% sem PC na VM macuxi-bap

Pedido literal do Alexandre no chat em 17/12/2026 às 06h18 (horário de Manaus, UTC−4):

> "Analise se consigo o caminho B sem ter que usar PC . Quero tudo pelo claude code, codex e antigravity E outro detalhe a maquina sera a macuxi-bap."

Resumo da análise técnica concluída pelo gerente-projetos:
- Viabilidade confirmada (SIM): Caminho B 100% sem PC é viável nos 3 agentes de nuvem (Antigravity, Codex Cloud via Default environment reutilizável sem repositório GitHub + domínio permitido/secret HTTPS, e Claude Code Cloud via opção "No repository / Start from scratch" + Cloud Environment com Network Secret para `git.macuxifdv.com.br`).
- Máquina escolhida (`macuxi-bap`): o Forgejo (`127.0.0.1:3420`, `MemoryMax=384M`, ~120–150 MB RAM) cabe com segurança ao lado de Central, Catálogo, Placas, Visitas e Arturo, exposto via `bap-proxy.service` (Caddy 2.6.2 + filtro Cloudflare `@fora`) em `https://git.macuxifdv.com.br`, com backup criptografado no S3 e pacotes pesados (>100 MB) permanecendo no S3, enquanto builds e testes pesados rodam nas VMs gratuitas das nuvens dos 3 agentes (zero carga de CI na `macuxi-bap`).
