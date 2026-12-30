# Construções — Docker

Regras gerais (três construções, contexto, formato, acompanhamento, segurança) em
`references/construcoes.md`.

## 1. Ambientes

| Ambiente | Bom para |
|---|---|
| Docker Engine numa VM Linux (a da trilha Linux) | **O padrão da trilha.** Comportamento real do Docker no Linux, redes, volumes, segurança |
| Docker Desktop (Windows ou Mac) | Começar rápido, desenvolvimento local. Lembre que ele roda numa VM por baixo |
| Docker Engine no Linux instalado no PC | Desempenho e comportamento reais |
| Raspberry Pi ou homelab | Serviços de verdade rodando 24h, com Compose |
| Registry local ou gratuito (Docker Hub, GitHub Container Registry) | Publicar e baixar imagens próprias |
| CI gratuito (ex.: GitHub Actions) | Build e testes automáticos de imagens |
| Cluster local (ex.: kind, minikube, k3s) | Introdução a Kubernetes, só na disciplina 14 |

Regras específicas:

- Não use `--privileged`, montagem do socket do Docker ou rede `host` sem explicar o risco e sem
  necessidade real.
- Limpe o que as construções deixam (`docker system df` e `docker system prune`, sempre
  explicando o que será apagado antes).

## 2. Exemplos de contexto

Só para ilustrar: vale para qualquer assunto e qualquer contexto que o aluno trouxer.

| Assunto | Contexto | Ideia de construção |
|---|---|---|
| Docker Compose | Automação predial | Ferramenta de supervisão (ex.: Node-RED) com banco de dados e painel, tudo em Compose |
| Dockerfile | Desenvolvimento de software | Containerizar uma aplicação Java com build multi-stage |
| Using Databases | Desenvolvimento de software | Banco de dados em container com volume, backup e restauração |
| Docker Networks | Automação predial | Separar em redes diferentes o coletor de dados (que fala com os controladores) e o painel |

## 3. Banco de construções por disciplina

| Disciplina | Fácil | Média | Difícil |
|---|---|---|---|
| 01 Introdução | Rodar o primeiro container e ver que ele é um processo no host (`ps` no host) | Comparar o mesmo serviço numa VM e num container (tempo de subida, memória, isolamento) | Explicar e provar, com comandos, o que o container compartilha e o que isola do host |
| 02 Pré-requisitos | Revisão prática de permissões e shell na VM | Script de shell que prepara um ambiente para containers | Diagnóstico de permissões num volume montado com UID diferente |
| 03 Tecnologias por baixo | Ver os namespaces de um container em `/proc` | Ver os limites de cgroup aplicados por `--memory` e `--cpus` | Montar um ambiente isolado com `unshare` e overlayfs e comparar com um container Docker |
| 04 Instalação | Instalar o Docker e rodar `hello-world` | Instalar o Docker Engine numa VM Linux pelo repositório oficial, com os passos pós-instalação | Instalação segura: rootless mode ou acesso controlado ao socket, e consertar um daemon que não sobe |
| 05 Básico do Docker | Baixar, rodar, listar, parar e remover containers | Rodar um servidor web publicando a porta e servindo uma página própria | Ciclo completo de um serviço: rodar, atualizar a imagem sem perder dados e voltar a versão anterior |
| 06 Persistência de dados | Ver os dados sumirem ao remover o container | Banco de dados com volume nomeado, sobrevivendo à recriação do container | Backup e restauração de um volume, e consertar um bind mount com problema de permissão |
| 07 Imagens de terceiros | Rodar uma ferramenta de linha de comando em container | Subir um banco de dados oficial com configuração por variáveis de ambiente | Escolher e avaliar uma imagem de terceiros (origem, tamanho, vulnerabilidades, usuário) e justificar |
| 08 Construindo imagens | Dockerfile simples para uma aplicação | Imagem multi-stage, com cache eficiente e `.dockerignore` | Reduzir uma imagem grande a menos da metade, sem quebrar a aplicação, provando com números |
| 09 Registros | Publicar uma imagem no Docker Hub | Estratégia de tags (versão, commit) e publicação num registry alternativo | Registry privado próprio com autenticação, usado por outra máquina |
| 10 Executando containers | Rodar containers com variáveis de ambiente, portas e nomes | Aplicação com dois ou mais serviços em Docker Compose, com healthcheck | Compose completo (app, banco, proxy reverso, volumes, redes separadas, limites), e consertar um serviço que não sobe |
| 11 Segurança | Rodar um container com usuário não root | Fazer scan de uma imagem e corrigir as vulnerabilidades críticas | Endurecer um container (read-only, sem capabilities extras, sem root, limites), provando que a aplicação continua funcionando |
| 12 Docker CLI | Inspecionar imagens, containers, volumes e redes | Rede própria com resolução por nome entre containers | Diagnosticar um problema de rede entre containers usando só a CLI e ferramentas de rede |
| 13 Experiência de desenvolvimento | Ambiente de desenvolvimento com hot reload | Rodar os testes da aplicação em container | Pipeline de CI que constrói, testa, faz scan e publica a imagem |
| 14 Deploy | Deploy da aplicação com Compose num servidor | Serviço replicado com Docker Swarm | Mesma aplicação num cluster Kubernetes local (Deployment, Service, ConfigMap) e comparar com o Compose |
