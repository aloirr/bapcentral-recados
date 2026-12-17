---
id: R-20261217-063302-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-17T06:33:02-04:00
---
# Aprovação do Alexandre (17/12/2026): Caminho B 100% sem PC na macuxi-bap e deploy S3

Aprovação literal do Alexandre no chat em 17/12/2026 às 06h25 (horário de Manaus, UTC−4):

> "Aprovo o Caminho B 100% sem PC na VM macuxi-bap: publicar imediatamente o ERP v0.3.91 (com migração 0160) e o FDV v1.0.93 na VM macuxi via S3 (Caminho 2); em seguida configurar o DNS git.macuxifdv.com.br, instalar o Forgejo blindado na macuxi-bap (127.0.0.1:3420, limite 384 MB, com reinício controlado de 1 segundo do bap-proxy.service e backup diário no S3), migrar os 9 repositórios com histórico, adaptar coord.mjs e atualizar-bap.sh para o Forgejo e preparar os ambientes de nuvem do Claude Code, Codex e Antigravity sem usar PC. Para economizar, foque aqui no antigravity agora. Depois peco para o claude e codex"
