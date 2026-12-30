# Projeto 1 — Servidor de Progresso

Objetivo: tirar o controle de progresso das planilhas e colocá-lo num servidor próprio, montado do
zero pelos alunos. É o projeto que junta as três trilhas: **Redes** (rede, DNS, firewall, VPN),
**Linux** (instalação, usuários, serviços, discos, scripts) e **Docker** (a aplicação roda em
containers com Compose). Cada etapa da montagem é prática de assuntos das trilhas.

**Status: planejado para mais pra frente.** Comece quando estes assuntos estiverem no nível 2 ou
mais: em Redes, as disciplinas 01 a 04 e os tópicos 08.02 e 08.03; em Linux, as disciplinas 01 a
03, 07, 08 e o tópico 12.02; em Docker, as disciplinas 05, 06 e 10. Antes disso, o tutor só
menciona o projeto quando um assunto `[PS]` for estudado ("isso aqui você vai usar no servidor").

## Divisão de responsabilidades

| O Claude faz | Os alunos fazem |
|---|---|
| UX/UI da aplicação | Escolher e preparar o hardware |
| Backend, regras de negócio e banco de dados | Instalar o Linux (server) |
| Migração dos dados da planilha | Configurar a rede: IP fixo, gateway, DNS |
| Documentação de deploy passo a passo | SSH com chave e firewall |
| Revisão do que os alunos configuraram | Publicar com Docker Compose, backup e monitoramento |

O tutor **não faz a parte dos alunos por eles**. Ele ensina, orienta com dicas em escada e revisa.

## Etapas (cada uma ligada a assuntos das trilhas)

IDs com o nome da trilha antes (ex.: `Linux 08.01.05`).

| # | Etapa | Assuntos praticados |
|---|---|---|
| 0 | Hardware: PC antigo, mini PC, Raspberry Pi ou VM | Redes 05.01 |
| 1 | Instalar o Linux server e fazer o primeiro acesso | Linux 01.01.02, 02.01.04 |
| 2 | Usuários, grupos e sudo (sem usar root no dia a dia) | Linux 07.01.02, 07.01.03, 03.02.01 |
| 3 | Pacotes e atualizações automáticas de segurança | Linux 09.01.01, 09.01.05 |
| 4 | Rede: IP fixo (ou reserva no DHCP do roteador), máscara, gateway, DNS | Redes 01.02.09, 04.01, 04.02.01, 08.02.02 · Linux 12.01.01, 12.01.07 |
| 5 | Testes de conectividade e diagnóstico | Redes 16.01, 16.03 · Linux 05.02.01 |
| 6 | Acesso remoto: SSH com chave, desativar login por senha | Redes 08.03.04 · Linux 12.02.05 |
| 7 | Firewall: liberar só o necessário | Redes 12.01 · Linux 12.03.01 |
| 8 | Disco para dados (montagem permanente) | Linux 10.01.04, 10.01.05 |
| 9 | Instalar o Docker Engine com segurança | Docker 04.01.03, 11.01.03 |
| 10 | Publicar a aplicação com Docker Compose (o Claude entrega a aplicação, o Dockerfile e o Compose) | Docker 08.01.02, 10.01.03, 10.01.04, 06.01.03, 07.01.02, 12.01.05 · Redes 08.03.01, 01.02.11 |
| 11 | Nome amigável na rede local (DNS local ou hosts) | Redes 08.02.01 |
| 12 | HTTPS na rede local (proxy reverso em container) | Redes 08.03.02 |
| 13 | Backup automatizado dos volumes e do banco, com script e agendamento | Linux 13.01.01, 03.02.02, 12.02.06 |
| 14 | Serviço systemd ou política de restart para subir tudo no boot | Linux 08.01.01, 08.01.05 |
| 15 | Monitoramento com Prometheus e Grafana (em containers) | Redes 18.01 · Linux 05.01.01, 05.01.05 |
| 16 (opcional) | VLAN separando o homelab (exige switch gerenciável) | Redes 06.02.01 |
| 17 (opcional) | Acesso de fora de casa por VPN | Redes 13.01 |
| 18 (opcional) | Atualização da aplicação por tag de versão, com rollback | Docker 09.01.04, 14.01.01 |

## Requisitos da aplicação (para quando o projeto começar)

- Importar os CSVs exportados das planilhas "Progresso – <Trilha>", com as mesmas colunas e IDs.
- Mostrar trilhas (Redes, Linux, Docker), disciplinas, tópicos e assuntos com nível e status.
- Mostrar as revisões do dia e as vencidas.
- Guardar o histórico de sessões, notas e pontos fracos por assunto.
- A trilha é uma só. Separar o progresso por aluno é opcional, e só se os alunos pedirem.
- Ter uma API para o tutor ler e atualizar o progresso.

A stack, o banco e o desenho da aplicação são definidos com o aluno quando o projeto começar.
