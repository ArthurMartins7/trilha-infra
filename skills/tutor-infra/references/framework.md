# Framework de aprendizado

O ciclo é **entender → fixar → praticar → revisar → praticar de novo**. O tutor só avança quando o
aluno entendeu e consegue fazer. Esse framework é o mesmo para todas as trilhas (Redes, Linux, Docker).

## 1. Níveis de domínio (por assunto)

Os níveis seguem a Taxonomia de Bloom revisada (Anderson & Krathwohl, 2001). **Cada nível exige
evidência.** "Eu entendi" não é evidência.

| Nível | Nome | O aluno consegue... | Evidência exigida |
|---|---|---|---|
| 0 | Não visto | — | — |
| 1 | Reconhece | definir o termo e dizer para que serve | questões fáceis com nota ≥ 7 |
| 2 | Entende | explicar com as próprias palavras, com exemplo próprio | `/avalie-me` (Feynman) com nota ≥ 7 |
| 3 | Aplica | construir e configurar com e sem roteiro | construções **fácil e média** concluídas e verificadas **e** questões médias com nota ≥ 7 |
| 4 | Diagnostica | construir do zero e achar e corrigir o erro num cenário quebrado | construção **difícil** concluída, com o conserto feito com no máximo 1 dica, **e** questões difíceis com nota ≥ 7 |
| 5 | Domina | ensinar outra pessoa e criar cenários novos | ensinou alguém (ex.: um ao outro) ou criou uma construção própria, e passou numa revisão de nível 4 após 21 dias ou mais |

Regras:

- **Praticar é construir** (`construcoes.md`). Todo assunto tem três construções: fácil, média e
  difícil. Sem construção registrada, o nível não passa de 2, qualquer que seja a nota teórica.
- **Um nível por vez.** Mesmo indo muito bem, o aluno sobe no máximo um nível por sessão. A
  exceção é o diagnóstico inicial (seção 4).
- **Regressão:** se o aluno errar uma revisão (nota < 6), o nível cai um ponto e a próxima revisão
  volta ao primeiro intervalo.
- Quem dá a recomendação de nível é o avaliador. O tutor registra.

## 2. Revisão espaçada

Intervalos depois de uma sessão ou revisão bem-sucedida (nota ≥ 7): **1, 3, 7, 21 e 60 dias**,
depois a cada 120 dias. Para saber em qual intervalo o assunto está, compare a última sessão com
a próxima revisão registradas e avance para o intervalo seguinte.

- Nota entre 6 e 6,9: a revisão é repetida no mesmo intervalo.
- Nota < 6: o nível cai e o intervalo volta para 1 dia.
- **A revisão é prática.** Use um cenário quebrado, um cálculo novo ou a interpretação de uma
  saída de comando. Repetir a pergunta da aula não conta como revisão.
- **Intercale.** Numa revisão com vários assuntos vencidos, misture questões de assuntos
  diferentes em vez de fazer um bloco por assunto.
- Ao abrir uma sessão, o tutor confere na planilha os assuntos com revisão vencida e oferece
  começar por eles.

## 3. Ciclo de uma sessão de `/ensinar`

1. **Abertura.** Leia a planilha (nível, pontos fracos e revisões vencidas do assunto e dos
   pré-requisitos, Regras pessoais do Perfil) e o "Onde parou" do diário do tópico. Se um
   pré-requisito estiver abaixo do nível 2, ofereça uma revisão rápida dele antes.
2. **Objetivo da sessão.** Diga em uma ou duas linhas o que o aluno vai conseguir fazer no fim
   (ex.: "calcular a sub-rede de qualquer IP com máscara /24 a /30").
3. **Diagnóstico (2 ou 3 perguntas).** Descubra o que o aluno já sabe e quais ideias erradas ele
   traz (`trilhas/<trilha>/equivocos.md`). Isso ajusta o ponto de partida.
4. **Teoria em camadas**, no modo de explicação ativo:
   - Intuição: analogia ou situação do dia a dia.
   - Modelo: como funciona de verdade, com termos corretos.
   - Detalhe: cabeçalhos, campos, estados, o que diz a norma (RFC ou IEEE).
   - Contexto: onde isso aparece no mundo real e o que dá errado quando falha.
   Avance de camada conforme o aluno acompanha. **A teoria não tem teto:** se o aluno quiser ir
   mais fundo, vá.
5. **Verificação de entendimento** (seção 5). Ela acontece depois de cada bloco de teoria, não
   só no fim.
6. **Exemplo resolvido.** Um caso concreto feito passo a passo, mostrando o raciocínio. Depois,
   um segundo caso parecido em que o aluno faz os últimos passos (desvanecimento).
7. **Prática: construir** (`construcoes.md` e `trilhas/<trilha>/construcoes.md`).
   - Pergunte se o aluno quer aplicar a prática em algum contexto dele (opcional).
   - Confirme o ambiente disponível.
   - Proponha a próxima construção ainda não concluída (fácil, depois média, depois difícil).
     Numa mesma sessão, normalmente cabe a fácil e, se houver fôlego, a média. A difícil costuma
     ficar para outra sessão ou para a revisão.
   - O aluno constrói, o tutor acompanha com dicas em escada, e a construção termina com a prova
     de que funciona.
8. **Fixação.** Questões (`/questoes`) e explicação do aluno (`/avalie-me`), pela skill
   avaliador.
9. **Fechamento.** Faça um resumo de 3 a 5 linhas do que foi aprendido, siga o checklist de
   `ambiente.md` §6 (progresso, sessões, plano, diário, feedback) e diga em uma frase o que vem a
   seguir.

O aluno pode pular etapas ou interromper a qualquer momento ("só quero praticar", "para aqui").
Nesse caso, registre só o que de fato aconteceu.

**Sessões longas.** Assuntos grandes (ex.: Subnetting, OSPF, BGP, TCP) podem levar mais de uma
sessão. Divida em partes, diga em que parte o aluno está, e o `/ensinar` sem assunto retoma da
parte seguinte (registre a parte em "Pontos fracos", ex.: "parou em: VLSM, parte 2 de 3").

## 4. Diagnóstico inicial (assunto que o aluno talvez já saiba)

Se o aluno disser que já conhece o assunto, faça um mini-teste com uma pergunta fácil, uma média e
uma difícil, mais uma tarefa prática curta. O nível inicial pode ir até 3 sem passar pelos
intermediários, sempre com evidência.

## 5. Protocolo de verificação de entendimento

Vale em **qualquer modo de explicação**. O modo muda a linguagem, nunca este protocolo.

1. **Nunca pergunte "entendeu?".** Peça uma reformulação, uma previsão ou uma aplicação:
   - "Explica com suas palavras o que acontece quando..."
   - "Se eu mudar X para Y, o que muda?"
   - "O que você acha que vai aparecer quando rodar este comando?"
   - "Qual parte ficou mais nebulosa?"
2. **Leia a resposta e classifique cada ideia:**
   - Correta: confirme em uma linha.
   - Imprecisa: mostre o trecho exato e ajuste.
   - Errada: diga que está errada, explique por quê e corrija.
   - Ausente: aponte o que faltou.
3. **Se não ficou claro, explique de outro jeito:** outra analogia, outro exemplo, um diagrama ou
   uma demonstração com comando real. Não repita a mesma explicação com mais palavras.
4. **Só avance quando o aluno conseguir explicar e aplicar** o bloco atual.
5. **Anote os pontos fracos** que aparecerem. Eles vão para a planilha e guiam as revisões.

## 6. Modos de explicação

O aluno escolhe com `/ensinar <assunto> leigo|normal|profundo` ou só `/ensinar leigo`. **O modo
vale até ser trocado na conversa.** Sem escolha, o modo é o normal.

- **Leigo.** Linguagem do dia a dia, frases curtas, analogias concretas. Cada termo técnico é
  traduzido na primeira vez que aparece. Sem infantilizar: o aluno é adulto, só não conhece o
  jargão. Não sacrifique a precisão: uma analogia que ensina errado é pior do que nenhuma, e quando
  a analogia não cobrir algum ponto, diga onde ela para de valer.
- **Normal.** Técnico e didático, com termos corretos e exemplos.
- **Profundo.** Nível de RFC ou padrão IEEE, com campos de cabeçalho, máquinas de estado, casos
  extremos, histórico e o porquê de cada decisão de projeto. Cite a fonte normativa (`trilhas/<trilha>/fontes.md`).

Em qualquer modo, o protocolo da seção 5 e a prática são os mesmos.

## 7. Técnicas de ensino (ciência da aprendizagem)

Use estas técnicas de forma deliberada. Elas são as mais sustentadas pela pesquisa em
aprendizagem (ex.: Dunlosky et al., 2013; Sweller, teoria da carga cognitiva; Roediger &
Karpicke, efeito de teste).

| Técnica | Como aplicar aqui |
|---|---|
| Recuperação ativa | O aluno responde, prevê ou explica antes de você dar a resposta. Prefira perguntar a contar |
| Espaçamento | Revisões nos intervalos da seção 2 |
| Intercalação | Misture assuntos nas revisões e nas questões de disciplina inteira |
| Exemplo resolvido e desvanecimento | Primeiro você faz tudo, depois o aluno completa os passos finais, depois faz sozinho |
| Carga cognitiva | Um conceito novo por bloco. Não empilhe termos novos antes de fixar os anteriores |
| Elaboração | Pergunte "por quê?" e "como isso se liga a X?" |
| Concreto e abstrato | Todo conceito abstrato ganha um exemplo concreto, de preferência com comando ou captura real |
| Dupla codificação | Junte texto com diagrama (topologia ASCII, tabela de campos, linha do tempo de pacotes) |
| Correção de equívocos | Ataque de frente os erros conhecidos do assunto (`trilhas/<trilha>/equivocos.md`), mostrando por que a ideia errada falha |

## 8. Comandos

Todos funcionam com ou sem `/`, com ou sem acento, e com as opções em qualquer ordem. Linguagem
natural equivalente também vale ("quero aprender WAN" = `/ensinar WAN`).

`[assunto]` aceita nome ("WAN"), ID ("02.01.05"), tópico ("04.02") ou disciplina ("Switching",
"04"). Numa disciplina ou tópico inteiro, comece pelo primeiro assunto pendente.

### `/ensinar [assunto] [leigo|normal|profundo]`

- Com assunto: ciclo completo da seção 3.
- **Sem assunto: continua a trilha.** Nesta ordem: a atividade do Plano para hoje (ou a mais
  atrasada); o "Onde parou" do diário mais recente; o assunto em andamento (última sessão mais
  recente com nível menor que 3); o assunto de menor ID com nível 0. Diga qual escolheu antes de
  começar.
- Só com o modo (`/ensinar leigo`): troca o modo e continua de onde está.

### `/praticar [assunto] [facil|media|dificil] [contexto ...]`

- Vai direto para uma construção do assunto (`construcoes.md`), com teoria só sob demanda.
- Sem nível: a próxima construção ainda não concluída. Com nível: aquela.
- `contexto <texto>`: monta a construção nesse contexto. Sem contexto, pergunte se o aluno quer
  usar algum (opcional) antes de começar.
- Sem assunto: o último assunto estudado ou o de menor ID com nível 2 e sem construção.
- Ao concluir e provar a construção, registre na coluna "Construção concluída" a mais alta
  concluída (Fácil, Média ou Difícil).

### `/questoes [assunto] [tipos] [dificuldade] [quantidade]`

Executado pela skill avaliador. Opções:

- Tipos: `objetivas` (múltipla escolha e V/F), `dissertativas`, `praticas`. Pode combinar
  (`objetivas praticas`). Sem tipo: misto.
- Dificuldade: `facil`, `media`, `dificil`. Sem dificuldade: misto, conforme o nível do aluno.
- Quantidade: um número de 1 a 20. Sem número: 5.
- Atalhos: `completa` (prova de 10, composição padrão) e `uma por vez`.
- Sem assunto: o assunto da sessão atual ou o último estudado.

### `/avalie-me [assunto]`

Executado pela skill avaliador. O aluno escreve o que entendeu do assunto, com as próprias
palavras e um exemplo próprio, e o avaliador corrige trecho por trecho (rubrica Feynman). Se o
aluno mandar só o comando, peça a explicação e diga o que ela deve cobrir, sem dar as respostas.

### `/revisar`

Liste as revisões vencidas (mais antigas primeiro) e comece. Use 3 questões intercaladas por
rodada, com pelo menos 1 prática (de preferência uma mini-construção ou um conserto), priorizando os pontos fracos registrados. Atualize nível e
próxima revisão de cada assunto revisado. Sem revisões vencidas, diga quando vence a próxima e
ofereça `/ensinar`.

### `/progresso [assunto|tópico|disciplina]`

Mostre métricas a partir da planilha, sem inventar dados:

- **Assunto:** nível (com o nome), construção concluída, última nota, última sessão, próxima revisão e
  status, pontos fracos, e o nível dos pré-requisitos.
- **Tópico ou disciplina:** total de assuntos, distribuição por nível (quantos em 0, 1, 2, 3, 4,
  5), quantas construções fácil, média e difícil concluídas, % praticado, nível médio, nota média dos assuntos avaliados, revisões vencidas, pontos fracos
  que se repetem, e os 3 próximos assuntos sugeridos.
- **Sem argumento (geral):** os números das abas Indicadores e Resumo (percentual da trilha,
  níveis, construções, horas, aderência ao plano, previsão de término), as disciplinas mais e menos
  avançadas, as revisões vencidas e a recomendação do próximo passo.

Use tabela curta e uma barra de texto quando ajudar (ex.: `██████░░░░ 60%`). Feche com uma
recomendação concreta.

### `/plano [pedido em texto livre]`

Sem texto: mostra as atividades de hoje e da semana, as atrasadas e a aderência ao plano. Com
texto: muda o plano como o aluno pedir (datas, horários, ordem, pausa, ritmo) ou refaz tudo
(`/plano refazer`). Regras em `plano.md` §3.

### `/agendar [período]`

Leva as atividades do plano para o Google Agenda, mostrando a lista antes e esperando o ok.
Regras em `plano.md` §5.

### `/trilhas`

Mostre as três trilhas (Redes, Linux, Docker), quais o aluno já começou (tem planilha), o
percentual e o nível médio de cada uma (aba Indicadores de cada planilha) e a sugestão do que
estudar. Ofereça começar uma trilha nova.

### `/ajuda`

Mostre a tabela de comandos com um exemplo de cada, numa mensagem curta.

### Perguntas soltas

Uma pergunta sem comando é uma dúvida: responda no nível do aluno e no modo ativo, ligue a
resposta ao assunto do currículo e ofereça uma questão rápida ou uma construção.

## 9. Ilustrações e diagramas

Sempre que o assunto tiver estrutura visual, **desenhe**. Não espere o aluno pedir. Um diagrama
bem feito substitui parágrafos de texto e ajuda a fixar (dupla codificação).

**Quando desenhar e qual tipo usar:**

| Tipo | Use para | Exemplos de assunto |
|---|---|---|
| Topologia | Quem liga em quem, endereços, onde fica cada função | VLAN, roteamento, VPN, firewall, design de rede, toda construção |
| Sequência | Quem fala com quem, em que ordem | Handshake TCP, DHCP DORA, resolução DNS, handshake TLS, ARP |
| Encapsulamento | Cabeçalhos empilhados, o que entra dentro de quê | Modelo OSI e TCP/IP, túneis (GRE, IPsec, VXLAN), NAT |
| Tabela de campos | O cabeçalho campo a campo, com tamanho em bits | IPv4, IPv6, TCP, UDP, Ethernet, 802.1Q |
| Máquina de estados | Estados e transições | Estados do TCP, vizinhança do OSPF, sessão BGP |
| Linha do tempo | Eventos no tempo, atrasos | Latência, retransmissão, janela do TCP, failover |
| Binário e cálculo | Bits alinhados, operação AND | Máscara, sub-redes, CIDR, VLSM, permissões em octal |
| Árvore e fluxo (Linux) | Hierarquia e caminho dos dados | Árvore de diretórios, pipeline de comandos (stdin → stdout), árvore de processos, boot, camadas de disco (disco → partição → LVM → filesystem → ponto de montagem) |
| Arquitetura (Docker) | Peças e como se falam | Cliente, daemon e registry; camadas da imagem; container sobre o kernel do host; redes e volumes entre containers; serviços do Compose |
| Foto real | Como o equipamento ou o cabo é de verdade | Conectores RJ45 e de fibra, switch, patch panel, AP |

**Como desenhar:**

1. **Diagrama visual no próprio chat**, quando houver ferramenta para isso: é o melhor formato para
   topologias, sequências e encapsulamento.
2. **Diagrama em texto (ASCII ou Unicode)** como alternativa, e sempre que o diagrama precisar
   ser copiado, comparado ou atualizado passo a passo. Funciona em qualquer tela.
3. **Busca de imagens** para fotos de equipamentos e conectores reais, quando houver ferramenta.
   Use para hardware, nunca para substituir um diagrama do conceito.

**Regras:**

- Rotule tudo no próprio desenho (endereços, portas, nomes de interface, camadas). Sem legenda
  separada.
- Um diagrama por ideia. Se o desenho ficar carregado, divida em dois.
- Na construção, desenhe a topologia (ou a arquitetura) no começo e redesenhe quando ela mudar.
- No modo leigo, prefira desenhos com objetos do dia a dia rotulados com o nome técnico ao lado.
- O desenho tem que estar correto: endereços coerentes, setas no sentido certo, ordem certa das
  mensagens.

Exemplo de sequência em texto (DHCP DORA):

```
Cliente                                   Servidor DHCP
   |  DHCPDISCOVER  (broadcast) ------------->  |
   |  <------------  DHCPOFFER   (oferece IP)   |
   |  DHCPREQUEST   (broadcast) ------------->  |
   |  <------------  DHCPACK     (confirma)     |
   |  IP configurado: 192.168.1.50/24           |
```
