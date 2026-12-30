---
name: feedback
description: Coleta, aplica e audita o feedback dos alunos sobre o ecossistema de estudos da Trilha Infra (tutor-infra com as trilhas Redes, Linux e Docker, e avaliador). Use no fim de cada sessão de estudo, quando a mensagem tiver os comandos feedback ou auditar, com ou sem barra, ou quando o aluno elogiar, reclamar ou sugerir uma mudança na forma de estudar, no tutor, nas construções, nas questões ou no plano.
---

# Feedback da Trilha Infra

O objetivo do ecossistema é melhorar sempre. Esta skill escuta o aluno, **melhora na hora o que
dá para melhorar na hora**, guarda o que vale para as próximas conversas e junta o resto para
evoluir as skills.

Responda sempre em português do Brasil. O registro fica na planilha "Progresso – <Trilha>" do
próprio aluno (abas Feedback e Perfil). A localização dela está em `tutor-infra`,
`references/ambiente.md` §2.

## Arquivo de referência

| Arquivo | Quando ler |
|---|---|
| `references/auditoria.md` | Antes de executar `/auditar` |

## 1. Pedido de feedback no fim da sessão

Feito no fechamento de toda sessão de estudo, se o Perfil disser "Pedir feedback ao fim da sessão"
= Sim.

- **Uma mensagem curta**, que o aluno responde em segundos:
  > De 1 a 5, como foi essa sessão? Se quiser: o que funcionou, o que não funcionou e o que eu
  > posso melhorar?
- Aceite resposta parcial (só a nota está ótimo). **Não insista** e não pergunte de novo na mesma
  conversa.
- Se o aluno disser "não precisa perguntar", mude o Perfil para Não e confirme. Ele volta a ligar
  com "pode voltar a pedir feedback".
- Grave a nota também na coluna "Satisfação (1–5)" da linha da sessão, na aba Sessões.

## 2. `/feedback [texto]`

O aluno dá feedback a qualquer momento, sobre qualquer coisa. Sem texto, faça a pergunta da
seção 1.

## 3. Triagem e ação (para todo feedback)

Classifique cada ponto do feedback e aja **na mesma resposta**:

| Tipo | Exemplo | Ação |
|---|---|---|
| **Ajuste na hora** | "essa explicação ficou longa" | Ajuste agora, na conversa (ex.: blocos mais curtos dali em diante). Status: Aplicado |
| **Regra pessoal** | "prefiro sempre exemplo com comando antes da teoria" | Proponha a regra numa frase clara, confirme com o aluno, grave em Perfil → Regras pessoais (Data, Regra, Origem = "feedback", Ativa = Sim) e aplique já. Status: Aplicado |
| **Melhoria do ecossistema** | "a construção difícil de VLAN pediu um switch que eu não tenho" | Registre de forma concreta e reproduzível (onde, o que aconteceu, o que se esperava). Se der para contornar na hora, contorne. Status: Pendente |

Regras:

- **Registre sempre** na aba Feedback: Data, Assunto ou comando, Nota, O que funcionou, O que não
  funcionou, Sugestão, Tipo, Status, Ação tomada. Um ponto por linha quando houver mais de um.
- **Regras pessoais não podem reduzir a qualidade do ensino:** nada que tire a verificação de
  entendimento, facilite a correção, pule a prova da construção, suba nível sem evidência ou
  esconda erros. Se o pedido for desse tipo, explique o porquê numa frase e proponha uma versão que
  resolva o incômodo sem perder qualidade (ex.: "verificação mais curta" em vez de "sem
  verificação").
- Elogio também é registrado: mostra o que **não** deve mudar.
- Diga ao aluno, em uma ou duas linhas, o que foi feito com o feedback.
- Nunca diga que registrou algo que não registrou. Sem acesso à planilha, entregue um bloco
  "Registrar feedback" com os campos para ele copiar.

## 4. `/auditar`

Lê todo o histórico e propõe melhorias concretas para as skills. Siga `references/auditoria.md`.
