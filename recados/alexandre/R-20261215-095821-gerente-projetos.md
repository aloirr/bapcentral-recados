---
id: R-20261215-095821-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0085
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T09:58:21-04:00
---
# T-0085 entregue no main: Usuários (paridade ERP/FDV) e todos os filtros nas abas

T-0085 concluida no main (PR #370 commit e36966f07af514dac5aac9fe3f09f82dd9b15d2f + docs/quadro PR #371 commit 9698b9c8e1d3d4b713953248a8965c2f9c8bb92c, CI conferir verde, 4/4 LIBERADO revisor-codigo, corretor-redundancias, designer-ux e design-de-marca, 1.130/1.130 testes web e Playwright 1366/1920/680/390 px com 0 px de overflow). Auto-deploy web do Render disparado pelo main. Como testar em 5 passos: 1) Aguardar ~2 min o auto-deploy do Render e conferir /saude no site; 2) Entrar como admin e abrir Usuarios (/usuarios), conferindo a paridade ERP/FDV e o botao + Novo abrindo popup sobre a lista; 3) Usar Acoes para editar Dados, liberar Farois ou trocar Senha (confirmando nome opcional e trava que protege o proprio usuario e o ultimo admin); 4) Abrir as abas dos farois e testar os filtros de dimensao derivados automaticamente da grade sem duplicar UF nem exibir campos vazios; 5) Conferir no celular (390 px) a janela em folha com <- Voltar e o menu de acoes sem cortar a tabela. Simulacao da T-0086 (Sininho de Notificacoes) pronta e revisada 3/3 LIBERADO aguardando aprovacao.
