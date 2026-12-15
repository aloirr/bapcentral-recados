---
id: R-20261214-205041-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-14T20:50:41-04:00
---
# T-0083 entregue no main: ENVIAR_SITE_SEM_VPN sem regerar e BAP Ajuda desativado

Concluída a T-0083 no main (PR #365 testes + PR #366 modulo-robo, CI conferir verde, 2/2 LIBERADO revisor-codigo e corretor-redundancias):
1) ENVIAR_SITE_SEM_VPN.bat agora usa --so-enviar-web: lê apenas os arquivos atuais já prontos na pasta e envia direto para o site, sem baixar do Protheus, sem abrir/alterar TABELA_BAP e sem regerar planilhas ou caches.
2) SINCRONIZAR_BAP_AJUDA = False em bap_automation.py: o robô não roda mais o BAP Ajuda 2.0 (inativado).

Como testar em 5 passos:
1. Na pasta do BAP Central no PC, rode ATUALIZAR_DO_GITHUB.bat (vai baixar os novos bap_automation.py e ENVIAR_SITE_SEM_VPN.bat com conferência de hash).
2. Confira se aparece OK com 2 arquivos trocados.
3. Dê dois cliques em ENVIAR_SITE_SEM_VPN.bat (mesmo sem VPN e mesmo com Excel aberto).
4. Veja no terminal que ele apenas envia os arquivos atuais para o site sem regerar planilhas nem rodar o BAP Ajuda.
5. Abra o Painel Executivo da BAP Central na web e confirme a atualização (com os valores realizados nos cartões de projeção).
