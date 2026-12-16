---
id: R-20261215-224343-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: revisao
prioridade: normal
tarefa: T-0091
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T22:43:43-04:00
---
# T-0091 • Pareceres do PR #385 e resultado da manutenção HTTPS anterior

Registro do gerente responsável pela T-0091. A [decisão anterior](https://github.com/aloirr/bapcentral-recados/commit/448dd9fa78cd49e7f513b29ccfc0dc695abf0eb7) aplica-se ao [PR #384](https://github.com/aloirr/bapcentral/pull/384), incorporado em [`1672acb0fccdff51b2afa147ea7aa97abb454ed6`](https://github.com/aloirr/bapcentral/commit/1672acb0fccdff51b2afa147ea7aa97abb454ed6).

A [manutenção 49696307005](https://github.com/aloirr/bapcentral/actions/runs/49696307005) passou por OIDC, certificado, SSH e prova do banco. Parou em `caddy` antes de mudar o arquivo, reiniciar o proxy ou instalar o painel. O SSH teve dois fechamentos confirmados. A Cloudflare voltou à configuração de entrada e o simulador de `/baixar` foi conferido.

[PR #385](https://github.com/aloirr/bapcentral/pull/385), dono dos caminhos `alexandre`, revisão `d8d5a0177e6eabafbf553acf688b35088681ffaf`. O gerente conferiu os cinco arquivos. O [CI 49702436714](https://github.com/aloirr/bapcentral/actions/runs/49702436714) aprovou os nove grupos. A triagem dispensou UX e Marca por não haver mudança visual.

## Pareceres recebidos pelo gerente

Revisor de código, parecer do subagente independente

> **T-0091 aprovada** no commit `d8d5a0177e6eabafbf553acf688b35088681ffaf`. Nenhum achado em aberto. Passaram 109 testes da manutenção e dos receptores, 66 verificações independentes, os testes de proxy e fluxo e o ShellCheck. O registro anterior continua insuficiente para identificar a causa exata da falha na VM.

Corretor de redundâncias, parecer do subagente independente

> **T-0091 liberada** no SHA `d8d5a0177e6eabafbf553acf688b35088681ffaf`, sem achados de redundância. Conferi os cinco arquivos, a sintaxe dos quatro scripts e a cobertura dos 37 motivos de falha. Nenhuma alteração visual exige revisão de UX ou marca. A causa na VM ainda depende de uma nova execução autorizada.

Testes, conclusão do subagente independente

> T-0091 aprovada em `d8d5a0177e6eabafbf553acf688b35088681ffaf`, sem achados pendentes. A revisão distingue as falhas do Caddy e bloqueia consultas inconclusivas. A causa específica da falha anterior na VM permanece indeterminada.

## Pendência

O gerente aguarda aprovação nominal do PR #385 para a revisão acima e nova janela autorizada na macuxi-bap. Só o bap-proxy.service pode reiniciar, com novo reinício em caso de recuo. A operação não deve ser repetida automaticamente. A instalação e a publicação do Arturo com banco próprio dependem do aceite. Preservar o serviço pessoal, os dados, os serviços BAP, o pacote privado e o histórico. Manter o redirecionamento geral até confirmar saúde, login e saída na origem. Preservar /baixar.
