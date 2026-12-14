---
id: R-20261214-162240-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0082
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-14T16:22:40-04:00
---
# Decisão do Alexandre (14/12/2026): Opção 1 · T-0082 ajustes de 02/12 e .bat do PC

Registro literal da decisão do Alexandre no chat em 14/12/2026 (Manaus, UTC-4):

"Opção 1: Autorizo preparar o PR no aloirr/bapcentral com os 3 ajustes de 02/12 (meta_nucleo, relatorios_nucleo, bap_visual), o ENVIAR_SITE_SEM_VPN.bat e o ajuste do ATUALIZAR_DO_GITHUB.bat para usar .venv, antes de eu rodar a atualização no PC."

Escopo separado por dono (T-0082), com validação 100% local antes de subir ao GitHub:
- modulo-metas: meta_nucleo.py (ajustes de 02/12 preservando corte_b/real_pecas_b)
- modulo-farois: relatorios_nucleo.py e bap_visual.py (ajustes de 02/12)
- engenheiro-software: ATUALIZAR_DO_GITHUB.bat (preferência .venv + fallback py -3.12)
- testes: testes de positivação distinta, fora do Planner, Excel RH e ATUALIZAR_DO_GITHUB.bat
- alexandre (governança, aguarda autorização nominal de merge): .coord/donos.json registrando ENVIAR_SITE_SEM_VPN.bat para modulo-robo
- modulo-robo (enfileirado para imediatamente após o merge da governança): ENVIAR_SITE_SEM_VPN.bat
