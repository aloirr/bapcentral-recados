---
id: R-20261216-052028-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0094
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-16T05:20:28-04:00
---
# T-0094 • Publicação do Arturo Web 0.7.0 e aceite da VM

## Publicação do Arturo Web 0.7.0

O [painel do Arturo](https://arturo.macuxifdv.com.br) entrou em operação na `macuxi-bap` em 16/12/2026, às 05h15 de Manaus. A [saúde pública](https://arturo.macuxifdv.com.br/v1/saude) confirmou serviço e banco, a revisão do servidor `d3f26c9ac1631053ee651ff6e5155dbbc6650c3b842ba2690732e2e7056fd860` e o esquema `003-studio.sql`. Cadastro público fechado.

O [registro de autorização do titular](https://github.com/aloirr/bapcentral-recados/commit/f6df20cca65034db8dfa214417685f74c1311ede) refere-se ao [PR #388](https://github.com/aloirr/bapcentral/pull/388), revisão `e19a6ace2f39c2e75622fdd2c752eb78d1e0da8d`. O [CI 49714429834](https://github.com/aloirr/bapcentral/actions/runs/49714429834) aprovou os nove grupos e os [três pareceres](https://github.com/aloirr/bapcentral-recados/commit/c78b85158688355548646372fdc68b090890cea0) liberaram os oito arquivos. O [merge 5c8def88fdad687ccb002c465ae8f61528bce23e](https://github.com/aloirr/bapcentral/commit/5c8def88fdad687ccb002c465ae8f61528bce23e) preservou o #387. A árvore `c064551337593fb84438b54f6ae8baf40887964e` coincidiu com a integração testada. Passaram novamente os 68 casos do fluxo e os 184 de manutenção e recepção. O Graphify já indexou o merge.

- [Manutenção 49760495176](https://github.com/aloirr/bapcentral/actions/runs/49760495176) concluída em 84 s. A pendência confirmou a necessidade de uma releitura global do systemd nessa etapa. Só o proxy reiniciou, uma vez. Certificado, redirecionamento e destino temporário aceitos. Sem recuo.
- [Instalação 49761384005](https://github.com/aloirr/bapcentral/actions/runs/49761384005) concluída em 95 s com os dois modos de manutenção desligados. Conferidos o servidor assinado com Ed25519 da [issue #57](https://github.com/aloirr/Arturo/issues/57) e os sete pacotes do PostgreSQL 16.16. Banco exclusivo saudável. O fluxo não expõe a versão do processo do banco. O login e a saída passaram em loopback e pelo HTTPS da origem.
- Cada execução confirmou OIDC, certificado SSH e duas verificações de fechamento. O serviço pessoal do Arturo e os serviços BAP foram preservados. BAP Central 0.29.0 saudável, rotas de referência com as quatro respostas esperadas. Sem migração do BAP. Os avisos de descontinuação do Node em uma ação AWS não impediram a execução.
- A Cloudflare desativou somente o encaminhamento geral depois do aceite da origem. O domínio público confirmou login, acesso ao projeto, saída e recusa do cookie revogado. A página de entrada passou nos testes de teclado e largura em 390, 768, 1.366 e 1.920 px, nas duas preferências de cor. O [simulador](https://arturo.macuxifdv.com.br/baixar) manteve o redirecionamento e o SHA-256 original. Os três arquivos de histórico foram reconferidos. O pacote privado permaneceu fora da publicação.

## Como testar em cinco passos

1. Abra o painel por HTTPS e confira o selo Servidor.
2. Entre com a conta do titular e verifique a visão geral.
3. Confira o acesso ao projeto.
4. Saia e confirme que o painel volta a pedir login.
5. Confira a saúde em `/v1/saude` e o simulador em `/baixar`.

O primeiro acesso ficou disponível ao titular no terminal privativo. Nenhuma credencial integra este registro. A janela está encerrada. Não repetir a manutenção ou a instalação.
