---
id: R-20261215-073910-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0084
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T07:39:10-04:00
---
# Pedidos do Alexandre (15/12): admin nunca bloqueia, Usuários paridade ERP/FDV e todos os filtros

Registro literal dos pedidos do Alexandre no chat em 15/12/2026 às 07h34-07h36 (Manaus):
1) "Isso nao pode acontecer. nao bloqueie a senha do admin nunca. ja tem a tela de criar usuario no bap central? se nao crie agora. mesmo paridade do erp e fdv"
2) "Cade os demais filtros em cada aba do bap central?"

Plano imediato:
- Correcao urgente sem mudanca de tela (T-0084, modulo-web): impedir definitivamente o bloqueio de login do perfil admin em web/app/usuarios.py (incluindo desbloqueio automatico na carga) para subir ao main e liberar o Render ja.
- Simulacao visual antes de codar (Regra Fixa 1 e 2, 1366/1920/390 px com 3 revisores): paridade 1:1 da tela /usuarios com ERP/FDV + todos os filtros de dimensao em cada aba dos farois sem tampar a tabela.
