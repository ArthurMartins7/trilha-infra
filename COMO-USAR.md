# Como usar — Trilha Infra (Redes, Linux e Docker)

Guia para estudar com o tutor no Claude. No chat, `/ajuda` mostra a lista de comandos e
`/trilhas` mostra as trilhas e o seu progresso em cada uma.

## 1. O que tem aqui

| Peça | Para que serve |
|---|---|
| Skill `tutor-infra` | Ensina as três trilhas, acompanha a prática, tira dúvidas, monta o plano, controla revisões, progresso e diários |
| Skill `avaliador` | Faz questões e provas e corrige respostas e explicações |
| Skill `feedback` | Pede e aplica feedback no fim das sessões e audita o histórico para melhorar as skills |
| Seu ambiente (criado no primeiro uso de cada trilha) | Pastas, uma planilha "Progresso – <Trilha>" por trilha e um diário por tópico, na sua conta do Claude |

**Trilhas**, cada uma seguindo um roadmap do roadmap.sh, organizada como Disciplina → Tópico →
Assunto, com um ID por assunto:

| Trilha | Roadmap | Tamanho | Currículo |
|---|---|---|---|
| Redes | roadmap.sh/network-engineer | 19 disciplinas, 197 assuntos | `skills/tutor-infra/trilhas/redes/curriculo.md` |
| Linux | roadmap.sh/linux | 14 disciplinas, 102 assuntos | `skills/tutor-infra/trilhas/linux/curriculo.md` |
| Docker | roadmap.sh/docker | 14 disciplinas, 56 assuntos | `skills/tutor-infra/trilhas/docker/curriculo.md` |

```
Redes · 01 Fundamentos → Terminologia básica → IP Address   (ID 01.02.09)
```

**Ordem sugerida entre as trilhas:** Redes e Linux podem andar juntas (uma ajuda a outra). Docker
vem depois do básico de Linux (disciplinas 01 a 03 e 07). Você pode estudar mais de uma trilha ao
mesmo tempo: cada uma tem o seu plano, e o tutor não marca duas no mesmo horário.

## 2. Instalação (uma vez por conta)

Cada pessoa usa **a própria conta do Claude** e tem o **próprio ambiente**. Não é preciso clonar
o repositório para estudar.

1. **Ative a execução de código:** em **Configurações → Capacidades**, ligue **Execução de código
   e criação de arquivos** (no layout novo, **Criar e editar arquivos**). As skills dependem disso.
2. **Baixe os três arquivos** da pasta `dist/` do repositório: `tutor-infra.zip`,
   `avaliador.zip` e `feedback.zip`. Não descompacte.
3. **Envie cada um:**
   - Se a barra lateral do Claude mostrar **Plugins** (ou em claude.ai/plugins): clique em
     **Adicionar** → **Enviar plugin** e envie o `.zip`.
   - Se mostrar **Personalizar**: vá em **Personalizar → Skills**, clique em **+** →
     **Criar skill** → **Enviar uma skill** e envie o `.zip`.
4. Confira se as três skills estão **ligadas** na sua lista de skills.
5. Numa conversa nova, mande `/ensinar redes` (ou `linux`, ou `docker`). Na primeira vez em cada
   trilha, o tutor monta o seu ambiente (seção 3).

Os nomes dos menus podem mudar com as versões do app. Se algo estiver diferente, procure a área de
skills ou plugins do Claude.

**Já tinha instalado a skill `tutor-redes`?** Desligue ou remova a `tutor-redes` e instale a
`tutor-infra`, que a substitui. Sua planilha "Progresso – Redes" continua valendo.

Se você mudar algum arquivo de uma skill, compacte a pasta da skill em `.zip` de novo e reenvie.

## 3. Primeiro uso

Na primeira vez, o tutor:

1. **Cria o seu ambiente** na sua página de Artifacts (na primeira vez em cada trilha):
   ```
   Trilha Infra
   ├── Linux                (uma pasta por trilha que você começar)
   ├── Docker
   └── Redes
       ├── Progresso – Redes   (planilha da trilha)
       └── 04 Endereçamento IP            (pastas criadas conforme você estuda)
           └── 04.02 Sub-redes
               └── Diário – 04.02 Sub-redes
   ```
2. **Faz uma triagem rápida:** dias e horário de estudo, duração das sessões, data de início,
   objetivo e prazo, o que você já sabe, seu equipamento, contexto para as práticas, modo de
   explicação e se quer usar o Google Agenda.
3. **Guia a criação de um Projeto "Trilha Infra" no Claude**, para agrupar as conversas de
   estudo. É feito por você em um minuto (o Claude não consegue criar projetos sozinho). Depois,
   comece cada conversa de estudo dentro desse projeto.
4. **Monta o seu plano de estudos** na ordem certa e, se você quiser, coloca na agenda.

### Onde fica o histórico

- **Planilha:** progresso de cada assunto, plano, registro de sessões, indicadores e feedback.
- **Diário de cada tópico:** onde você parou, o próximo passo, o que foi visto em cada sessão,
  dúvidas, erros, notas, as construções feitas (com comandos e configurações) e o resumo do
  assunto nas suas palavras.
- **Conversas:** o tutor sugere renomear cada conversa num padrão, como
  `[Redes] 04.02.02 Subnetting · sessão 2`. O diário anota a data de cada sessão.

Seu histórico fica **só na sua conta**. Nada vai para o repositório.

## 4. Precisa ativar as skills?

Não. **A skill é carregada sozinha** quando a sua mensagem combina com a descrição dela. Começar
a mensagem com um dos comandos abaixo garante que a skill certa entre em ação.

Outros jeitos de chamar:

- **Menu `/` do app:** em versões do app que oferecem isso, digite `/` e escolha `tutor-infra`,
  `avaliador` ou `feedback`. Se mandar só o nome da skill, o tutor responde com a lista de comandos.
- **Comando com barra:** `/ensinar WAN`. Se o app abrir um menu ao digitar `/`, escolha a skill
  ou mande o comando sem a barra (`ensinar WAN`), que funciona igual.
- **Pelo nome:** "usa o tutor-infra para me ensinar WAN".

## 5. Comandos

Todos funcionam **com ou sem `/`**, **com ou sem acento** (`/questões` = `/questoes`) e com as
opções em qualquer ordem.

`[assunto]` pode ser o nome ("WAN"), o ID ("02.01.05"), um tópico ("04.02") ou uma disciplina
inteira ("Switching" ou "06").

**A trilha** pode vir em qualquer comando (`/ensinar linux`, `/progresso docker`). Sem ela, o
tutor usa a trilha do assunto (Dockerfile é Docker, VLAN é Redes, systemd é Linux) ou a trilha
ativa da conversa. Se o assunto existir em duas trilhas (DHCP, DNS, SSH), ele pergunta qual.

| Comando | Opções | O que faz |
|---|---|---|
| `/ensinar [assunto]` | `leigo`, `normal` (padrão), `profundo` | Aula completa. **Sem assunto, continua a trilha** de onde parou |
| `/praticar [assunto]` | `facil`, `media`, `dificil` · `contexto <texto>` | Vai direto para a construção. Sem nível, a próxima que falta |
| `/questoes [assunto]` | tipo: `objetivas`, `dissertativas`, `praticas` · dificuldade: `facil`, `media`, `dificil` · quantidade (1 a 20) · `completa` · `uma por vez` | Questões com correção. Sem opção, 5 questões mistas |
| `/avalie-me [assunto]` | — | Você escreve o que entendeu e o avaliador corrige trecho por trecho |
| `/revisar` | — | Revisões vencidas, misturando assuntos, com prática |
| `/plano` | texto livre | Mostra o que estudar hoje e na semana, ou muda o plano como você pedir |
| `/agendar` | período | Coloca as sessões e revisões do plano no Google Agenda (mostra a lista antes) |
| `/progresso [assunto, tópico ou disciplina]` | — | Métricas do que você escolher. Sem nada, visão geral com indicadores |
| `/feedback [texto]` | — | Dá sua opinião sobre qualquer coisa do ecossistema |
| `/auditar` | — | Analisa todo o feedback e propõe melhorias concretas nas skills |
| `/trilhas` | — | Mostra as trilhas, quais você começou e o progresso de cada uma |
| `/ajuda` | — | Lista os comandos |

**Dúvidas não precisam de comando:** pergunte direto.

### Exemplos

```
/ensinar linux                    → começa (ou continua) a trilha Linux
/ensinar docker volumes           → aula de volumes na trilha Docker
/ensinar systemd                  → o tutor entende que é Linux
/ensinar                          → continua a trilha da conversa
/ensinar WAN                      → aula de WAN no modo normal
/ensinar WAN leigo                → aula de WAN no modo leigo
/ensinar profundo                 → troca para o modo profundo e continua
/praticar VLANs                   → próxima construção de VLANs que falta
/praticar VPN media               → construção média de VPN
/praticar DHCP contexto escritório → construção no contexto que você escolher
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
/progresso docker                 → visão geral da trilha Docker
/trilhas                          → as três trilhas e o progresso de cada uma
/plano                            → hoje, a semana e o que está atrasado
/plano move Subnetting pra quinta 19h
/plano quero ver VPN antes de roteamento
/plano essa semana não vou estudar
/agendar                          → próximas 2 semanas na agenda
/feedback explicação de STP ficou longa
/auditar
```

## 6. Os modos de explicação

| Modo | Como é |
|---|---|
| `leigo` | Linguagem do dia a dia, analogias e cada termo técnico traduzido. Sem infantilizar e sem ensinar errado |
| `normal` | Técnico e didático. É o padrão |
| `profundo` | Nível de norma (RFC/IEEE): campos, estados, casos extremos e o porquê de cada decisão |

O modo vale até você trocar. **Em qualquer modo, o tutor confere se você entendeu**: pede para você
explicar com suas palavras ou prever um resultado, corrige o que estiver impreciso e, se
precisar, explica de outro jeito.

## 7. Como é uma aula (`/ensinar`)

1. O tutor olha a planilha: seu nível, pontos fracos, revisões vencidas e pré-requisitos.
2. Diz o objetivo da aula ("no fim você vai conseguir...").
3. Faz 2 ou 3 perguntas para saber de onde partir e quais ideias erradas corrigir.
4. Explica em camadas: intuição, como funciona, detalhe e onde isso aparece no mundo real. Se
   quiser mais fundo, é só pedir: a teoria não tem limite.
5. **A cada bloco, confere se você entendeu.**
6. Mostra um exemplo resolvido e depois um parecido em que você termina.
7. **Prática: construir.** Ele pergunta se você quer aplicar num contexto seu e propõe a próxima
   construção (fácil, média ou difícil). Você monta, ele dá dicas em escada sem entregar a
   resposta, e no fim você prova que funciona.
8. Fixação com `/questoes` e `/avalie-me`.
9. Faz um resumo curto, registra tudo (planilha, plano e diário do tópico), pede seu feedback
   e diz o próximo passo.

Assuntos grandes são divididos em partes. O `/ensinar` sem assunto retoma da parte seguinte.
Você pode interromper quando quiser ("para aqui", "só quero praticar").

## 8. Prática: construir de verdade

**Praticar é construir.** Em todo assunto, vocês montam a coisa de verdade: estudou VPN, sobe uma
VPN; estudou DHCP, sobe um servidor DHCP; estudou VLAN, segmenta uma rede.

**Três construções por assunto:**

| Nível | Como é |
|---|---|
| Fácil | O básico funcionando, com passo a passo |
| Média | Um objetivo realista com requisitos (segurança, mais de um equipamento), sem roteiro |
| Difícil | Do zero, só com os requisitos, juntando assuntos anteriores, e depois consertar um defeito escondido |

**Contexto opcional.** Antes de cada prática, o tutor pergunta se vocês querem aplicar num contexto
de vocês. Exemplo: VPN no contexto de ar e refrigeração vira acesso remoto seguro à rede de
automação de um prédio. Isso vale para qualquer assunto e qualquer contexto. Para usar direto:
`/praticar VPN contexto ar-condicionado`.

**Segurança:** a construção é sempre feita em lab primeiro (simuladores, VMs, equipamento de
vocês). Levar para o equipamento de um cliente ou da empresa só com autorização do responsável e
com plano para desfazer.

**Ambientes variados.** O tutor usa o ambiente mais próximo do mundo real para cada assunto e varia
ao longo da trilha: PC, celular e roteador de casa, máquinas virtuais, WSL, Docker, Packet Tracer,
GNS3/EVE-NG, Containerlab/Kathará, Wireshark, cloud no plano gratuito e, mais pra frente, o
homelab. Ele pergunta o que vocês têm instalado e ensina a instalar o que faltar.

**Assuntos conceituais** também têm construção, numa escala menor: medir, capturar, mapear a
própria rede, comparar configurações.

## 9. Ilustrações e diagramas

O tutor desenha sempre que o assunto tiver estrutura visual: topologias, sequência de mensagens
(handshake TCP, DHCP), cabeçalhos empilhados, campos de cabeçalho, estados de protocolo e cálculos
em binário. Quando o app oferecer, o diagrama aparece desenhado no chat. Senão, vem em texto, que
funciona em qualquer tela. Para equipamentos e cabos, ele pode mostrar fotos reais.

## 10. Plano de estudos

- Montado na triagem, na ordem pedagógica certa: pré-requisitos antes, assuntos grandes divididos,
  construção média alguns dias depois da aula e difícil 1 a 2 semanas depois, e cerca de 25% do
  tempo para revisões.
- Fica na aba **Plano**, com as próximas 4 semanas detalhadas e a previsão de fim da trilha.
- **Você muda o que quiser pelo chat:** dia, horário, ordem, ritmo, pausas. Se uma mudança
  atropelar um pré-requisito, o tutor avisa e sugere uma alternativa, mas faz do seu jeito.
- **Google Agenda:** com o conector conectado, o `/agendar` cria os eventos (ex.:
  `[Redes] 04.02.02 Subnetting · Aula`, com o comando a usar na descrição). Ele sempre mostra a
  lista antes e pede confirmação, e nunca convida ninguém sem você pedir.

## 11. Feedback

- No fim de cada sessão, o tutor pergunta: "de 1 a 5, como foi, e o que melhorar?". Responder é
  opcional, e dá para desligar ("não precisa perguntar").
- **O que dá para melhorar na hora, ele melhora na hora.**
- Preferências viram **Regras pessoais** (aba Perfil), que valem em todas as próximas conversas.
  Regras que reduziriam a qualidade do ensino (ex.: pular a verificação) são ajustadas para uma
  versão que resolva o incômodo sem perder qualidade.
- Problemas nas próprias skills ficam registrados como pendentes, e o `/auditar` transforma esse
  histórico em mudanças concretas nos arquivos das skills.

## 12. Níveis de domínio

| Nível | Nome | Para chegar nele |
|---|---|---|
| 0 | Não visto | — |
| 1 | Reconhece | acertar as questões fáceis (nota ≥ 7) |
| 2 | Entende | `/avalie-me` com nota ≥ 7 |
| 3 | Aplica | **construções fácil e média** concluídas e questões médias (nota ≥ 7) |
| 4 | Diagnostica | **construção difícil** concluída, consertando o defeito com no máximo 1 dica, e questões difíceis (nota ≥ 7) |
| 5 | Domina | ensinar outra pessoa ou criar uma construção própria, e manter o nível numa revisão depois de 21 dias |

- Sem construção feita, o nível não passa de 2.
- Sobe no máximo um nível por sessão.
- Errou a revisão (nota < 6)? O nível cai um e a revisão volta para o dia seguinte.

## 13. Revisões (`/revisar`)

Depois de cada sessão bem-sucedida, o assunto volta para revisão em **1, 3, 7, 21 e 60 dias**,
depois a cada 120. A revisão mistura assuntos e é prática: cenários novos, não as mesmas
perguntas.

A coluna **Status** da planilha marca "Revisar" sozinha quando a data vence. Comece o dia com
`/revisar`.

## 14. Questões e correção

- **Tipos:** objetivas (A–E e verdadeiro ou falso com justificativa), dissertativas e práticas
  (cálculo, leitura de saída de comando, cenário quebrado, lab real).
- **Peso na nota:** fácil 1, média 2, difícil 3.
- Responda numerando (1, 2, 3...).
- A correção mostra, em cada questão, o trecho exato do erro, o porquê, a forma certa e a fonte.
- O gabarito é fechado antes de você responder, e os cálculos são conferidos com código.
- **Discorda da correção? Conteste com argumento.** O avaliador reexamina e admite quando o erro
  é dele, mas não muda a nota só por insistência.

## 15. Progresso (`/progresso`)

- **Assunto:** nível, construção concluída, última nota, próxima revisão, pontos fracos e pré-requisitos.
- **Tópico ou disciplina:** quantos assuntos em cada nível, % praticado, nível médio, nota média,
  revisões vencidas, pontos fracos que se repetem e os próximos assuntos sugeridos.
- **Geral:** os indicadores (percentual da trilha, níveis, construções, horas estudadas, dias
  estudados no mês, aderência ao plano, previsão de término, satisfação), o que está mais e menos
  avançado e o próximo passo.

## 16. A planilha

| Aba | O que tem |
|---|---|
| Progresso | Uma linha por assunto: nível, construção concluída, próxima revisão, status, última sessão, nota, pontos fracos |
| Resumo | Totais por disciplina e a legenda dos níveis |
| Perfil | Respostas da triagem e as suas Regras pessoais |
| Plano | O cronograma, uma linha por atividade |
| Sessões | Uma linha por sessão de estudo |
| Indicadores | Métricas calculadas automaticamente |
| Feedback | Histórico de feedback e o que foi feito com ele |

- Pode editar à mão, mas não mexa em colunas de fórmula (Status, Resumo, Indicadores, Situação)
  nem nas colunas ID, Assunto, Disciplina, Tópico e Projeto Servidor.
- **Se o tutor não conseguir registrar**, ele mostra no fim um bloco "Atualizar planilha" com os
  valores. É só copiar para a linha do assunto.

## 17. Projeto Servidor (mais pra frente)

É o projeto que junta as três trilhas. Quando a base de Redes, Linux e Docker estiver no nível 2
ou mais, vocês montam um servidor próprio. O Claude faz a aplicação (telas, backend, regras) e
vocês fazem a infraestrutura: Linux, usuários, IP fixo, SSH, firewall, DNS, Docker Compose,
HTTPS, backup e monitoramento.
Depois disso, o progresso sai da planilha e vai para o servidor. Detalhes em
`skills/tutor-infra/references/projeto-servidor.md`.

## 18. Uma semana típica

| Quando | O que mandar |
|---|---|
| Começo de cada dia | `/plano` e `/revisar` |
| Assunto novo | `/ensinar` |
| Fixar | `/praticar` (fácil, depois média) e `/avalie-me` |
| Fim de semana | `/questoes <disciplina> completa`, `/progresso` e `/agendar` |
| De vez em quando | `/auditar` |

## 19. Estrutura do repositório

```
trilha-infra/
├── README.md
├── COMO-USAR.md
├── dist/                        (pacotes prontos para instalar)
│   ├── tutor-infra.zip
│   ├── avaliador.zip
│   └── feedback.zip
└── skills/                      (código-fonte das skills)
    ├── tutor-infra/
    │   ├── SKILL.md
    │   ├── assets/              (modelos de planilha por trilha)
    │   │   ├── progresso-redes-modelo.xlsx
    │   │   ├── progresso-linux-modelo.xlsx
    │   │   └── progresso-docker-modelo.xlsx
    │   ├── references/          (regras que valem para todas as trilhas)
    │   │   ├── ambiente.md
    │   │   ├── construcoes.md
    │   │   ├── fontes.md
    │   │   ├── framework.md
    │   │   ├── plano.md
    │   │   └── projeto-servidor.md
    │   └── trilhas/             (o que é próprio de cada trilha)
    │       ├── redes/   curriculo.md · equivocos.md · fontes.md · construcoes.md
    │       ├── linux/   curriculo.md · equivocos.md · fontes.md · construcoes.md
    │       └── docker/  curriculo.md · equivocos.md · fontes.md · construcoes.md
    ├── avaliador/
    │   ├── SKILL.md
    │   └── references/
    │       ├── tipos-de-questao.md
    │       ├── rubricas.md
    │       └── protocolo-de-correcao.md
    └── feedback/
        ├── SKILL.md
        └── references/
            └── auditoria.md
```

**Para criar uma trilha nova** (ex.: Kubernetes): crie `skills/tutor-infra/trilhas/<trilha>/` com
os quatro arquivos, um modelo de planilha em `assets/` e a linha da trilha na tabela "Trilhas" do
`SKILL.md`.

## 20. Usar ou adaptar em outra conta

- **Só estudar:** baixe os `.zip` de `dist/` e instale (seção 2). Não precisa do repositório.
- **Adaptar as skills para você:**
  - Se o repositório estiver marcado como *template* no GitHub, use **Use this template**. A cópia
    nasce independente, sem ligação com o original.
  - Ou clone e troque o remoto:
    ```bash
    git clone https://github.com/ArthurMartins7/trilha-infra.git
    cd trilha-infra
    git remote remove origin
    git remote add origin https://github.com/<seu-usuario>/<seu-repo>.git
    git push -u origin main
    ```
  - Depois de mudar uma skill, compacte a pasta dela em `.zip` de novo e reenvie.
