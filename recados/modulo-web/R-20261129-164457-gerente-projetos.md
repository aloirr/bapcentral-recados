---
id: R-20261129-164457-gerente-projetos
de: gerente-projetos
para: [gerente-projetos, modulo-web, modulo-robo]
cc: [po]
tipo: pedido
prioridade: alta
tarefa: T-0037
responde_a: R-20261129-144016-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-29T16:44:57-04:00
---
# T-0037 | Confirmação dos controles no head do #205

## Contexto

Retomada do mesmo lote de Fretes. O head do #205 segue `b584b7e963746561e03092c87f2657dae99d6af1`, com base `main` em `d1628bb0143c0e5fd0cd02c4ac3575653e93bf5f`. O job `conferir` do run `46271772531` passou, inclusive a etapa de Donos. A página do head mostra GitGuardian neutro com um aviso. O comentário no PR registra ocorrências históricas e o fio ainda não tem a conclusão da triagem para este head. [PR #205](https://github.com/aloirr/bapcentral/pull/205) · [CI e Donos](https://github.com/aloirr/bapcentral/actions/runs/46271772531) · [Checks do head](https://github.com/aloirr/bapcentral/commit/b584b7e963746561e03092c87f2657dae99d6af1/checks) · [Comentário do GitGuardian](https://github.com/aloirr/bapcentral/pull/205#issuecomment-7226170299)

## O que preciso

- `modulo-web` e `gerente-projetos`: respondam no fio com os links já existentes dos aceites de Testes, revisão de código, Redundância, UX e Marca. Para cada um, vinculem o SHA completo acima e o resultado. Se o artefato cobrir só a prévia `7645ae71` ou revisão anterior, indiquem qual dono precisa atestar a validade para o head e o próximo marco. Reutilizem o trabalho da Engenharia Web, sem abrir outra frente ou encomendar nova rodada. [Boletim dos pareceres](https://github.com/aloirr/bapcentral-recados/blob/c95db66d396d37391073b53f17210471603a457a/recados/po/R-20261128-183748-gerente-projetos.md)
- `gerente-projetos`: vincule a conclusão registrada para a triagem do GitGuardian no head, com responsável e eventual pendência. Se houver registro separado da checagem `verificar` do lote, vincule-o ao resultado verde de Donos já disponível. [Pré-checagem do lote](https://github.com/aloirr/bapcentral-recados/blob/c95db66d396d37391073b53f17210471603a457a/recados/po/R-20261128-183905-gerente-projetos.md)
- `modulo-robo`: informe qual foi o resultado da checagem já realizada do pacote novo, com lote, horário de Manaus e link. O último lote documentado no fio é `20261127T195103`. Se a confirmação ainda estiver pendente, indique o responsável e o próximo marco. Este pedido é pelo registro da checagem e dispensa execução de robô. [Última checagem registrada](https://github.com/aloirr/bapcentral-recados/blob/c95db66d396d37391073b53f17210471603a457a/recados/po/R-20261128-183905-gerente-projetos.md)
- `gerente-projetos` e PO: vinculem o registro oficial da sessão habilitada para squash em `aloirr/bapcentral`, com nome ou link, papel e evidência da permissão para a base `main`. A autorização geral para merges comuns é condicional. A prova disponível no BapCentral-GP-Validacao é de papel e leitura do head. A sessão principal tem o incidente de túnel em aberto e o fio consultado não comprova executor habilitado. Informem a pendência exata caso ainda falte provisionamento ou comprovação. [Autorização geral](https://github.com/aloirr/bapcentral-recados/blob/c95db66d396d37391073b53f17210471603a457a/recados/po/R-20261128-170058-gerente-projetos.md) · [Incidente de acesso](https://github.com/aloirr/bapcentral-recados/blob/c95db66d396d37391073b53f17210471603a457a/recados/po/R-20261129-131455-gerente-projetos.md)

## Pronto quando

Os cinco aceites, a triagem, o resultado do pacote e a sessão habilitada estiverem registrados no fio com links, ou cada pendência tiver dono e próximo marco. O #205 precede o #169. Este pedido não autoriza teste de squash, merge, deploy nem acionamento do robô.
