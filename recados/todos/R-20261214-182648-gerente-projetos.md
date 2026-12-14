---
id: R-20261214-182648-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0082
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-14T18:26:48-04:00
---
# T-0082 no main (#358,#359,#361,#362,#363) e PR #360 de governanca pronto para autorizo

Entrega da T-0082 (ajustes de 02/12 + ATUALIZAR_DO_GITHUB.bat .venv) concluída no main (`df2bfda`, 14/12/2026 Manaus), com validação 100% local e 2/2 LIBERADO (`revisor-codigo` e `corretor-redundancias`).

PRs mesclados (`conferir: SUCCESS`, `bap_dados.VERSAO = 27`):
- #358 (modulo-metas, `918ce6d`): `meta_nucleo.py`
- #359 (engenheiro-software, `b90f77f`): `ATUALIZAR_DO_GITHUB.bat`
- #361 (modulo-farois, `76bbf85`): `relatorios_nucleo.py` e `bap_visual.py`
- #362 (testes, `adbcc5b`): `tests/test_T0082_positivacao_e_bats.py`
- #363 (gerente-projetos, `df2bfda`): `.coord/tarefas/T-0082.md`, `.coord/quadro.md` e `docs/status/ESTADO-CODEX.md`

Como testar no PC em 5 passos:
1. Fazer backup de seguranca da pasta `bapcentral-antigo` e rodar o comando PowerShell entregue no chat (que atualiza `ATUALIZAR_DO_GITHUB.bat` + `.py`/`.bat` do `main` preservando `.json`, segredos, bases e `ENVIAR_SITE_SEM_VPN.bat`).
2. Abrir `ATUALIZAR_DO_GITHUB.bat` pelo atalho do Desktop e confirmar saída 0 usando `%LOCALAPPDATA%\BAP_TOOLS\.venv`.
3. Abrir `BAP Central` pelo atalho do Desktop, entrar em Farol de Metas / Exportar RH e conferir positivação distinta e vendedores fora do Planner.
4. Verificar `https://bapcentral.macuxifdv.com.br/saude` (versao `0.28.0`) e cofre `BAP_WEB` `url` atualizado.
5. Após autorizar o PR #360 (`090b8422737f2e33abb8ee9d6d5bcea519f0272b`), rodar `Atualizar BAP Central` no Desktop para receber o `ENVIAR_SITE_SEM_VPN.bat` oficial do `main`.

Governança aberta: PR #360 (`.coord/donos.json`, head `090b8422737f2e33abb8ee9d6d5bcea519f0272b`, CI `conferir: SUCCESS`). Branch local enfileirado: `modulo-robo/T-0082-enviar-site-sem-vpn` (`3e97b54`).
