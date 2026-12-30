# Currículo — Docker

Base: todos os assuntos do roadmap oficial **roadmap.sh/docker** (lista extraída do repositório do
roadmap.sh no GitHub). Os nomes dos assuntos ficam em inglês, como no roadmap, para facilitar
buscas. O agrupamento em disciplinas e tópicos foi feito para esta trilha, seguindo as seções
do roadmap.

Total: 14 disciplinas, 56 assuntos.

## Como ler

- Hierarquia: **Disciplina → Tópico → Assunto**.
- ID: `DD.TT.AA`, único dentro da trilha. Fora dela, cite com a trilha antes
  (ex.: `Docker 01.01.02`). O mesmo ID é usado na planilha de progresso da trilha.
- Tamanho, para o plano de estudos (`plano.md`): **P** pequeno, **M** médio, **G** grande.
- `[PS]` = assunto usado no Projeto Servidor (`projeto-servidor.md`).

## Ordem de estudo

- A ordem das disciplinas é a ordem sugerida. O aluno pode pular para o que precisa; antes,
  confira os pré-requisitos naturais e ofereça uma revisão rápida dos que estiverem abaixo do
  nível 2.
- A disciplina 02 (Pré-requisitos) depende da trilha Linux. Se o aluno já tiver nível ≥ 2
  nos assuntos equivalentes da trilha Linux (permissões, shell, script), faça só um
  diagnóstico rápido e siga.
- A disciplina 03 (Tecnologias por baixo) pode vir depois da 05 para quem quer colocar a
  mão na massa primeiro. Não deixe de estudá-la: é o que explica o comportamento dos
  containers.
- A disciplina 14 (Deploy) traz Kubernetes só como introdução. Kubernetes é uma trilha
  inteira por si só.

## 01 Introdução

### 01.01 Por que containers

- `01.01.01` **What is Docker?** — o que é o Docker e o que ele resolve · M
- `01.01.02` **What are Containers?** — processo isolado com sua própria visão do sistema · M
- `01.01.03` **Need for Containers** — "na minha máquina funciona" e outros problemas · P
- `01.01.04` **Bare Metal vs VM vs Containers** — diferenças de isolamento, custo e desempenho · M
- `01.01.05` **Docker and OCI** — padrões abertos de imagem e runtime · M

## 02 Pré-requisitos

### 02.01 Base necessária

- `02.01.01` **Package Managers** — apt, npm, pip e afins dentro de imagens · P
- `02.01.02` **Users / Groups Permissions** — usuários, grupos e permissões no Linux · M
- `02.01.03` **Shell Commands** — comandos de shell usados com Docker · M
- `02.01.04` **Shell Scripting** — scripts de entrypoint e automação · M
- `02.01.05` **Programming Languages** — como cada linguagem vira imagem · P
- `02.01.06` **Application Architecture** — monolito, serviços, estado e configuração · M

## 03 Tecnologias por baixo

### 03.01 Isolamento no kernel

- `03.01.01` **Underlying Technologies** — visão geral do que faz um container existir · M
- `03.01.02` **What are Namespaces?** — pid, net, mnt, uts, ipc, user · G
- `03.01.03` **cgroups** — limites de recursos · M
- `03.01.04` **Union Filesystems** — camadas e overlayfs · M

## 04 Instalação

### 04.01 Instalação e configuração

- `04.01.01` **Installation Setup** — escolher entre Desktop e Engine · P · [PS]
- `04.01.02` **Docker Desktop** — Windows, Mac e Linux com interface · M
- `04.01.03` **Docker Engine** — instalação no Linux, grupo docker e segurança · M · [PS]

## 05 Básico do Docker

### 05.01 Primeiros passos

- `05.01.01` **Docker Basics** — imagem, container, registry: o ciclo básico · G · [PS]

## 06 Persistência de dados

### 06.01 Dados em containers

- `06.01.01` **Data Persistence in Docker** — o que some e o que fica · M · [PS]
- `06.01.02` **Ephemeral FS** — a camada gravável e por que ela é descartável · M
- `06.01.03` **Volume Mounts** — volumes gerenciados pelo Docker · M · [PS]
- `06.01.04` **Bind Mounts** — montar um diretório do host · M

## 07 Imagens de terceiros

### 07.01 Usando imagens prontas

- `07.01.01` **Using Third Party Images** — escolher e confiar em imagens prontas · M
- `07.01.02` **Using Databases** — banco de dados em container · M · [PS]
- `07.01.03` **Command Line Utilities** — ferramentas de linha de comando em container · P

## 08 Construindo imagens

### 08.01 Dockerfile e build

- `08.01.01` **Building Container Images** — o processo de build · M · [PS]
- `08.01.02` **Dockerfile** — instruções, contexto e boas práticas · G · [PS]
- `08.01.03` **Efficient Layer Caching** — ordem das instruções e cache · M
- `08.01.04` **Reducing Image Size** — imagens base enxutas e multi-stage · M

## 09 Registros de imagens

### 09.01 Registries

- `09.01.01` **Container Registries** — onde as imagens moram · M
- `09.01.02` **DockerHub** — o registry público padrão · P
- `09.01.03` **DockerHub Alternatives** — GHCR, ECR, GCR, ACR e registry próprio · M
- `09.01.04` **Image Tagging Best Practices** — tags, versões e digests · M · [PS]

## 10 Executando containers

### 10.01 Execução

- `10.01.01` **Running Containers** — ciclo de vida de um container · M
- `10.01.02` **docker run** — opções essenciais do docker run · M
- `10.01.03` **Docker Compose** — vários serviços num arquivo · G · [PS]
- `10.01.04` **Runtime Configuration Options** — env, portas, limites, restart, healthcheck · M · [PS]

## 11 Segurança de containers

### 11.01 Segurança

- `11.01.01` **Container Security** — visão geral de ameaças e defesas · M · [PS]
- `11.01.02` **Image Security** — scan, imagens mínimas, origem confiável · M
- `11.01.03` **Runtime Security** — usuário não root, capabilities, read-only · G · [PS]

## 12 Docker CLI

### 12.01 Comandos do dia a dia

- `12.01.01` **Docker CLI** — visão geral da linha de comando · M
- `12.01.02` **Docker Images** — listar, inspecionar, apagar e limpar imagens · M
- `12.01.03` **Containers** — listar, inspecionar, logs, exec · M
- `12.01.04` **Docker Volumes** — criar, listar, inspecionar e limpar volumes · P
- `12.01.05` **Docker Networks** — bridge, host, redes próprias e DNS interno · G · [PS]

## 13 Experiência de desenvolvimento

### 13.01 Desenvolver com containers

- `13.01.01` **Developer Experience** — fluxo de desenvolvimento com Docker · P
- `13.01.02` **Hot Reloading in Docker** — recarregar código sem rebuild · M
- `13.01.03` **Debuggers in Docker** — depurar dentro do container · M
- `13.01.04` **Tests** — rodar testes em containers · M
- `13.01.05` **Continuous Integration (CI)** — build e testes automáticos · G

## 14 Deploy

### 14.01 Colocar no ar

- `14.01.01` **Deploying Containers** — visão geral das opções de deploy · M · [PS]
- `14.01.02` **PaaS Options** — plataformas que rodam containers por você · M
- `14.01.03` **Kubernetes** — orquestração em escala (introdução) · G
- `14.01.04` **Docker Swarm** — orquestração simples do próprio Docker · M
- `14.01.05` **Nomad** — orquestrador da HashiCorp · P
