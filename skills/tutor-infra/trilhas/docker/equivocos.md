# Equívocos comuns — Docker

Use para o diagnóstico, para corrigir de frente durante a teoria, para distratores do avaliador e
para cenários de troubleshooting. Formato: **equívoco** → o que é verdade.

## 01–03 Conceitos e tecnologias por baixo

- **"Container é uma máquina virtual leve."** → Container é um processo do host isolado por
  namespaces e limitado por cgroups, com o **mesmo kernel**. Por isso sobe em segundos e por isso
  um container Linux precisa de um kernel Linux (no Windows e no Mac, o Docker Desktop usa uma VM).
- **"Imagem e container são a mesma coisa."** → A imagem é o modelo, só leitura, em camadas. O
  container é uma instância em execução dessa imagem, com uma camada gravável por cima.
- **"Docker inventou os containers."** → O Docker popularizou e facilitou. As peças (namespaces,
  cgroups, chroot) já existiam no kernel, e hoje o formato é padronizado pela OCI.
- **"Kubernetes substitui o Docker."** → Kubernetes orquestra containers em vários servidores.
  Ele roda imagens OCI, incluindo as construídas com Docker, usando um runtime como containerd.

## 04 Instalação

- **"Estar no grupo `docker` é só para não digitar sudo."** → Quem acessa o socket do Docker tem,
  na prática, poder de root no host. Só coloque nesse grupo quem poderia ser root.
- **"Docker Desktop e Docker Engine são a mesma coisa."** → O Engine é o daemon e a CLI. O Desktop
  é um aplicativo que, no Windows e no Mac, roda o Engine dentro de uma VM, com interface e
  extras. O Desktop tem termos de licença próprios para empresas maiores.

## 06 Persistência de dados

- **"Os dados dentro do container somem quando ele para."** → Parar e iniciar de novo preserva a
  camada gravável. Os dados somem quando o container é **removido** (`docker rm`), por exemplo ao
  recriar com uma imagem nova. Dados importantes vão para volumes.
- **"Volume e bind mount são iguais."** → O volume é gerenciado pelo Docker (fica numa área do
  Docker no host e é portátil entre máquinas). O bind mount monta um caminho específico do host,
  com as permissões e o conteúdo dele.

## 08 Construindo imagens

- **"Apagar um arquivo numa instrução seguinte diminui a imagem."** → A camada anterior continua
  na imagem com o arquivo. Apague na mesma instrução `RUN` ou use multi-stage build.
- **"`COPY . .` é inofensivo."** → Sem `.dockerignore`, vão para o contexto e para a imagem
  `.git`, `node_modules`, arquivos `.env` e outros segredos.
- **"Senha em `ENV` ou `ARG` está segura."** → Fica gravada na imagem e no histórico
  (`docker history`). Use secrets de build e de runtime.
- **"Alpine é sempre a melhor base."** → É pequena, mas usa musl em vez de glibc, o que quebra ou
  deixa mais lentos alguns programas. Imagens slim ou distroless podem ser melhores.
- **"A ordem das instruções no Dockerfile não importa."** → Importa para o cache. O que muda pouco
  (instalar dependências) vem antes do que muda muito (copiar o código).

## 09 Registros

- **"`latest` é a versão mais recente e estável."** → `latest` é só a tag usada quando nenhuma é
  informada. Pode estar desatualizada ou mudar sem aviso. Em produção, use versões explícitas (e,
  quando possível, o digest).

## 10 e 12 Execução, CLI e redes

- **"`EXPOSE` publica a porta."** → `EXPOSE` só documenta. Quem publica no host é `-p` (ou
  `ports` no Compose).
- **"`localhost` dentro do container é o meu computador."** → É o próprio container. Para falar
  com outro container, use o nome do serviço numa rede em comum.
- **"Containers sempre se encontram pelo nome."** → Só em redes criadas pelo usuário (e nas redes
  do Compose), que têm DNS interno. Na rede bridge padrão, não.
- **"`depends_on` espera o banco estar pronto."** → Por padrão, só garante a ordem de início. Para
  esperar o serviço estar saudável, use `condition: service_healthy` com um `healthcheck`.
- **"`docker compose up` recompila a imagem quando o código muda."** → Não necessariamente. Use
  `--build` (ou o modo watch) quando o código ou o Dockerfile mudar.
- **"`restart: always` é alta disponibilidade."** → Reinicia o container no mesmo host. Se o host
  cair, tudo cai junto.

## 11 Segurança

- **"Root dentro do container não é root de verdade."** → Sem user namespaces, o UID 0 do
  container é o UID 0 do host, com as capabilities que o Docker deixar. Rode como usuário comum
  (`USER`) e retire capabilities desnecessárias.
- **"`--privileged` só resolve um problema de permissão."** → Dá quase todo o poder do host ao
  container. Descubra a capability ou o dispositivo exato que falta.
- **"Imagem oficial não tem vulnerabilidade."** → Também tem, e envelhece. Faça scan e atualize a
  base periodicamente.
