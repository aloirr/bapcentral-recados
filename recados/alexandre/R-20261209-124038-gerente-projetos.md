---
id: R-20261209-124038-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T12:40:38-04:00
---
# T-0072 (RN-SAL-001) e T-0073 (Orçamento 2027 · BAP DISTRIBUIÇÃO, web 0.27.0) entregues no main

Em 09/12/2026 12h40 (Manaus):
Entregues no main com CI conferir verde (1 PR por dono):
- T-0072 (RN-SAL-001): PR #330 (4010a59, modulo-farois) + PR #332 (04efb2d, testes — 7/7 verdes). Corrige R$ TABELA e % DESC. de forma determinística em relatorios_nucleo.py sem corte arbitrário em 15,05% e mantendo bap_dados.VERSAO = 27.
- T-0073 (Orçamento 2027 · BAP DISTRIBUIÇÃO, web 0.27.0): PR #331 (fc30930, modulo-web), 4/4 pareceres LIBERADO em 1366/1920/390 px (revisor-codigo, corretor-redundancias, designer-ux, design-de-marca).

Como testar em 5 passos:
1. Acesse a BAP Central Web como admin e abra Diretoria > Orçamento 2027 (/orcamento-2027); confirme que outros perfis não veem o item e recebem 403.
2. Confira na faixa verde os 4 KPIs (Orçado APR 2027 R$ 2.250.751, Realizado 2026 + proj. R$ 2.887.650, Plano Operacional 2027 e % sobre Receita Líquida sem CNPJs internos nem conta 000040).
3. Teste os filtros de risco/folga e busca textual na matriz contábil (19 contas APR + 4 rubricas de Trade/Marketing) e os 5 macroblocos.
4. No rodapé fixo, teste 'Aplicar realocação recomendada', 'Simular 20p + 16 carros', 'Original APR (sem ajuste)', 'Exportar CSV' e 'Copiar pauta p/ APR'; salve travas com teto APR ativo.
5. Para a T-0072 (RN-SAL-001), após a rotina diária das 06h30 no notebook do robô (ou no próximo pacote gerado com relatorios_nucleo.py atualizado), confira no Farol de Saldo e no Painel Executivo o cartão Desconto comercial sem a distorção acima de 15% e à vista.
