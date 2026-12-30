# Construções — Linux

Regras gerais (três construções, contexto, formato, acompanhamento, segurança) em
`references/construcoes.md`.

## 1. Ambientes

| Ambiente | Bom para |
|---|---|
| Máquina virtual (VirtualBox, Hyper-V) com Ubuntu Server ou Debian | **O padrão da trilha.** Tudo, inclusive discos, LVM, boot, systemd e firewall. Tire um *snapshot* antes de construções arriscadas |
| WSL2 (Windows) | Shell, arquivos, texto, processos, pacotes, scripts. Limitado para discos, boot e algumas partes de rede |
| Container (`docker run -it ubuntu`) | Treino rápido de comandos e texto. Não serve para systemd, boot nem discos |
| Notebook ou PC antigo com Linux instalado | Experiência real completa, incluindo hardware |
| Raspberry Pi | Servidor pequeno de verdade: serviços, rede, SSH, monitoramento |
| VM na cloud (plano gratuito) | Servidor exposto à internet: SSH, firewall, logs de autenticação reais |
| Homelab (Projeto Servidor) | Tudo junto |

Regras específicas:

- Construções com discos, partições, LVM, `fstab`, boot e firewall remoto: **só em VM com
  snapshot** ou em máquina dedicada. Nunca no computador de uso diário sem backup.
- Ensine a desfazer antes de cada passo arriscado (ex.: manter uma segunda sessão SSH aberta ao
  mexer no `sshd_config` ou no firewall).

## 2. Exemplos de contexto

Só para ilustrar: vale para qualquer assunto e qualquer contexto que o aluno trouxer.

| Assunto | Contexto | Ideia de construção |
|---|---|---|
| Creating Services | Automação predial | Um serviço systemd que coleta leituras de um controlador simulado e reinicia sozinho se cair |
| GREP / AWK | Automação predial | Relatório de alarmes a partir de um log de controladores |
| Shell Programming | Desenvolvimento de software | Script de deploy de uma aplicação com backup antes e rollback se falhar |
| Authentication Logs | Servidor caseiro | Descobrir quem tentou entrar por SSH e bloquear com firewall |

## 3. Banco de construções por disciplina

| Disciplina | Fácil | Média | Difícil |
|---|---|---|---|
| 01 Fundamentos e navegação | Explorar a árvore de diretórios e montar um mapa de onde ficam configurações, logs e programas | Achar sozinho, só com `man` e `--help`, como fazer três tarefas novas | Organizar um diretório bagunçado de projeto (renomear, mover, criar estrutura) usando só o terminal e o Vim |
| 02 Shell | Criar variáveis, exportar e personalizar o prompt no `.bashrc` | Montar comandos com redirecionamento e pipes que geram relatórios em arquivo, separando erros | Montar um ambiente de shell próprio (aliases, funções, PATH) e consertar um `.bashrc` quebrado que o tutor descreve |
| 03 Arquivos | Criar arquivos e diretórios, copiar, mover e criar links | Montar um diretório compartilhado entre dois usuários com as permissões certas e um backup compactado | Desenhar e aplicar permissões para um projeto com três perfis de acesso e consertar um caso de "permissão negada" |
| 04 Processamento de texto | Extrair informações de um log com `head`, `tail`, `grep` e `wc` | Relatório de acessos de um log de servidor web com `awk`, `sort` e `uniq` | Pipeline que gera um relatório diário (CSV) a partir de vários logs, com tratamento de linhas malformadas |
| 05 Revisão do servidor | Levantar carga, memória, disco e serviços de uma VM | Checklist de saúde automatizado com alerta quando algo passar do limite | Diagnosticar um servidor lento com três problemas plantados (disco cheio, processo descontrolado, serviço falhando) |
| 06 Processos | Listar, achar e encerrar processos | Rodar tarefas em segundo plano que sobrevivem ao fechar o terminal e ajustar prioridades | Investigar e resolver um processo que consome tudo e reaparece, entendendo quem o inicia |
| 07 Usuários e permissões | Criar usuários e grupos | Configurar `sudo` com acesso limitado a comandos específicos para um usuário | Política completa de usuários para um servidor (grupos, sudo, expiração de senha), depois consertar um acesso quebrado |
| 08 Serviços (systemd) | Ver status, iniciar, parar e ativar um serviço | Criar um serviço systemd próprio para um script, com reinício automático e logs no journal | Serviço com dependências, usuário próprio e limites de recursos, e consertar um serviço que não sobe no boot |
| 09 Pacotes | Buscar, instalar e remover pacotes | Adicionar um repositório oficial de terceiros com a chave certa e instalar dele | Manter um servidor atualizado com atualizações automáticas de segurança e resolver um conflito de dependência |
| 10 Discos | Ver discos, partições e uso de espaço | Adicionar um disco novo numa VM, formatar e montar de forma permanente | LVM com dois discos, aumentar um volume sem perder dados e configurar swap; depois recuperar um `fstab` quebrado |
| 11 Boot e logs | Ver as mensagens do último boot e os logs do sistema | Analisar o tempo de boot e achar o serviço mais lento | Recuperar uma VM que não sobe (ex.: senha esquecida ou serviço que trava o boot) |
| 12 Rede no Linux | Ver IP, rotas e DNS com `ip`, `ss` e `dig` | Configurar IP fixo permanente, SSH só com chave e transferência com `rsync` | Servidor com firewall nftables (só o necessário liberado), rota estática e captura com `tcpdump` provando o tráfego; consertar um DNS quebrado |
| 13 Shell script | Script que recebe argumentos e mostra informações do sistema | Script de backup com rotação de arquivos antigos, agendado | Script robusto (validação, `set -euo pipefail`, logs, código de saída), aprovado no ShellCheck, e depurar um script com bug |
| 14 Containers | Ver os cgroups e limites de um processo | Limitar CPU e memória de um processo com systemd ou cgroups e ver o efeito | Montar "um container na mão" com `unshare` e cgroups, comparando com `docker run` |
