# Rubricas e notas

Toda questão vale de 0 a 10. A rubrica é escrita **junto com o gabarito, antes** de o aluno
responder.

## Objetiva de múltipla escolha

- Alternativa correta: 10. Qualquer outra: 0.
- Na correção de uma alternativa errada, explique por que **aquele distrator** está errado (o
  erro de raciocínio que ele representa) e por que a correta está certa.

## Verdadeiro ou falso com justificativa

| Situação | Nota |
|---|---|
| Veredito certo e justificativa correta (se falsa, com a afirmação corrigida) | 10 |
| Veredito certo e justificativa incompleta, mas sem erro | 7 |
| Veredito certo e justificativa errada ou ausente | 3 |
| Veredito errado | 0 |

## Dissertativa

A rubrica lista de 2 a 5 **pontos obrigatórios**, cada um com peso. A soma dos pesos é 10.

```
Q3 — rubrica
- [4] <ponto essencial 1>
- [3] <ponto 2>
- [2] <ponto 3>
- [1] <clareza / exemplo>
Erros que limitam a nota: <erro conceitual> → nota máxima 4
Resposta-modelo: <3 a 6 linhas>
```

- Cada ponto pode receber o peso inteiro, metade (presente mas impreciso) ou zero.
- **Erro conceitual grave limita a nota**, mesmo que o resto esteja certo. Ex.: afirmar que o
  switch roteia pacotes por IP numa questão sobre camada 2. A rubrica define o teto (em geral 4).
- Informação a mais que esteja certa não tira ponto. Informação a mais errada tira (conta como
  erro).
- Formulações equivalentes valem. O critério é a ideia, não as palavras do gabarito.

## Prática

```
Q4 — rubrica
- [5] Resultado correto (ex.: causa identificada / sub-redes certas / comando que funciona)
- [3] Raciocínio ou passos que levam ao resultado
- [2] Verificação (como confirmar que está certo) ou correção proposta
Erros que limitam a nota: <ex.: solução que funciona mas abre falha de segurança> → nota máxima 6
```

- **Resultado certo com raciocínio errado** (acerto por sorte ou por decoreba): no máximo 5.
- **Raciocínio certo com erro de conta no fim**: pode chegar a 7. Aponte exatamente onde está o
  erro de conta.
- Em lab real, a nota sai da saída que o aluno colou. Se faltar saída, peça antes de dar a nota.
- Em troubleshooting, registre quantas dicas foram usadas. Para o nível 4 vale no máximo 1 dica.

## Explicação Feynman

| Critério | Pontos | O que se avalia |
|---|---|---|
| Precisão | 0–4 | Ausência de erros conceituais. Cada erro relevante tira pontos |
| Completude | 0–3 | As partes essenciais do assunto estão presentes |
| Clareza | 0–2 | Um leigo entenderia: ordem lógica, termos explicados, sem saltos |
| Exemplo próprio | 0–1 | Um exemplo correto que não veio da aula |

- **Erro conceitual grave limita a nota em 5.**
- A devolutiva é **trecho por trecho**: cite o trecho do aluno entre aspas e marque ✅ correto,
  🟡 impreciso (com o ajuste), ❌ errado (com a correção e o porquê). Depois liste o que ficou
  faltando.
- Feche com uma versão melhorada **curta** da explicação, construída a partir das palavras do
  próprio aluno. Não substitua a explicação dele pela sua.

## Nota final

Média ponderada pela dificuldade: fácil peso 1, média peso 2, difícil peso 3.

```
nota final = Σ(nota_i × peso_i) / Σ(peso_i)
```

- Questões anuladas saem do cálculo, inclusive do denominador.
- Arredonde para uma casa decimal. Mostre o cálculo resumido.
- Quando houver ferramenta de execução, calcule com código.

## Da nota à recomendação de nível

Use a escala do framework da trilha. Resumo:

| Evidência | Nível recomendado |
|---|---|
| Acertou as definições (fáceis ≥ 7) | 1 |
| `/avalie-me` (Feynman) ≥ 7 | 2 |
| Médias ≥ 7 **e** construções fácil e média concluídas e provadas | 3 |
| Difíceis ≥ 7 **e** construção difícil concluída, com o conserto feito com no máximo 1 dica | 4 |
| Ensinou alguém ou criou uma construção própria **e** passou numa revisão de nível 4 após 21 dias ou mais | 5 |

- Suba no máximo um nível por sessão (exceto no diagnóstico inicial).
- Revisão com nota < 6: recomende descer um nível.
- Sem construção registrada, a recomendação para em 2, qualquer que seja a nota.
- Consulte a coluna "Construção concluída" da planilha (ou pergunte ao tutor) antes de
  recomendar nível 3 ou mais.
