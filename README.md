# Trilha Infra

Ecossistema de estudo de **Redes, Linux e Docker** com o Claude: um tutor que ensina seguindo os
roadmaps do [roadmap.sh](https://roadmap.sh), com prática de verdade, plano de estudos, revisões,
progresso e histórico na conta de cada pessoa.

| Trilha | Roadmap | Assuntos |
|---|---|---|
| Redes | [network-engineer](https://roadmap.sh/network-engineer) | 197 |
| Linux | [linux](https://roadmap.sh/linux) | 102 |
| Docker | [docker](https://roadmap.sh/docker) | 56 |

## Como funciona

- **Praticar é construir.** Todo assunto tem três construções (fácil, média e difícil): estudou
  VPN, sobe uma VPN; estudou systemd, cria um serviço; estudou Compose, sobe uma aplicação com
  vários containers. Dá para aplicar as práticas num contexto seu (ex.: o seu trabalho).
- **Entendimento verificado.** Em qualquer modo (leigo, normal ou profundo), o tutor confere se você
  entendeu, corrige e explica de outro jeito até ficar claro.
- **Avaliação rigorosa.** Questões objetivas, dissertativas e práticas em três dificuldades, com
  gabarito fechado antes da sua resposta e correção trecho por trecho.
- **Plano e progresso.** Triagem no primeiro uso, plano personalizável pelo chat, revisões
  espaçadas, indicadores, diário por tópico e integração com o Google Agenda.
- **Melhoria contínua.** Feedback no fim das sessões, regras pessoais e auditoria para evoluir as
  skills.

## Começar

1. Em **Configurações → Capacidades** do Claude, ligue a execução de código e criação de arquivos.
2. Baixe os três arquivos de [`dist/`](dist/): `tutor-infra.zip`, `avaliador.zip` e
   `feedback.zip`.
3. Envie cada um na área de skills (ou de plugins) do Claude.
4. Numa conversa nova, mande `/ensinar redes`, `/ensinar linux` ou `/ensinar docker`.

O passo a passo completo, os comandos e como tudo funciona estão no
**[COMO-USAR.md](COMO-USAR.md)**.

## Estrutura

```
dist/        pacotes prontos para instalar
skills/
  tutor-infra/   o tutor: regras gerais (references/) e uma pasta por trilha (trilhas/)
  avaliador/     questões e correção
  feedback/      feedback e auditoria
```

## Adaptar para você

Para criar a sua versão, use **Use this template** (se disponível) ou clone o repositório e troque
o remoto. Detalhes na seção "Usar ou adaptar em outra conta" do [COMO-USAR.md](COMO-USAR.md).

Os roadmaps são do [roadmap.sh](https://roadmap.sh). O agrupamento em disciplinas e tópicos, as
construções e o material de apoio são deste projeto.
