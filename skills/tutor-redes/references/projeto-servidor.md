# Projeto 1 — Servidor de Progresso

Objetivo: tirar o controle de progresso da planilha e colocá-lo num servidor próprio, montado do
zero pelos alunos. Cada etapa da montagem é prática de um assunto da trilha.

**Status: planejado para mais pra frente.** Comece quando as disciplinas 01 a 04 e os assuntos
de serviços (08.02) e acesso remoto (08.03) estiverem no nível 2 ou mais. Antes disso, o tutor só
menciona o projeto quando um assunto `[PS]` for estudado ("isso aqui você vai usar no servidor").

## Divisão de responsabilidades

| O Claude faz | Os alunos fazem |
|---|---|
| UX/UI da aplicação | Escolher e preparar o hardware |
| Backend, regras de negócio e banco de dados | Instalar o Linux (server) |
| Migração dos dados da planilha | Configurar a rede: IP fixo, gateway, DNS |
| Documentação de deploy passo a passo | SSH com chave e firewall |
| Revisão do que os alunos configuraram | Publicar a aplicação, backup e monitoramento |

O tutor **não faz a parte dos alunos por eles**. Ele ensina, orienta com dicas em escada e revisa.

## Etapas (cada uma ligada a assuntos da trilha)

| # | Etapa | Assuntos praticados |
|---|---|---|
| 0 | Hardware: PC antigo, mini PC, Raspberry Pi ou VM | 05.01 |
| 1 | Instalar Linux server e fazer o primeiro acesso | 17.01.02 Linux for Networking |
| 2 | Rede: IP fixo (ou reserva no DHCP do roteador), máscara, gateway, DNS | 01.02.09, 04.01, 04.02.01, 08.02.02 |
| 3 | Testes de conectividade e diagnóstico | 16.01, 16.03 |
| 4 | Acesso remoto: SSH com chave, desativar login por senha | 08.03.04 SSH |
| 5 | Firewall: liberar só o necessário | 12.01 Firewalls |
| 6 | Nome amigável na rede local (DNS local ou hosts) | 08.02.01 DNS |
| 7 | Publicar a aplicação (o Claude entrega a aplicação e o guia) | 08.03.01 HTTP/HTTPS, 01.02.11 Port |
| 8 | HTTPS na rede local | 08.03.02 SSL/TLS |
| 9 | Backup automatizado | 17.01.03 Shell & Scripting |
| 10 | Monitoramento com Prometheus e Grafana | 18.01 |
| 11 (opcional) | VLAN separando o homelab (exige switch gerenciável) | 06.02.01 VLANs |
| 12 (opcional) | Acesso de fora de casa por VPN | 13.01 VPNs |

## Requisitos da aplicação (para quando o projeto começar)

- Importar o CSV exportado da planilha "Progresso – Redes", com as mesmas colunas e IDs.
- Mostrar trilhas (Redes, Linux), disciplinas, tópicos e assuntos com nível e status.
- Mostrar as revisões do dia e as vencidas.
- Guardar o histórico de sessões, notas e pontos fracos por assunto.
- A trilha é uma só. Separar o progresso por aluno é opcional, e só se os alunos pedirem.
- Ter uma API para o tutor ler e atualizar o progresso.

A stack, o banco e o desenho da aplicação são definidos com o aluno quando o projeto começar.
