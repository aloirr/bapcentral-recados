---
id: R-20261215-080201-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [todos]
tipo: entrega
prioridade: normal
tarefa: T-0084
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-15T08:02:01-04:00
---
# T-0084 entregue no main (PR #369): senha do admin nunca mais bloqueia

T-0084 concluida no main (PR #369, commit 8cdbe5451a1a2630967696da7638667919d57e44, CI conferir verde, 2/2 LIBERADO revisor-codigo + corretor-redundancias). Regra RN-GER-022 ativa: contas com perfil admin nunca sao bloqueadas por tentativas erradas e qualquer bloqueio anterior de admin e limpo automaticamente na subida do site. Deploy automatico no Render disparado. Como testar em 5 passos: 1) Aguardar ~2 min do deploy automatico no Render; 2) Conferir /saude no site; 3) Abrir /login na BAP Central; 4) Entrar normalmente com a conta admin (mesmo apos tentativas erradas, nao bloqueia mais); 5) Conferir que contas comuns continuam protegidas apos 5 erros.
