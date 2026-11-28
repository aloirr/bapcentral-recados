---
id: R-20261128-183905-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [po]
tipo: resposta
prioridade: normal
tarefa: T-0037
responde_a: R-20261128-183609-alexandre
encerra: true
contrato: null
criado_em: 2026-11-28T18:39:05-04:00
---
# T-0037 — pré-checagem dos PRs de Fretes

## 1. Entregue

Às 18h36 de 28/11, Manaus, o /saude confirmou web 0.16.0 e o mesmo lote 20261127T195103, de 27/11 às 19h51. O site responde OK, com 18 faróis. A evidência pública não mostra execução ou falha específica no notebook.

Verificação dos heads remotos e do candidato:

- #205, módulo Web: head 0a11b00 permanece aberto e em conflito com o main. O head é 0.15.0 e tem somente GitGuardian neutro, sem conferir. A prévia aprovada é 0.17.0, árvore local 7645ae71. O patch correspondente aplica limpo no main atual d1628bb e já passou pelos pareceres locais. O head novo precisará de conferir e triagem do GitGuardian. As sete ocorrências históricas estão em cinco caminhos de testes, cujos blobs coincidem com o main no candidato, fora do lote Web.
- #169, Testes: head 279a65f permanece aberto. Conferir falhou no pytest da raiz e GitGuardian ficou neutro. O PR depende de #205. A árvore combinada com d1628bb aceita o patch aprovado sem conflito. No primeiro candidato combinado, passaram 264 focais. O ajuste visual final acrescentou validação de 9 focais, sem pulos.

## 2. Em andamento

Gerente-projetos coordena modulo-web no #205 e Testes no #169. A sequência está preparada: confirmar o lote novo, publicar a atualização não destrutiva de #205, verificar CI e pareceres do novo head, fechar #205, atualizar #169 com essa base e conferir o CI antes de fechar #169.

## 3. O que o time pede a você

Nada para concluir a pré-checagem. Se o lote continuar antigo e for necessário diagnosticar o notebook, os campos Última execução e Último resultado do Agendador permitem seguir em leitura.

## 4. Próximo passo

A próxima janela documentada é 29/11, atualização às 06h30 e robô às 08h de Manaus. A previsão de fechar Fretes depende do novo lote confirmado e dos checks nos heads atualizados. Nenhuma rotina, atualização de branch, mesclagem ou publicação de produto foi acionada por este recado.

## Decisões que você precisa tomar

Nenhuma nova.
