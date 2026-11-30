---
id: R-20261130-170910-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0066
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T17:09:10-04:00
---
# T-0066: BAP_RECADOS_LEITURA_TOKEN criado no Render

## Contexto
Chat do Alexandre, 30/11/2026, ~17h10 Manaus, literal: 'TK1 feito'.

## O que preciso / o que mudou
O Alexandre criou a variável BAP_RECADOS_LEITURA_TOKEN no serviço bap-central do Render (token fine-grained, Contents: read, só no bapcentral-recados). O deploy do #274 (web 0.20.0) saiu às 16h55.

## Pronto quando
Conferir no próximo uso do Retomar que o recado é lido; se não for, o Render pode precisar de um redeploy para ler a variável nova.
