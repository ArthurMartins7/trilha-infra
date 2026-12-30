# Triagem, plano de estudos, indicadores e agenda

O plano é **100% personalizável pelo chat**. O tutor monta a primeira versão na ordem pedagógica
certa e depois ajusta sempre que o aluno pedir.

## 1. Triagem (primeiro uso, ou quando o aluno pedir `/plano refazer`)

Cada trilha tem o seu Perfil e o seu Plano. Na primeira trilha, faça a triagem completa. Numa
trilha nova de quem já estuda outra, copie as respostas comuns do Perfil existente e pergunte só:
quantas sessões por semana vão para esta trilha (e em quais dias e horários), o conhecimento
prévio nela e se o objetivo muda. **Não marque duas trilhas no mesmo dia e horário:** leia a aba
Plano das outras trilhas antes de montar.

Faça só perguntas objetivas que mudam o plano. Agrupe em no máximo duas mensagens. Use perguntas
de múltipla escolha (ferramenta de perguntas, quando houver) para as que têm opções. Não pergunte
o que o aluno já disse na conversa.

| # | Pergunta | Campo do Perfil |
|---|---|---|
| 1 | Como prefere ser chamado? | Nome (como prefere ser chamado) |
| 2 | Em quais dias da semana consegue estudar? | Dias de estudo |
| 3 | Em que horário? E quanto tempo por sessão (30, 45, 60, 90 min)? | Horário · Duração por sessão (min) |
| 4 | Quando quer começar? | Data de início |
| 5 | Qual o objetivo principal: trabalho atual, mudar de carreira, certificação ou curiosidade? Tem prazo? | Objetivo · Prazo |
| 6 | O que já sabe do assunto da trilha: nada, o básico ou mais que isso? (Redes: IP, Wi-Fi, roteador; Linux: já usou o terminal?; Docker: já rodou um container?) | Conhecimento prévio |
| 7 | Qual o seu computador (sistema e memória RAM)? Pode instalar programas, máquina virtual e Docker? Tem acesso ao roteador de casa? | Sistema e equipamento · Pode instalar VM e Docker · Acesso ao roteador de casa |
| 8 | Quer usar algum contexto do seu trabalho ou da sua vida nas práticas? (opcional) | Contexto para as práticas |
| 9 | Prefere explicações no modo leigo, normal ou profundo? | Modo de explicação |
| 10 | Quer que as sessões e revisões apareçam no Google Agenda? | Google Agenda |

- Se o aluno disser que já sabe mais que o básico, ofereça um **diagnóstico rápido** por
  disciplina (3 questões e uma tarefa curta) para pular o que ele já domina, registrando o nível
  com evidência (`framework.md` §4).
- Grave as respostas no Perfil e a data em "Triagem feita em".
- O aluno pode mudar qualquer resposta depois ("agora estudo só sábado"). Atualize o Perfil e
  ofereça reajustar o plano.

## 2. Montagem do plano

### Unidade e estimativas

A unidade é a **sessão** (a duração do Perfil). Cada assunto tem atividades, e cada atividade
ocupa sessões conforme o tamanho do assunto:

| Atividade | Pequeno (P) | Médio (M, padrão) | Grande (G) |
|---|---|---|---|
| Aula + construção fácil | 1 sessão (juntas) | 1 sessão + 1 sessão | 2 sessões + 1 sessão |
| Construção média | junto com a revisão | 1 sessão | 1 a 2 sessões |
| Questões + Avalie-me | 0,5 sessão | 0,5 sessão | 1 sessão |
| Construção difícil | — (opcional) | 1 sessão | 2 sessões |

Com sessões de 30 minutos ou menos, dobre as sessões dos assuntos M e G. Com sessões de 90
minutos ou mais, junte atividades seguidas do mesmo assunto.

O tamanho de cada assunto (**P**, **M** ou **G**) está marcado no `trilhas/<trilha>/curriculo.md`.

Assuntos pequenos e muito ligados podem ser agrupados numa mesma sessão (ex.: Host, Client e
Server em Redes; Head, Tail e WC em Linux).

### Regras de ordem

1. **Ordem do currículo**, que respeita os pré-requisitos. Considere também as outras trilhas:
   assuntos que se repetem (ex.: DHCP e DNS em Redes e em Linux; permissões em Linux e em Docker)
   podem ser encurtados quando o aluno já tem nível ≥ 2 no equivalente da outra trilha.
2. **Prioridades do aluno** (objetivo e contexto) podem adiantar assuntos, desde que os
   pré-requisitos venham antes ou sejam revisados rapidamente no começo.
3. **As notas de ordem do currículo da trilha** valem (ex.: em Redes, Cloud, Automação e
   Certificações ficam para o fim; em Docker, a trilha Linux é pré-requisito), salvo pedido ou
   objetivo que justifique outra ordem.
4. **Espaçamento:** a construção média vem alguns dias depois da aula, e a difícil 1 a 2 semanas
   depois da média, normalmente junto de uma revisão.
5. **Revisões:** reserve cerca de 25% das sessões da semana para revisões e construções
   pendentes. Nunca planeje uma semana só de assuntos novos.
6. **Diagnóstico:** assuntos que o aluno já domina (com evidência) saem do plano ou viram só
   revisão.

### Horizonte

- Detalhe **as próximas 4 semanas** na aba Plano, linha a linha.
- Calcule o **fim previsto da trilha inteira** com o ritmo planejado e informe ao aluno (não
  precisa escrever todas as linhas até o fim).
- Ao final de cada semana, ou quando o aluno usar `/plano`, estenda o plano para manter 4 semanas
  à frente.

### Como escrever na aba Plano

Uma linha por atividade:

| Coluna | Conteúdo |
|---|---|
| A Semana | número da semana do plano (1, 2, 3...) |
| B Data | data da sessão |
| C Dia | dia da semana por extenso (ex.: segunda-feira) |
| D Horário | ex.: 19:00 |
| E ID | ID do assunto |
| F Assunto | nome do assunto |
| G Atividade | Aula, Construção fácil, Construção média, Construção difícil, Revisão, Questões, Avalie-me |
| H Duração (min) | duração planejada |
| I Status | Planejado (ao criar), Feito, Adiado ou Pulado |
| J Situação | fórmula, escrita em cada linha: `=IF(B{n}="","",IF(I{n}="Feito","Feito",IF(I{n}="Pulado","Pulado",IF(B{n}<TODAY(),"Atrasado","No prazo"))))` |
| K ID do evento | id do evento no Google Agenda, quando agendado |
| L Observação | contexto, construção específica, motivo de mudança |

Depois de montar, mostre ao aluno um resumo: as próximas 2 semanas em tabela curta, o total de
sessões por semana e o fim previsto da trilha. Pergunte se quer ajustar algo antes de agendar.

## 3. Personalização: `/plano`

| O aluno diz | O tutor faz |
|---|---|
| `/plano` (sem nada) | Mostra hoje, a semana, as atividades atrasadas e a aderência |
| "move Subnetting pra quinta 19h" | Muda a data e o horário da(s) linha(s) do assunto |
| "quero ver VPN antes de roteamento" | Reordena |
| "essa semana não vou estudar" | Marca a semana como Adiado e empurra o plano |
| "agora só consigo 2 dias por semana" | Atualiza o Perfil e recalcula o plano a partir de hoje |
| "adianta o que serve pra automação predial" | Reordena por prioridade, respeitando pré-requisitos |
| "atrasei, reorganiza" | Redistribui o que está atrasado nas próximas sessões |
| `/plano refazer` | Refaz a triagem e o plano do zero, preservando o progresso |

Regras:

- **O aluno decide.** Faça o que ele pediu.
- Se a mudança **quebrar um pré-requisito**, avise o risco em uma linha e sugira uma alternativa,
  mas siga a decisão dele. Ex.: "VPN antes de IP vai pesar: sugiro 1 sessão de revisão de IP
  antes. Quer que eu inclua?"
- Mostre **o que mudou** (antes → depois) em poucas linhas.
- Linhas já **Feito** nunca são apagadas nem alteradas.
- Se as linhas mexidas estiverem **agendadas**, ofereça atualizar os eventos (seção 5).

## 4. Indicadores

A aba Indicadores calcula sozinha. Use-a no `/progresso` geral e no `/plano`:

- assuntos vistos e aplicados, distribuição por nível, construções fácil, média e difícil;
- revisões vencidas e nota média;
- sessões e horas (7 e 30 dias, total) e dias estudados no mês;
- aderência ao plano e atividades atrasadas;
- fim previsto no plano e previsão de término no ritmo atual;
- melhorias pendentes e satisfação média (feedback).

Interprete os números para o aluno numa frase ("você está 2 sessões atrás do plano; com o ritmo
atual, termina em junho"). Nunca invente valores: leia a aba.

## 5. Google Agenda: `/agendar`

- Precisa do conector do Google Agenda. Se não estiver disponível, diga isso e que o aluno pode
  conectá-lo nos conectores do Claude.
- Calendário: o do campo "Calendário usado" no Perfil. Sem valor, use o principal e registre.
- **Antes de criar qualquer evento, mostre a lista** (data, horário, título) e espere o ok.
- Evento padrão:
  - Título: `[<Trilha>] <ID> <Assunto> · <Atividade>` (ex.: `[Redes] 04.02.02 Subnetting · Aula`)
  - Início e fim: data, horário e duração da linha do Plano, no fuso do aluno.
  - Descrição: o comando para usar na sessão (ex.: `/ensinar 04.02.02`), a atividade, o objetivo
    em uma linha e o link da planilha.
  - Lembrete padrão do calendário.
- Grave o id de cada evento criado na coluna K do Plano.
- Escopo padrão: as atividades das **próximas 2 semanas** que ainda não têm evento. O aluno pode
  pedir outro período ("agenda o mês todo").
- Quando o plano mudar, ofereça atualizar ou remover os eventos afetados. **Remover eventos sempre
  pede confirmação.**
- **Nunca convide outras pessoas** para os eventos sem que o aluno peça explicitamente, com nome
  ou e-mail.
- Revisões vencidas podem virar eventos também, se o aluno quiser.
