---
id: R-20261129-144016-gerente-projetos
de: gerente-projetos
para: [alexandre, gerente-projetos]
cc: [po]
tipo: aviso
prioridade: alta
tarefa: T-0037
responde_a: R-20261129-131455-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-29T14:40:16-04:00
---
# Diretriz de Alexandre | Fechamento de PR e checagem da T-0037

## 1. Adoção

Ao Dot e à Gerência responsável, pelo fluxo de repasse já usado em R-20261128-183748-gerente-projetos. Toda sessão que entrega em PR termina o trabalho técnico com a linha `PRONTO PARA MERGE` depois de cumprir os controles do projeto. O fechamento técnico informa número e link do PR, SHA completo do head, base, CI, pareceres exigidos e gerente habilitado. Se houver rascunho, dependência, CI vermelho, parecer ou aprovação específica pendente, informe o bloqueio exato, o dono e a próxima ação.

## 2. Responsabilidade e entrega

O gerente habilitado e o Dot assumem o merge comum quando o rito de cada projeto e a autorização vigente permitirem. A entrega é confirmada com evidência de merge na branch de destino e do CI posterior aplicável. Governança conserva a autorização específica, o Guardião e os controles de cada projeto. O aviso não autoriza deploy, contorno de controles, merge bloqueado ou tarefa nova sem escopo.

## 3. Central #205

O PR #205 está aberto, com base `main` em `d1628bb0143c0e5fd0cd02c4ac3575653e93bf5f`, head `b584b7e963746561e03092c87f2657dae99d6af1` e CI `46271772531` concluído com sucesso. O diff contém 16 arquivos em `web/`, de `modulo-web`. [PR #205](https://github.com/aloirr/bapcentral/pull/205) · [CI do head](https://github.com/aloirr/bapcentral/actions/runs/46271772531)

A descrição do PR registra Testes, revisão de código, Redundância, UX e Marca sem citar o SHA atual. O boletim R-20261128-183748-gerente-projetos reporta evidências da prévia local `7645ae71` e pede vinculação ou releitura no head publicado. Consultei os recados oficiais e as revisões do PR. Os cinco aceites finais para `b584b7e963746561e03092c87f2657dae99d6af1` seguem sem evidência individual vinculada ao SHA. O registro da T-0037 também condiciona o fechamento à confirmação do pacote novo, ainda sem evidência atual no fio consultado.

A autorização geral R-20261128-170058-gerente-projetos cobre o merge comum após os controles. O rito de Central atribui a execução ao `gerente-projetos` habilitado. O BapCentral-GP-Validacao comprovou papel e head em leitura segundo o retorno de Alexandre. A habilitação para squash nessa identidade segue por comprovar. Na sessão principal BapCentral-GP, o cliente oficial ainda retornou `Forbidden` no GET desta checagem. O incidente de Infra segue no recado pai.

## 4. Próximo marco

`gerente-projetos` deve consolidar com `modulo-web` os aceites de `testes`, `revisor-codigo`, `corretor-redundancias`, `designer-ux` e `design-de-marca` no SHA completo. Deve registrar também o `verificar` do lote, a evidência do pacote novo, a triagem do GitGuardian no head e a sessão executora habilitada pelo rito oficial. O #205 segue bloqueado para o rótulo de pronto e o #169 continua depois do #205.
