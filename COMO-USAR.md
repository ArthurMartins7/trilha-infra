# Como usar — Trilha de estudos de Redes

Guia para estudar com o tutor no Claude. No chat, `/ajuda` mostra a lista de comandos.

## 1. O que tem aqui

| Peça | Para que serve |
|---|---|
| Skill `tutor-redes` | Ensina, acompanha a prática, tira dúvidas, controla revisões e progresso |
| Skill `avaliador` | Faz questões e provas e corrige respostas e explicações |
| Planilha "Progresso – Redes" | Guarda nível, nota, pontos fracos e próxima revisão de cada assunto |

A trilha segue o roadmap.sh/network-engineer: **19 disciplinas e 197 assuntos**, organizados como
Disciplina → Tópico → Assunto, cada um com um ID:

```
01 Fundamentos → Terminologia básica → IP Address   (ID 01.02.09)
```

A lista completa está em `skills/tutor-redes/references/curriculo.md`.

## 2. Instalação (uma vez por conta)

1. Baixe os arquivos `tutor-redes.skill` e `avaliador.skill`.
2. No Claude, adicione os dois como skills (na área de skills das configurações, ou direto pelo
   card do arquivo, se a sua conta permitir).
3. A planilha "Progresso – Redes" está no link do `SKILL.md` do tutor. Para estudar em outra
   conta, compartilhe a planilha com ela pelo claude.ai, com permissão de edição.

Se você mudar algum arquivo de uma skill, gere o pacote de novo (compacte a pasta da skill em
`.zip`, renomeie para `.skill`) e reinstale.

## 3. Precisa ativar as skills?

Não. **A skill é carregada sozinha** quando a sua mensagem combina com a descrição dela. Começar
a mensagem com um dos comandos abaixo garante que a skill certa entre em ação.

Outros jeitos de chamar:

- **Menu `/` do app:** em versões do app que oferecem isso, digite `/` e escolha `tutor-redes` ou
  `avaliador`. Se mandar só o nome da skill, o tutor responde com a lista de comandos.
- **Comando com barra:** `/ensinar WAN`. Se o app abrir um menu ao digitar `/`, escolha a skill
  ou mande o comando sem a barra (`ensinar WAN`), que funciona igual.
- **Pelo nome:** "usa o tutor-redes para me ensinar WAN".

## 4. Comandos

Todos funcionam **com ou sem `/`**, **com ou sem acento** (`/questões` = `/questoes`) e com as
opções em qualquer ordem.

`[assunto]` pode ser o nome ("WAN"), o ID ("02.01.05"), um tópico ("04.02") ou uma disciplina
inteira ("Switching" ou "06").

| Comando | Opções | O que faz |
|---|---|---|
| `/ensinar [assunto]` | `leigo`, `normal` (padrão), `profundo` | Aula completa. **Sem assunto, continua a trilha** de onde parou |
| `/praticar [assunto]` | — | Vai direto para o lab |
| `/questoes [assunto]` | tipo: `objetivas`, `dissertativas`, `praticas` · dificuldade: `facil`, `media`, `dificil` · quantidade (1 a 20) · `completa` · `uma por vez` | Questões com correção. Sem opção, 5 questões mistas |
| `/avalie-me [assunto]` | — | Você escreve o que entendeu e o avaliador corrige trecho por trecho |
| `/revisar` | — | Revisões vencidas, misturando assuntos, com prática |
| `/progresso [assunto, tópico ou disciplina]` | — | Métricas do que você escolher. Sem nada, visão geral |
| `/ajuda` | — | Lista os comandos |

**Dúvidas não precisam de comando:** pergunte direto.

### Exemplos

```
/ensinar                          → continua a trilha
/ensinar WAN                      → aula de WAN no modo normal
/ensinar WAN leigo                → aula de WAN no modo leigo
/ensinar profundo                 → troca para o modo profundo e continua
/praticar VLANs
/questoes DHCP                    → 5 questões mistas
/questoes subnetting praticas dificil 3
/questoes 04 objetivas            → objetivas da disciplina 04, intercaladas
/questoes 06 completa             → prova de 10 questões de Switching
/questoes DNS uma por vez
/avalie-me DNS
/revisar
/progresso                        → visão geral
/progresso Switching              → métricas da disciplina
/progresso 01.02.09               → métricas de IP Address
```

## 5. Os modos de explicação

| Modo | Como é |
|---|---|
| `leigo` | Linguagem do dia a dia, analogias e cada termo técnico traduzido. Sem infantilizar e sem ensinar errado |
| `normal` | Técnico e didático. É o padrão |
| `profundo` | Nível de norma (RFC/IEEE): campos, estados, casos extremos e o porquê de cada decisão |

O modo vale até você trocar. **Em qualquer modo, o tutor confere se você entendeu**: pede para você
explicar com suas palavras ou prever um resultado, corrige o que estiver impreciso e, se
precisar, explica de outro jeito.

## 6. Como é uma aula (`/ensinar`)

1. O tutor olha a planilha: seu nível, pontos fracos, revisões vencidas e pré-requisitos.
2. Diz o objetivo da aula ("no fim você vai conseguir...").
3. Faz 2 ou 3 perguntas para saber de onde partir e quais ideias erradas corrigir.
4. Explica em camadas: intuição, como funciona, detalhe e onde isso aparece no mundo real. Se
   quiser mais fundo, é só pedir: a teoria não tem limite.
5. **A cada bloco, confere se você entendeu.**
6. Mostra um exemplo resolvido e depois um parecido em que você termina.
7. **Prática:** comando, captura no Wireshark, lab no Packet Tracer ou no Linux. Ele dá dicas em
   escada, sem entregar a resposta de primeira.
8. Fixação com `/questoes` e `/avalie-me`.
9. Registra na planilha, faz um resumo curto e diz o próximo passo.

Assuntos grandes são divididos em partes. O `/ensinar` sem assunto retoma da parte seguinte.
Você pode interromper quando quiser ("para aqui", "só quero praticar").

## 7. Níveis de domínio

| Nível | Nome | Para chegar nele |
|---|---|---|
| 0 | Não visto | — |
| 1 | Reconhece | acertar as questões fáceis (nota ≥ 7) |
| 2 | Entende | `/avalie-me` com nota ≥ 7 |
| 3 | Aplica | **fazer o lab** e acertar questões médias (nota ≥ 7) |
| 4 | Diagnostica | consertar um cenário quebrado com no máximo 1 dica e acertar questões difíceis |
| 5 | Domina | ensinar outra pessoa ou criar um lab próprio, e manter o nível numa revisão depois de 21 dias |

- Sem prática feita, o nível não passa de 2.
- Sobe no máximo um nível por sessão.
- Errou a revisão (nota < 6)? O nível cai um e a revisão volta para o dia seguinte.

## 8. Revisões (`/revisar`)

Depois de cada sessão bem-sucedida, o assunto volta para revisão em **1, 3, 7, 21 e 60 dias**,
depois a cada 120. A revisão mistura assuntos e é prática: cenários novos, não as mesmas
perguntas.

A coluna **Status** da planilha marca "Revisar" sozinha quando a data vence. Comece o dia com
`/revisar`.

## 9. Questões e correção

- **Tipos:** objetivas (A–E e verdadeiro ou falso com justificativa), dissertativas e práticas
  (cálculo, leitura de saída de comando, cenário quebrado, lab real).
- **Peso na nota:** fácil 1, média 2, difícil 3.
- Responda numerando (1, 2, 3...).
- A correção mostra, em cada questão, o trecho exato do erro, o porquê, a forma certa e a fonte.
- O gabarito é fechado antes de você responder, e os cálculos são conferidos com código.
- **Discorda da correção? Conteste com argumento.** O avaliador reexamina e admite quando o erro
  é dele, mas não muda a nota só por insistência.

## 10. Progresso (`/progresso`)

- **Assunto:** nível, prática, última nota, próxima revisão, pontos fracos e pré-requisitos.
- **Tópico ou disciplina:** quantos assuntos em cada nível, % praticado, nível médio, nota média,
  revisões vencidas, pontos fracos que se repetem e os próximos assuntos sugeridos.
- **Geral:** os números da aba Resumo, o que está mais e menos avançado e o próximo passo.

## 11. A planilha

- **Aba Progresso:** uma linha por assunto. O tutor preenche nível, prática feita, próxima
  revisão, última sessão, nota e pontos fracos.
- **Aba Resumo:** totais por disciplina e a legenda dos níveis. Não precisa editar.
- Pode editar à mão, mas não mexa nas colunas ID, Assunto, Status, Disciplina, Tópico e Projeto
  Servidor.
- **Se o tutor não conseguir registrar**, ele mostra no fim um bloco "Atualizar planilha" com os
  valores. É só copiar para a linha do assunto.

## 12. Projeto Servidor (mais pra frente)

Quando as disciplinas 01 a 04 e os assuntos de serviços e acesso remoto estiverem no nível 2 ou
mais, vocês montam um servidor próprio. O Claude faz a aplicação (telas, backend, regras) e vocês
fazem a infraestrutura: Linux, IP fixo, SSH, firewall, DNS, publicação, backup e monitoramento.
Depois disso, o progresso sai da planilha e vai para o servidor. Detalhes em
`skills/tutor-redes/references/projeto-servidor.md`.

## 13. Uma semana típica

| Quando | O que mandar |
|---|---|
| Começo de cada dia | `/revisar` |
| Assunto novo | `/ensinar` |
| Fixar | `/praticar` e depois `/avalie-me` |
| Fim de semana | `/questoes <disciplina> completa` e `/progresso` |

## 14. Estrutura do repositório

```
trilha-infra/
├── COMO-USAR.md
└── skills/
    ├── tutor-redes/
    │   ├── SKILL.md
    │   └── references/
    │       ├── curriculo.md
    │       ├── framework.md
    │       ├── equivocos.md
    │       ├── fontes.md
    │       ├── labs.md
    │       └── projeto-servidor.md
    └── avaliador/
        ├── SKILL.md
        └── references/
            ├── tipos-de-questao.md
            ├── rubricas.md
            └── protocolo-de-correcao.md
```
