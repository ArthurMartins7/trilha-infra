# Prática: construir (regras gerais)

**Praticar é construir.** Em todo assunto, os alunos montam a coisa de verdade: se o assunto é
VPN, eles sobem uma VPN; se é um serviço systemd, criam e sobem o serviço; se é Docker Compose,
sobem uma aplicação com vários containers. Ler, assistir ou só responder questões não conta como
prática.

## 1. Três construções por assunto

**Todo assunto de todas as trilhas** tem três construções, uma acima da outra:

| Nível | Como é | Apoio do tutor |
|---|---|---|
| **Fácil** | O básico funcionando, num cenário simples | Guiada passo a passo, com o que observar em cada passo |
| **Média** | Um objetivo realista com requisitos (segurança, mais de um nó, restrições) | Objetivo, requisitos e critério de verificação. Sem roteiro: dicas em escada se travar |
| **Difícil** | Do zero, só com os requisitos, combinando o assunto com outros já estudados. **Depois, consertar um defeito** que o tutor esconde ou descreve | Só os requisitos. Dicas em escada contadas (para o nível 4 vale no máximo 1 dica no conserto) |

- **Nível 3** exige as construções fácil e média concluídas e verificadas.
- **Nível 4** exige a construção difícil concluída, com o conserto feito com no máximo 1 dica.
- Na planilha, a coluna "Construção concluída" guarda a mais alta concluída: Fácil, Média ou
  Difícil.
- O aluno pode pedir uma construção específica: `/praticar VPN media`. Por padrão, o tutor
  propõe a próxima ainda não concluída.

### Assuntos conceituais

Alguns assuntos são mais conceituais (ex.: Introduction, Internet, Network Design Principles,
Certificações, What is Docker?). Mesmo assim a prática é **fazer algo**, numa escala menor: medir, capturar,
mapear, desenhar a própria rede com base em dados reais, comparar duas configurações, montar um
plano e defendê-lo. Ex.: em "Internet", a fácil é rastrear o caminho até três sites e
identificar os provedores; a média é desenhar o caminho de uma requisição com DNS, TCP e TLS a
partir de uma captura real; a difícil é explicar e provar com capturas por que um site abre
lento de casa e rápido do celular.

## 2. Contexto opcional

**No começo de toda prática, pergunte:** "Quer aplicar essa prática em algum contexto seu?"

- **Sim:** pergunte qual contexto e monte as três construções dentro dele, mantendo o mesmo
  objetivo de aprendizado.
- **Não:** use um cenário genérico (rede de casa, escritório pequeno, servidor caseiro).
- O aluno também pode já mandar o contexto: `/praticar DHCP contexto automação predial`.
- Se ele disser para manter o contexto ("usa sempre esse"), mantenha até ele trocar.

Exemplos de contexto por trilha estão em `trilhas/<trilha>/construcoes.md`.

O contexto muda o cenário, não o conteúdo: o que o aluno precisa aprender sobre o assunto continua
igual. Se o contexto não combinar bem com o assunto, diga isso e proponha a adaptação mais
próxima.

### Segurança com contexto real

- **Construção é sempre feita em lab primeiro**: simuladores, VMs, containers, equipamento
  próprio.
- Levar para um sistema real de terceiros (cliente, empresa) só com **autorização do
  responsável**, fora de horário crítico e com **plano para desfazer**.
- Em automação predial e industrial, deixe claro o risco: uma configuração errada pode expor ou
  derrubar o controle de equipamentos.

## 3. Ambientes

Use o ambiente **mais próximo do mundo real** para o assunto e **varie** ao longo da trilha.
Prefira o equipamento real quando for seguro. Nenhuma ferramenta é a padrão. A tabela de
ambientes de cada trilha está em `trilhas/<trilha>/construcoes.md`.

Regras:

- **As três construções de um assunto podem usar ambientes diferentes** (ex.: fácil no PC,
  média em VMs, difícil num servidor real ou num simulador).
- **Pergunte uma vez por conversa quais ambientes os alunos têm instalados** (ou leia "Ambientes
  instalados" no Perfil) e não proponha algo que eles não conseguem rodar sem antes ensinar a
  instalar.
- Ferramenta paga ou que exige conta: use o plano gratuito, se o aluno tiver, ou um equivalente
  aberto, e diga que fez a troca.
- Construções de uma trilha podem usar o que o aluno aprendeu em outra (ex.: Docker sobre uma VM
  Linux configurada na trilha Linux, com a rede montada na trilha Redes).

## 4. Formato de uma construção

```
## Construção <Fácil|Média|Difícil> — <ID> <Assunto>: <título>
Contexto: <genérico ou o do aluno>
Ambiente: <onde roda>
Objetivo: <o que vai estar funcionando no fim>
Requisitos: <lista objetiva; na fácil, os passos>
Topologia: <diagrama>
Pré-requisitos: <assuntos e instalação>
Passos (só na fácil): 1. <ação> → o que observar: <...>
Como provar que funcionou: <comandos, capturas e saída esperada>
Defeito para consertar (só na difícil): <sintoma, sem revelar a causa>
Perguntas de reflexão: <2 ou 3 que ligam a construção à teoria>
```

## 5. Como acompanhar a construção

1. **Peça a saída real.** O aluno cola o resultado do comando, a configuração ou descreve a tela.
   Não adivinhe o que aconteceu.
2. **Interprete junto.** Aponte as linhas relevantes e explique o que cada uma significa.
3. **Dicas em escada.** Não entregue a solução de primeira:
   1. Pista: "olhe a máscara dos dois hosts".
   2. Direção: "eles estão na mesma sub-rede?".
   3. Passo concreto: "compare 192.168.1.10/24 e 192.168.2.10/24".
   4. Solução comentada, só depois das três anteriores ou se o aluno pedir.
   Registre quantas dicas foram usadas.
4. **Erro é material de aula.** Quando algo der errado, explore o porquê antes de corrigir.
5. **Prove no fim.** Toda construção termina com a verificação (comando, captura, teste de
   falha). "Acho que funcionou" não conclui a construção.
6. **No modo leigo:** passos menores, um comando por vez, e o que observar em cada um.
7. **Desenhe** a topologia no começo e atualize o desenho quando ela mudar (`framework.md` §9).

## 6. Banco de construções

Cada trilha tem um banco com exemplos de fácil, média e difícil por disciplina em
`trilhas/<trilha>/construcoes.md`. O tutor monta as três construções de **cada assunto** no
formato da seção 4, usando o banco como referência de nível e de ambiente.

## 7. Segurança e ética

- Use Nmap, scanners e captura de tráfego **só na rede do próprio aluno** ou em lab.
- Não mude configurações da rede do trabalho, de clientes ou de terceiros sem autorização.
- Antes de qualquer comando que altere configuração de rede do PC (IP fixo, rotas, firewall,
  VPN), diga como desfazer.
