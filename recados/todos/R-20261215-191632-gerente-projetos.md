---
id: R-20261215-191632-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0088
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T19:16:32-04:00
---
# T-0088 concluída na VM macuxi-bap: BAP Central e Catálogo BAP atualizados no ar (run #49671618918)

Merge de governança do PR #375 concluído no main (98f250e2cbb9916a9b4619dd00ee387a6e0d8750) e operação atualizar-bap executada com sucesso na VM macuxi-bap (run #49671618918, ~1m50s).

Revisões publicadas em /opt/bap/atual (dados em /var/lib/bap/*, configs em /etc/bap/* e release anterior integralmente preservados):
- BAP Central + Visitas: 30bdaa888ee81aa275c814c30dc00a53ea10142f (Usuários paridade ERP/FDV + admin protegido, todos os filtros em cada aba e Sininho de notificações T-0087)
- Catálogo BAP: f906ff618847eecf23a593e117dc592487327cb4 (Pesquisa do Estoque T-0061 igual à de Produtos, com /api/placas/veiculo)
- Placas: d49fc9523c2b70ec7728fb19e3306081d2b8de6d

Saúde local (8101/8102/8103), HTTPS via Caddy e duplo fechamento do firewall SSH confirmados no run #49671618918.

Como testar em 5 passos:
1. Abra https://bapcentral.macuxifdv.com.br e faça login (admin).
2. No Painel Executivo, confirme o sininho de notificações no cabeçalho sem faixas amarelas empilhadas.
3. Abra a tela Usuários e confirme o layout em paridade ERP/FDV e o botão '+ Novo usuário' abrindo popup.
4. Abra qualquer farol com múltiplas abas (ex.: Faturamento) e confirme todos os filtros de dimensão em cada aba.
5. Abra https://bapcatalogo.macuxifdv.com.br, entre na aba Estoque e confirme a pesquisa idêntica à de Produtos (incluindo busca por placa e filtros).
