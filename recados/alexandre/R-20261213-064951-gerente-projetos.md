---
id: R-20261213-064951-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-13T06:49:51-04:00
---
# Auditoria 12/12/2026: PRs #343 e #342 mesclados no main (ec5931c)

Concluídos no main de aloirr/bapcentral (13/12/2026 06h49 Manaus) após CI conferir verde e 4/4 pareceres LIBERADO:
- PR #343 (d59953d, testes): alinha test_T0066_paridade_recado.py para usar pausa ativa MAXIMA_SENHA quando DADO_PESSOAL não pausa (1B-01).
- PR #342 (ec5931c, modulo-web): destrava pausa legada DADO_PESSOAL (1B-01), saúde do pacote (1B-02) e elimina overflow horizontal em 390px nos Parâmetros (1B-03).

Como testar em 5 passos:
1. Acesse a BAP Central Web após o deploy da nova build do main (ec5931c).
2. Em Visitas / Cadastros, confirme que não há mais pausa indevida por DADO_PESSOAL.
3. Confira /saude validando saúde do pacote (1B-02).
4. Abra Parâmetros em 390px (celular) e confirme 0px de rolagem horizontal e barra de ações fixa no rodapé.
5. Confirme no log do CI que tests/ e web/tests passaram 100% no head ec5931c.
