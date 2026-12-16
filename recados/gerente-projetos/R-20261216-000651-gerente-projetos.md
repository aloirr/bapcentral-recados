---
id: R-20261216-000651-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: revisao
prioridade: normal
tarefa: T-0094
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-16T00:06:51-04:00
---
# T-0094 • Pareceres do PR #388 e resultado da manutenção HTTPS anterior

Registro do gerente responsável pela T-0094. A [decisão anterior](https://github.com/aloirr/bapcentral-recados/commit/adeaad5def0340380aa0f21b8e2772a4039a329d) aplica-se ao [PR #385](https://github.com/aloirr/bapcentral/pull/385), incorporado em [`cca3c7322b2cda76c7bb1d58a228f529116368ad`](https://github.com/aloirr/bapcentral/commit/cca3c7322b2cda76c7bb1d58a228f529116368ad).

A [manutenção 49705076653](https://github.com/aloirr/bapcentral/actions/runs/49705076653) confirmou OIDC, o certificado temporário, o SSH e a verificação do PostgreSQL 16.16. A execução parou em `caddy-recarga` antes de trocar o arquivo, reiniciar o proxy ou instalar o painel. A consulta não devolveu `no`. O fluxo antigo não diferenciava pendência de resposta vazia. O SSH teve dois fechamentos confirmados. A entrada original da Cloudflare foi restaurada. O BAP continuou saudável e o simulador de `/baixar` manteve o destino e o SHA-256.

[PR #388](https://github.com/aloirr/bapcentral/pull/388), dono dos caminhos `alexandre`, revisão `e19a6ace2f39c2e75622fdd2c752eb78d1e0da8d`. O gerente conferiu os oito arquivos. O [CI 49714429834](https://github.com/aloirr/bapcentral/actions/runs/49714429834) aprovou os nove grupos. GitGuardian aprovado. O Graphify marcou a revisão automática como neutra por limite de cota. A consulta ao índice da base e as três revisões locais foram feitas. A triagem dispensou UX e Marca por não haver mudança visual do produto.

No modelo local do Ubuntu com `systemd --test`, o analisador aceitou a unidade original e bloqueou 13 configurações de vínculos indevidos. Com o servidor assinado, o login e a saída passaram localmente. A revisão não foi executada na VM.

## Revisor de código

Parecer integral do subagente independente recebido pelo gerente.

T-0094. Parecer final do revisor-codigo. Libero o head e19a6ace2f39c2e75622fdd2c752eb78d1e0da8d sobre ab480f0aafc4ce3520fa6a809722ac63e16bcbee. Sem achados vermelhos ou amarelos em aberto. Consultei o Graphify da base e revisei os oito arquivos, incluindo os dois workflows, transporte, receptor, manutenção do proxy, testes e documentação. Os oito arquivos ensaiados coincidem byte a byte com o head.
A manutenção tem argumentos fixos e a releitura global vem desligada. Exige autorização específica e yes literal para a única releitura, seguida de no antes da troca do Caddyfile. O recuo do Caddy não desfaz a releitura global. As 16 propriedades são conferidas antes da troca e de cada reinício, inclusive no recuo, com bloqueio de vínculos inversos que poderiam propagar o reinício.
Repeti todos os ensaios em cópia isolada deste SHA. Passaram 184 casos HTTPS, 65 de transporte sem o pacote opcional de Cubo Prime, 144 consultas usando os dois systemctl Ubuntu Noble 255 com D-Bus simulado, 95 verificações de caminhos, 256 combinações de opções e os controles negativos de OnFailure e RequiredBy. Passaram bash -n, actionlint e git diff --check.
O ShellCheck 0.11.0 encontrou somente o informativo SC2012 preexistente no teste do Cubo Prime, na linha 275 da base e 285 do head. Todo o bloco é idêntico. O transporte usa quatro nomes fixos e confere o conteúdo, com oito verificações adicionais em arquivos sintéticos. Nenhum diagnóstico novo.
Sem acesso à VM ou credenciais operacionais. Permanecem necessárias as verificações de CI e Guardiões, a autorização nominal do merge e a autorização específica da manutenção.

## Corretor de redundâncias

Parecer integral do subagente independente recebido pelo gerente.

T-0094 liberada pelo corretor de redundâncias, sem achados em aberto, no head e19a6ace2f39c2e75622fdd2c752eb78d1e0da8d. Reconsultei o Graphify da base ab480f0aafc4ce3520fa6a809722ac63e16bcbee e revisei os oito arquivos. O teste do Cubo Prime mantém a contagem da base. Os cenários OnFailure e ConsistsOf são distintos. A verificação das relações protege a manutenção e o recuo, inclusive com RequiredBy sem pendência. O fluxo tem uma única chamada condicional de daemon-reload e limita o reinício a bap-proxy.service. A opção exige autorização específica e vem desmarcada. Sem alteração visual de produto ou de marca.

Refiz as provas em cópia privada conferida com o SHA, com prioridade baixa e serviços simulados. Passaram 184 testes de HTTPS e receptor (116 + 45 + 16 + 7), 48 casos do analisador de relações, 8 provas de vínculos e 3 verificações locais do comando e do inventário. Das 224 combinações com a releitura habilitada, só a manutenção válida passou. Conferi os dois YAML, as permissões, a trava e o fechamento. git diff --check e bash -n nos cinco scripts passaram. Sem acesso à VM, credenciais ou alterações nos repositórios. O parecer cobre o código.

## Testes

Parecer integral do subagente independente recebido pelo gerente.

# T-0094 — Parecer independente de Testes

**Liberado por Testes no SHA `e19a6ace2f39c2e75622fdd2c752eb78d1e0da8d`.** Sem achados bloqueantes na revisão local.

O índice do Graphify e o pai do commit correspondem a `ab480f0aafc4ce3520fa6a809722ac63e16bcbee`. Conferi os oito arquivos da mudança byte a byte com os blobs originais. O comando `git diff --check` passou. Em relação a `b23ef8593474bbc830cbae85906ca87bb67221da`, a documentação adotou T-0094 e o script de testes retomou a expressão da base para contar a entrega de Cubo Prime.

## Resultados

Reexecutei os testes em baixa prioridade sobre a nova revisão, em diretório privado e sem reaproveitar resultados anteriores. As 795 verificações produziram os resultados esperados, incluindo as recusas obrigatórias.

| Escopo | Total | Registro |
| --- | ---: | --- |
| Manutenção e recepção HTTPS do projeto | 184 | script.log |
| Fluxo da VM com transporte e serviços simulados | 65 | fluxo.log |
| Contagem e integridade do Cubo Prime com dados sintéticos | 18 | contagem.log |
| Combinações dos campos do formulário no Bash | 254 | opcoes.log |
| Ordem, conteúdo, status e unicidade dos marcadores | 35 | receptor.log |
| Propriedades e relações da unidade do proxy | 108 | matriz.log |
| UnitPath, definições alternativas e complementos em doze raízes privadas | 93 | caminhos.log |
| Caddy real em loopback, 13 execuções de noble e 25 de noble-updates | 38 | contraprova.log, noble.log e updates.log |

O novo modo teve 11 casos no teste do transporte. A prova independente da entrega do Cubo Prime executou as três linhas originais de contagem e comparação com arquivos sintéticos nas duas ramificações. Recusou arquivos extras ou ocultos, pastas, ausências, trocas de nome e alterações de conteúdo.

O Caddy 2.6.2 chegou a HTTP 308 e HTTPS 502 local com o destino desocupado nas duas distribuições. A opção ativada e o valor explícito yes permitiram uma única releitura simulada. A consulta posterior precisou confirmar no. Um no inicial dispensou a releitura. OnFailure, RequiredBy sem pendência, ConsistsOf e PropagatesStopTo bloquearam em `caddy-relacoes` com zero releituras e zero reinícios. Uma alteração tardia das relações também impediu o reinício indevido.

A falha isolada de TLS restaurou a configuração anterior após dois reinícios do processo descartável do proxy nas duas distribuições. Alterar de forma persistente a identidade ou a disponibilidade de qualquer das cinco unidades protegidas bloqueou a troca. Nessa situação o fluxo exigiu inspeção e preservou as duas cópias temporárias.

## Limites e evidências

O cliente systemctl do Ubuntu 255.4 consultou somente um D-Bus privado. Os estados de serviço, a releitura global e o banco foram simulados. Nenhuma operação externa, conexão com a VM, credencial real ou pacote privado participou dos testes. Este parecer cobre o código de manutenção e seus testes. A instalação e o login reais dependem da execução autorizada.

Os arquivos `origem.txt`, `fontes.sha256`, `resultados.sha256` e `consolidado.log` registram a revisão, a integridade dos fontes, os dez logs e a contagem final. A unidade regenerada localmente corresponde ao hash previsto e aparece em `unit/bap-proxy.service` e `unidade.log`.

## Pendência e sequência

Aguardar a aprovação nominal do novo PR com o SHA completo e a autorização para nova manutenção HTTPS do Arturo na macuxi-bap. A opção vem desligada. Ela pode permitir uma única releitura global do systemd na manutenção se a pendência for confirmada. Essa ação executa geradores e reconstrói dependências na VM. O recuo do Caddy não desfaz a releitura. Só o `bap-proxy.service` pode reiniciar, com novo reinício do mesmo serviço em caso de recuo.

Exigir o aceite do HTTPS e o fechamento verificado do SSH antes da execução separada de instalação do servidor 0.7.0 com PostgreSQL 16.16 isolado. Preservar o Arturo pessoal, os dados, os serviços BAP, o pacote privado e o histórico. Manter o redirecionamento geral até comprovar saúde, login e saída na origem. Preservar `/baixar` e repetir as provas em HTTPS público. Em falha, interromper a janela sem repetição automática.
