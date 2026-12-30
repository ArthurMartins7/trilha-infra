# Fontes — Docker

Regras de citação em `references/fontes.md`.

## Camada 1: documentação oficial e especificações

- **Documentação do Docker** (docs.docker.com): Dockerfile reference, Docker CLI reference,
  Docker Engine, redes, armazenamento, segurança e Docker Compose.
- **Compose Specification** (compose-spec.io).
- **Especificações da Open Container Initiative (OCI):** Image Spec, Runtime Spec e Distribution
  Spec (opencontainers.org).
- **man pages do Linux:** `namespaces(7)`, `cgroups(7)`, `capabilities(7)`, `user_namespaces(7)`
  e a documentação do overlayfs no kernel.
- **Documentação do Kubernetes** (kubernetes.io).
- **NIST SP 800-190**, *Application Container Security Guide*.
- **CIS Docker Benchmark** (Center for Internet Security).

## Camada 2: livros de referência

- **Nigel Poulton**, *Docker Deep Dive*. Principal livro da trilha.
- **Jeff Nickoloff e Stephen Kuenzli**, *Docker in Action* (2ª ed.).
- **Liz Rice**, *Container Security*. Namespaces, cgroups, capabilities e segurança (modo
  profundo).
- **Burns, Beda, Hightower e Villalba**, *Kubernetes: Up and Running* (para a introdução a
  Kubernetes).

## Camada 3: documentação de ferramentas e indústria

- Documentação de scanners de imagem (ex.: Trivy, Docker Scout).
- Documentação de CI (ex.: GitHub Actions) para a disciplina 13.
- Documentação dos registries (Docker Hub, GitHub Container Registry, registries das clouds).
- Documentação dos orquestradores (Docker Swarm, Nomad) e das plataformas PaaS.

## Mapa: disciplina → fontes principais

| Disciplina | Documentação | Livro |
|---|---|---|
| 01 Introdução | docs.docker.com (overview), OCI | Poulton |
| 02 Pré-requisitos | trilha Linux (permissões, shell, script) | Shotts (trilha Linux) |
| 03 Tecnologias por baixo | `namespaces(7)`, `cgroups(7)`, overlayfs, OCI Runtime Spec | Rice; Poulton |
| 04 Instalação | docs de instalação do Docker Desktop e do Docker Engine, "Linux post-installation steps" | Poulton |
| 05 Básico do Docker | docs "Get started" | Poulton |
| 06 Persistência de dados | docs de storage (volumes, bind mounts, tmpfs) | Poulton; Nickoloff |
| 07 Imagens de terceiros | páginas oficiais das imagens no Docker Hub | Nickoloff |
| 08 Construindo imagens | Dockerfile reference, docs de build (cache, multi-stage), OCI Image Spec | Poulton |
| 09 Registros | docs do Docker Hub e dos registries, OCI Distribution Spec | Poulton |
| 10 Executando containers | `docker run` reference, Compose Specification | Poulton; Nickoloff |
| 11 Segurança | docs de segurança do Docker Engine, NIST SP 800-190, CIS Docker Benchmark, `capabilities(7)` | Rice |
| 12 Docker CLI | Docker CLI reference, docs de redes | Poulton |
| 13 Experiência de desenvolvimento | docs de Compose (watch, develop), docs de CI | Nickoloff |
| 14 Deploy | docs do Swarm, do Kubernetes, do Nomad e das plataformas PaaS | Burns et al.; Poulton |
