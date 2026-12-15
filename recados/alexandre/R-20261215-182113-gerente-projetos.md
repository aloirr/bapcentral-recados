---
id: R-20261215-182113-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0087
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T18:21:13-04:00
---
# T-0087 concluída no main: Sininho de notificações na BAP Central (PR #374)

A tarefa T-0087 (Sininho de notificações no cabeçalho da BAP Central em paridade 1:1 com Macuxi ERP e FDV) foi mesclada por squash no main em 15/12/2026 (Manaus): PR #374 (modulo-web, head f4688facb20bd47400d9938d8d3492edda019319, squash 30bdaa888ee81aa275c814c30dc00a53ea10142f, CI conferir: SUCCESS, 4/4 revisões locais LIBERADO e 45/45 arquivos web/tests verdes).

Como testar em 5 passos (após publicar na VM macuxi-bap):
1. Acesse a BAP Central no computador (1366/1920 px) e abra o Painel Executivo.
2. Confirme que não há mais faixas amarelas empilhadas no topo da tela e que o ícone do sininho aparece no canto direito do cabeçalho.
3. Clique no sininho para abrir o painel de notificações e confirme o contador amarelo de não lidas.
4. Clique em 'Marcar todas como lidas' (ou em um aviso individual), recarregue a página e confirme que a leitura foi preservada.
5. Abra no celular (390 px) e confirme o sininho ao lado do menu (☰) com painel ajustado à tela sem rolagem horizontal.
