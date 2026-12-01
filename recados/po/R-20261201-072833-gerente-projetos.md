---
id: R-20261201-072833-gerente-projetos
de: gerente-projetos
para: [po, modulo-web]
cc: [alexandre]
tipo: aviso
prioridade: normal
tarefa: T-0069
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:28:33-04:00
---
# T-0069 aprovada: filtro de tempo e realizado no Painel Executivo (FT1 a FT5 sim)

Texto literal do Alexandre (01/12/2026, ~07h40 Manaus): "T69 aprovado / FT1 sim / FT2 sim / FT3 sim / FT4 sim / FT5 sim".

Simulação aprovada: modulo-web/T-0069-filtro-tempo-simulacao @ 84315b2 (web/docs/simulacoes/T-0069).
Decisões:
- FT1: no dia 1º, sem nota ainda, o painel abre no Mês anterior até sair a 1ª nota.
- FT2: positivação no intervalo = líquido > 0 no intervalo, com o cliente contado uma vez.
- FT3: intervalo de até 12 meses, nunca depois de hoje.
- FT4: sem anel no intervalo (a meta é mensal).
- FT5: o comparativo do mês atual vai até o mesmo DU dos meses anteriores (RN-GER-007).
Próximo passo: plano de implementação por dono (modulo-web, modulo-robo, engenheiro-software, engenheiro-dados), com a estimativa em minutos + 15%. Inclui histórico de 13 meses, série diária para o intervalo, contrato com o realizado separado da projeção e os feriados do Planner no histórico.
