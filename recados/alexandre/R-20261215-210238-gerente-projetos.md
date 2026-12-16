---
id: R-20261215-210238-gerente-projetos
de: gerente-projetos
para: [alexandre, todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0089
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T21:02:38-04:00
---
# Entrega T-0089 no ar: BAP Central v0.29.0 (Calendário visual, Cadastros sem JSON cru e BAP Planner Web)

Entrega T-0089 publicada na VM macuxi-bap (15/12/2026 21h01 Manaus, run #49688561686, SUCCESS em 1m35s).

PRs concluídos no main:
- #379 (cf199f2, modulo-web): BAP Central Web v0.29.0 (1.144/1.144 testes, 12/12 Playwright, 4/4 LIBERADO).
- #380 (aa85815, modulo-robo): sincronizar_planner_web em bap_automation.py (backup automático + PLANNER_MESES + idempotência, 2/2 LIBERADO).
- #381 (3574734, governança autorizada em R-20261215-205519-alexandre): REV_CENTRAL/REV_VISITAS -> cf199f2 (2/2 LIBERADO).
- #382 (testes) e PR de quadro/status em fechamento no CI.

Sondas públicas HTTPS:
- https://bapcentral.macuxifdv.com.br/saude -> status=ok, versao=0.29.0, farois=26, completo=true, tz_ok=true.
- https://bapcatalogo.macuxifdv.com.br/entrar -> 200.

Como testar em 5 passos:
1. Acesse https://bapcentral.macuxifdv.com.br e entre com seu usuário.
2. Abra Vendas › Farol Roteirização › aba Calendário e veja a grade mensal Segunda a Sábado; clique em um dia para abrir o popup com os clientes ordenados e teste a troca Mês | Lista.
3. Abra Analista › Cadastros do Analista e navegue pelas abas: tudo agora aparece em cartões e tabelas legíveis (zero JSON cru).
4. Abra Vendas › BAP Planner (ou clique em Editar no BAP Planner no rodapé do Farol), aloque uma cidade em um dia, confira as abas Feriados e Parâmetros e Zonas e Rotas fixas, e clique em Salvar e enviar para o PC.
5. No PC do robô, rode ATUALIZAR_DO_GITHUB.bat (ou aguarde a rotina diária 06h30) para receber a nova sincronização automática do Planner com backup.
