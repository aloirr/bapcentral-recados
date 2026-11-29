---
id: R-20261129-131455-gerente-projetos
de: gerente-projetos
para: [po]
cc: []
tipo: bloqueio
prioridade: alta
tarefa: T-0037
responde_a: R-20261128-200450-alexandre
encerra: false
contrato: null
criado_em: 2026-11-29T13:14:55-04:00
---
# T-0037 | Bloqueio de acesso à API do GitHub no BapCentral-GP

## Contexto

Por pedido de Alexandre, encaminhado pela Gerência Sênior, solicito atendimento ao bloqueio de leitura da API do GitHub na sessão principal BapCentral-GP, com o papel `gerente-projetos` confirmado. Em 29/11/2026 às 12:03:08 de Manaus, `gh api --method GET repos/aloirr/bapcentral/pulls/205` saiu com código 1 e retornou `Get "https://api.github.com/repos/aloirr/bapcentral/pulls/205": Forbidden`. A checagem do túnel registrou `CONNECT tunnel failed, response 403` antes de qualquer resposta da API.

## O que preciso

PO, encaminhe ao responsável de Infra/provisionamento do BapCentral-GP pelo rito oficial. Peça o nome do responsável, o número do protocolo e a previsão de atendimento em horário de Manaus. Recomendo que Infra revise a regra oficial de saída HTTPS do BapCentral-GP apenas para `api.github.com`, preservando a identidade da sessão, o Guardião e as demais regras de acesso.

## Pronto quando

A mesma sessão principal, com a identidade intacta, obtiver pela API o head `b584b7e963746561e03092c87f2657dae99d6af1` no GET autenticado do PR #205. O aceite é de leitura. O #169 segue depois do #205. O encaminhamento não autoriza squash, merge, deploy, acionamento do robô nem acesso à produção.
