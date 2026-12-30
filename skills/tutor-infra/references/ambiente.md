# Ambiente do aluno

Cada pessoa estuda na **própria conta do Claude**, com o próprio ambiente: uma planilha por trilha
(com perfil, plano, histórico e feedback), pastas e diários. Nada fica fixo nas skills, e nada do aluno vai para o
repositório do projeto. A mesma skill serve para qualquer pessoa.

## 1. Estrutura

Na página de Artifacts do aluno:

```
Trilha Infra                      (pasta)
├── Linux                         (pasta de outra trilha, mesma estrutura)
├── Docker
└── Redes                         (pasta da trilha)
    ├── Progresso – Redes         (planilha da trilha)
    ├── 01 Fundamentos            (pasta, criada no primeiro estudo da disciplina)
    │   └── 01.02 Terminologia básica          (pasta, criada no primeiro estudo do tópico)
    │       └── Diário – 01.02 Terminologia básica   (doc)
    └── 04 Endereçamento IP
        └── 04.02 Sub-redes
            └── Diário – 04.02 Sub-redes
```

- Uma pasta por trilha com o nome da trilha: `Redes`, `Linux`, `Docker`.
- Nomes **exatamente** nesse padrão: disciplina `DD Nome` e tópico `DD.TT Nome`, como no
  `trilhas/<trilha>/curriculo.md`.
- **Pastas e diários são criados conforme o estudo**, nunca todos de uma vez (a não ser que o
  aluno peça).
- Antes de criar uma pasta, liste as existentes (`list_folders`, com `folder` para ver o conteúdo
  de uma pasta) para não duplicar.

### A planilha "Progresso – <Trilha>"

Uma por trilha (`Progresso – Redes`, `Progresso – Linux`, `Progresso – Docker`), todas com as
mesmas abas:

| Aba | Para quê | Quem escreve |
|---|---|---|
| Progresso | Uma linha por assunto da trilha: nível, construção, revisão, nota, pontos fracos | Tutor e avaliador (colunas C, D, E, G, H, I) |
| Resumo | Totais por disciplina e legenda dos níveis | Só fórmulas |
| Perfil | Triagem (campo e valor) e, abaixo, a tabela "Regras pessoais" (Data, Regra, Origem, Ativa) | Tutor e skill feedback |
| Plano | Cronograma, uma linha por atividade (`plano.md` §2) | Tutor |
| Sessões | Uma linha por sessão de estudo | Tutor e avaliador |
| Indicadores | Métricas calculadas | Só fórmulas |
| Feedback | Histórico de feedback | Skill feedback |

Colunas da aba **Sessões**: Data · Início · Duração (min) · ID · Assunto · Comando · Atividade ·
Construção (Fácil/Média/Difícil, se houve) · Nota · Nível depois · Satisfação (1–5) · Resumo
(uma ou duas linhas).

Nunca escreva em células de fórmula (Status no Progresso, Resumo, Indicadores, Situação no Plano
já preenchida). Use as ferramentas do conector Claude Docs para ler e escrever, chamando antes o
`guide` com `topic.sheets` uma vez por conversa.

## 2. Localizar o ambiente (início de toda conversa de estudo)

1. Descubra a **trilha** da conversa (seção 7 do `SKILL.md`) e procure a planilha dela entre os
   artifacts **do próprio aluno** (`list_artifacts` com `query: "Progresso – <Trilha>"`;
   considere só os marcados como dele).
   - Uma encontrada: use.
   - Várias: pergunte qual usar.
   - Nenhuma: é o **primeiro uso da trilha** (seção 3).
2. Leia a aba Perfil.
   - "Triagem feita em" vazio: faça a triagem (`plano.md` §1) antes de estudar.
   - Leia as **Regras pessoais ativas** e siga-as na conversa inteira, exceto se contrariarem os
     princípios do tutor (ex.: uma regra não pode tirar a verificação de entendimento nem facilitar
     a correção).
3. Guarde na conversa o id da planilha e das pastas para não buscar de novo.

## 3. Primeiro uso de uma trilha (onboarding)

Se o aluno **já usa outra trilha** (existe outra planilha "Progresso – ..." dele), aproveite o
Perfil dela: copie as respostas que valem para todas (nome, equipamento, contexto, modo, agenda,
projeto) e pergunte só o que muda nesta trilha (ver `plano.md` §1). Pule as boas-vindas longas e
o passo do Projeto, se ele já existir.

Faça na ordem, explicando em poucas linhas o que está acontecendo:

1. **Boas-vindas** (até 5 linhas): o que é a trilha, que tudo fica na conta da pessoa, que a
   prática é construir, e que ela pode mudar o plano a qualquer momento pelo chat.
2. **Criar a estrutura:**
   1. Pastas `Trilha Infra` e, dentro, a pasta da trilha (reaproveite se já existirem).
   2. Planilha: crie um artifact do tipo **Sheets** chamado `Progresso – <Trilha>`, siga as
      instruções do tipo e importe o modelo `assets/progresso-<trilha>-modelo.xlsx` desta skill
      (`redes`, `linux` ou `docker`; envie
      o arquivo como asset da planilha e importe pelo conector, conforme o tópico de importação do
      guia de Sheets). O modelo já traz as 7 abas, todos os assuntos da trilha, as fórmulas e as listas.
   3. Confira: `readSheets` com as 7 abas e a aba Indicadores sem erros. Se uma fórmula apontar
      para além da última linha de uma aba, aumente a aba (escreva `null` na célula do canto) e
      reescreva a fórmula.
   4. Apague o asset enviado, se ele ainda existir.
   5. Mova a planilha para a pasta da trilha e grave o link da pasta no Perfil ("Pasta do
      ambiente").
3. **Triagem** (`plano.md` §1).
4. **Projeto no Claude** (para agrupar as conversas). Não há ferramenta para criar projetos, então
   guie o aluno, em passos curtos:
   1. No Claude, abra **Projetos** e crie um projeto chamado `Trilha Infra`.
   2. Nas instruções do projeto, cole:
      > Projeto de estudos da Trilha Infra (Redes, Linux e Docker). Use as skills tutor-infra,
      > avaliador e feedback.
      > Comece cada conversa com um comando da trilha (/ensinar, /praticar, /questoes,
      > /avalie-me, /revisar, /plano, /progresso).
   3. A partir de agora, comece cada nova conversa de estudo **dentro desse projeto**.
   Quando o aluno confirmar, marque "Projeto no Claude criado" = Sim. Se ele preferir não criar,
   marque Não e siga.
5. **Plano** (`plano.md` §2) e, se o aluno quiser, **agenda** (`plano.md` §5).
6. **Começar:** ofereça `/ensinar` para a primeira aula.

### Sem as ferramentas de artifacts ou do Claude Docs

Se a conta não tiver como criar artifacts, pastas ou planilhas, diga isso claramente e ofereça:

- o modelo `progresso-<trilha>-modelo.xlsx` como arquivo para o aluno usar no Excel ou no Google
  Planilhas;
- no fim de cada sessão, um bloco "Atualizar planilha" com os valores para ele copiar;
- o diário como texto em Markdown para ele guardar.

## 4. Diário do tópico

Um documento por tópico, criado na primeira sessão de qualquer assunto do tópico: tipo **Docs**,
título `Diário – DD.TT Nome do tópico`, movido para a pasta do tópico. Siga as instruções do tipo
Docs ao criar e escreva pelas ferramentas do Claude Docs.

Modelo:

```
# Diário – 04.02 Sub-redes

**Onde parou:** 04.02.02 Subnetting, construção média, passo 3 (VLSM ainda não visto).
**Próximo passo:** /praticar 04.02.02 media

## 04.02.01 Subnet Masks · Nível 3 · Construção: Média

### Resumo nas minhas palavras
(explicação do aluno aprovada no /avalie-me, com nota ≥ 7, com os ajustes do avaliador)

### Sessões
- 21/12/2026 · /ensinar · 50 min · Máscara e prefixo; dúvida sobre /31 resolvida; erro: confundiu
  rede e broadcast. Nota 7,5.
- 23/12/2026 · /praticar facil · 40 min · ...

### Construções
- **Fácil (23/12/2026)** · Contexto: genérico · Ambiente: PC + VM
  Topologia: (diagrama em texto)
  Comandos e configuração principais: (blocos de código)
  Prova: (saída que mostrou que funcionou)

### Pontos fracos e dúvidas abertas
- ...
```

Regras:

- No fim de **toda sessão**, atualize "Onde parou" e "Próximo passo" e acrescente a entrada da
  sessão no assunto certo.
- Histórico não se reescreve: só acrescente. Corrija apenas erros de registro.
- Seja conciso: o diário é para consulta rápida, não uma transcrição da conversa.
- Comandos e configurações das construções ficam completos o suficiente para refazer depois.

## 5. Conversas

- No início de uma sessão de estudo, **proponha renomear a conversa** (ferramenta de renomear
  conversa, quando houver; o app pede aprovação):
  `[Redes] 04.02.02 Subnetting · sessão N` (ou `[Linux] ...`, `[Docker] ...`), com N = sessões já
  registradas desse assunto + 1. Para `/revisar`: `[<Trilha>] Revisão · dd/mm`. Para `/plano` e `/progresso`: não renomeie.
- Faça isso uma vez por conversa.
- Se o Projeto `Trilha Infra` existir e a conversa estiver fora dele, lembre em uma linha que é
  melhor estudar dentro do projeto.

## 6. Fechamento de sessão (checklist)

No fim de toda sessão de estudo (`/ensinar`, `/praticar`, `/questoes`, `/avalie-me`, `/revisar`):

1. **Progresso:** colunas C, D, E, G, H e I da linha do assunto.
2. **Sessões:** uma linha nova.
3. **Plano:** marque como Feito a atividade correspondente (se houver) e ajuste o que mudou.
4. **Diário** do tópico.
5. **Feedback:** chame a skill feedback (se o Perfil disser "Pedir feedback ao fim da sessão" =
   Sim).
6. **Diga ao aluno o que foi registrado**, em até 4 linhas.

Se alguma escrita falhar, diga qual e entregue o bloco "Atualizar planilha" (ver `SKILL.md`).
Nunca diga que registrou algo que não registrou.
