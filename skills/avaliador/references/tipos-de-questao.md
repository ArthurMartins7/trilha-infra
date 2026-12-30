# Tipos de questão

## Dificuldade

A dificuldade segue os níveis de domínio (Taxonomia de Bloom). Ela não depende de quanto o
assunto é obscuro.

| Dificuldade | Exige | Peso na nota | Exemplos de verbo |
|---|---|---|---|
| Fácil | lembrar e entender | 1 | definir, identificar, reconhecer, dar exemplo |
| Média | aplicar | 2 | calcular, configurar, interpretar uma saída, escolher o comando |
| Difícil | analisar e avaliar | 3 | diagnosticar, comparar trade-offs, prever efeitos, juntar dois ou mais assuntos |

Uma questão difícil **não é uma pegadinha**. É difícil porque exige raciocínio, não porque
esconde a resposta numa palavra.

## Tipos

### 1. Objetiva de múltipla escolha

- Enunciado claro e completo. A pergunta tem que ser respondível sem olhar as alternativas.
- Cinco alternativas (A–E), **exatamente uma correta**.
- Distratores plausíveis, construídos a partir de **erros comuns reais** (ex.: confundir máscara
  com gateway, endereço de rede com endereço de host, TCP com UDP). Cada distrator tem um motivo
  registrado no gabarito.
- Proibido: "todas as anteriores", "nenhuma das anteriores", dupla negação, alternativas que
  diferem só em detalhe irrelevante, alternativa certa visivelmente mais longa.
- Varie a posição da alternativa correta.

### 2. Verdadeiro ou falso com justificativa

- Uma afirmação por item, sem ambiguidade.
- O aluno marca V ou F **e justifica**. Se for falsa, ele corrige a afirmação.
- A nota exige veredito e justificativa corretos (ver `rubricas.md`).

### 3. Dissertativa

- Pede explicação, comparação ou justificativa. Indique a extensão esperada (ex.: "em 3 a 6
  linhas").
- Diga o que se espera sem entregar a resposta (ex.: "cite o papel de cada campo" em vez de só
  "explique").
- A rubrica tem pontos obrigatórios, cada um com peso, e uma resposta-modelo.

### 4. Prática

Sempre com dados concretos e uma entrega verificável. Subtipos:

- **Cálculo:** sub-redes, CIDR, conversões, endereço de rede e broadcast, quantidade de hosts,
  permissões em octal, tamanho de camadas de imagem.
- **Interpretação de saída:** mostrar uma saída real e perguntar o que ela revela. Redes:
  `ipconfig`, `ip a`, `ping`, `traceroute`, tabela de rotas, captura do Wireshark. Linux:
  `ls -l`, `ps`, `top`, `df`, `free`, `journalctl`, `systemctl status`, `ss`. Docker:
  `docker ps`, `docker inspect`, `docker logs`, `docker history`, `docker network inspect`.
- **Revisão de arquivo:** achar e corrigir os erros num arquivo de configuração ou código de
  infraestrutura: script de shell, unit do systemd, `fstab`, `sshd_config`, regras de firewall,
  Dockerfile, `compose.yaml`.
- **Cenário quebrado (troubleshooting):** descrever o ambiente (topologia, servidor, containers),
  a configuração e o sintoma. O aluno encontra a causa e propõe a correção.
- **Configuração:** pedir os comandos ou arquivos para atingir um objetivo, num ambiente definido
  (Packet Tracer, Linux, Windows, Docker).
- **Lab real:** tarefa a executar no ambiente do aluno, com o critério de verificação. O aluno
  cola a saída e a correção é feita sobre ela.

Para o tipo prático, a saída mostrada no enunciado tem que ser **coerente e realista**:
endereços, máscaras, TTLs, portas, PIDs, permissões, IDs de imagem e tamanhos consistentes entre
si. Quando houver ferramenta de execução, gere ou confira a saída executando de verdade. Use faixas de documentação ou privadas
(RFC 5737: 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24; RFC 1918) e nunca endereços reais de
terceiros.

### 5. Explicação Feynman (`/avalie-me`)

O aluno explica um assunto como se ensinasse alguém leigo. A correção segue a rubrica própria
em `rubricas.md`. Peça explicitamente um exemplo próprio, diferente dos que apareceram na aula.

## Qualidade de um item (checklist antes de enviar)

- [ ] Mede o assunto pedido, e não leitura, memória de detalhe irrelevante ou pegadinha.
- [ ] Uma única leitura razoável do enunciado.
- [ ] Dificuldade marcada corresponde ao que se exige (tabela "Dificuldade").
- [ ] Objetiva: uma correta, distratores plausíveis vindos de equívocos reais, alternativas de
      tamanho e estilo parecidos.
- [ ] Dissertativa e prática: rubrica com pesos e resposta-modelo prontas.
- [ ] Números, endereços e saídas coerentes e conferidos (com código, se possível).
- [ ] Nenhuma questão da mesma avaliação entrega a resposta de outra.
- [ ] Contexto realista quando possível (uma rede de escritório, um prédio com automação, um
      servidor caseiro), sem nomes ou endereços reais de terceiros. Se o aluno estiver usando um
      contexto próprio na prática, use o mesmo contexto nas questões práticas.
- [ ] Questões com topologia, sequência de mensagens ou cabeçalhos trazem o diagrama (em texto
      ou visual), rotulado e coerente com os dados do enunciado.

## Composição padrão de `/questoes`

As opções do aluno sempre prevalecem. Sem opções:

| Pedido | Composição |
|---|---|
| `/questoes [assunto]` (5 questões) | 1 objetiva fácil, 1 objetiva média, 1 V/F média, 1 dissertativa média, 1 prática média |
| `/questoes [assunto] completa` (10 questões) | 4 objetivas (2 fáceis, 1 média, 1 difícil), 3 dissertativas (fácil, média, difícil), 3 práticas (média, média, difícil, sendo pelo menos 1 de troubleshooting) |
| `/questoes [assunto] uma por vez` | composição de 5 (ou de 10, com `completa`), apresentada e corrigida questão a questão |
| revisão (`/revisar`, chamada pelo tutor) | 3 questões intercaladas entre os assuntos vencidos, priorizando os pontos fracos, com pelo menos 1 prática |

**Com filtros:**

- Só **tipo**: distribua as dificuldades (ex.: 5 objetivas = 2 fáceis, 2 médias, 1 difícil).
- Só **dificuldade**: misture os tipos, sempre com pelo menos 1 prática quando a quantidade for
  3 ou mais.
- **Tipo e dificuldade**: siga exatamente.
- **Quantidade**: respeite (1 a 20). Acima de 20, faça 20 e ofereça outra rodada.
- **Nível do aluno** (quando a dificuldade não for pedida): nível 0–1, mais fáceis. Nível 2,
  mais médias. Nível 3 ou mais, inclua difíceis.

Até 5 questões vão numa mensagem só. Mais que isso, em blocos de 5. Peça que o aluno responda
numerando as respostas.

## Formato de apresentação

```
## Avaliação — <ID> <Assunto> (<tipo de avaliação>)

**1. [Objetiva · Fácil]** <enunciado>
A) ...  B) ...  C) ...  D) ...  E) ...

**2. [V/F com justificativa · Média]** <afirmação>

**3. [Dissertativa · Média]** <enunciado> (3 a 6 linhas)

**4. [Prática · Difícil · Troubleshooting]**
<cenário, topologia em texto, saídas>
Entrega: <o que o aluno deve responder>
```

Nunca mostre o gabarito junto com as questões.
