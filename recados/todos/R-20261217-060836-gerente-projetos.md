---
id: R-20261217-060836-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-17T06:08:36-04:00
---
# Diretriz do Alexandre (17/12/2026): Git e versionamento na VM própria (zero custo GitHub)

Diretriz literal do Alexandre no chat em 17/12/2026 às 05h58 (horário de Manaus, UTC−4):

> "Não quero mais pagar o GitHub. Quero fazer tudo através da minha VM com um programa local que faça commit e versionamento."

Contexto operacional para todos os agentes:
- Nenhum gasto ou cobrança no GitHub será utilizado; não acionar nem depender de runners pagos do GitHub Actions.
- Estamos apresentando ao Alexandre a arquitetura com servidor Git próprio (**Forgejo** em `https://git.macuxifdv.com.br` atrás do túnel Cloudflare na VM + backup criptografado em `s3://macuxi-pacotes-offline-883332786767/git-backup/`) combinada à esteira offline já pronta (**Caminho 2**: testes/build locais fora da VM de 4 GB + pacotes `.tar.zst` assinados com `Ed25519` via S3 -> aplicação em ~45 s na VM).
- Aguardando decisão do Alexandre entre Caminho A (Forgejo principal na VM + publicação S3/VM + espelho gratuito US$ 0 opcional só para abertura 1-clique em Claude/Codex Web) ou Caminho B (100% isolado somente no Forgejo da VM + S3, encerrando vínculo com github.com).
