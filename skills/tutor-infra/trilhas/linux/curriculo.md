# Currículo — Linux

Base: todos os assuntos do roadmap oficial **roadmap.sh/linux** (lista extraída do repositório do
roadmap.sh no GitHub). Os nomes dos assuntos ficam em inglês, como no roadmap, para facilitar
buscas. O agrupamento em disciplinas e tópicos foi feito para esta trilha, seguindo as seções
do roadmap.

Total: 14 disciplinas, 102 assuntos.

## Como ler

- Hierarquia: **Disciplina → Tópico → Assunto**.
- ID: `DD.TT.AA`, único dentro da trilha. Fora dela, cite com a trilha antes
  (ex.: `Linux 01.01.02`). O mesmo ID é usado na planilha de progresso da trilha.
- Tamanho, para o plano de estudos (`plano.md`): **P** pequeno, **M** médio, **G** grande.
- `[PS]` = assunto usado no Projeto Servidor (`projeto-servidor.md`).

## Ordem de estudo

- A ordem das disciplinas é a ordem sugerida. O aluno pode pular para o que precisa; antes,
  confira os pré-requisitos naturais e ofereça uma revisão rápida dos que estiverem abaixo do
  nível 2.
- A disciplina 12 (Rede no Linux) cobre na prática assuntos da trilha Redes (DHCP, DNS,
  roteamento, sub-redes). Se o aluno já tiver nível ≥ 2 no assunto equivalente da trilha
  Redes, encurte a teoria e vá direto para a configuração no Linux.
- Help (`man`, `--help`) e a navegação entram desde o primeiro dia e são usados em todas as
  disciplinas.
- A disciplina 14 (Containers) é a ponte para a trilha Docker.

## 01 Fundamentos e navegação

### 01.01 Primeiros passos

- `01.01.01` **Navigation Basics** — visão geral: terminal, prompt, onde você está · M
- `01.01.02` **Basic Commands** — pwd, ls, cd, e os primeiros comandos do dia a dia · M · [PS]
- `01.01.03` **Command Help** — man, --help, info, tldr: achar a resposta sozinho · P
- `01.01.04` **Understanding Directory Hierarchy** — a árvore de diretórios (FHS): /etc, /var, /home, /usr · M · [PS]

### 01.02 Edição de arquivos

- `01.02.01` **Editing Files** — por que editar no terminal e quais editores existem · P
- `01.02.02` **Nano** — editor simples para começar · P · [PS]
- `01.02.03` **Vim** — modos, navegação e edição eficiente · G

## 02 Shell

### 02.01 Básico do shell

- `02.01.01` **Shell Basics** — o que é o shell (bash), comandos, argumentos e opções · M
- `02.01.02` **Command Path in Shell** — PATH e como o shell encontra um comando · P
- `02.01.03` **Environment Variables** — variáveis de ambiente, export, .bashrc · M · [PS]
- `02.01.04` **Super User** — root, sudo e o princípio do menor privilégio · M · [PS]

### 02.02 Entrada, saída e redirecionamento

- `02.02.01` **Stdout, Stdin, and Stderr** — os três fluxos padrão · M
- `02.02.02` **Redirects** — >, >>, <, 2>, &> e /dev/null · M
- `02.02.03` **Pipe Commands** — ligar comandos com | · M
- `02.02.04` **Tee** — gravar e mostrar ao mesmo tempo · P

## 03 Arquivos

### 03.01 Manipulação de arquivos

- `03.01.01` **Working with Files** — visão geral de arquivos e diretórios · P
- `03.01.02` **Creating Files** — touch, mkdir, rm, rmdir · P
- `03.01.03` **Moving Files** — mv entre diretórios · P
- `03.01.04` **Copying and Renaming Files** — cp, mv para renomear, cópia recursiva · P
- `03.01.05` **Soft and Hard Links** — ln, ln -s, inode e quando usar cada um · M

### 03.02 Permissões e compactação

- `03.02.01` **File Permissions** — rwx, chmod, chown, umask, notação octal · G · [PS]
- `03.02.02` **Archiving and Compressing** — tar, gzip, zip, xz · M · [PS]

## 04 Processamento de texto

### 04.01 Leitura e contagem

- `04.01.01` **Text Processing** — visão geral: por que o Linux é ótimo com texto · P
- `04.01.02` **Head Command** — início de um arquivo · P
- `04.01.03` **Tail Command** — fim de um arquivo e tail -f para logs · P · [PS]
- `04.01.04` **NL (Number Lines)** — numerar linhas · P
- `04.01.05` **WC** — contar linhas, palavras e bytes · P

### 04.02 Filtros

- `04.02.01` **GREP** — buscar padrões, expressões regulares · G · [PS]
- `04.02.02` **AWK** — processar colunas e relatórios · G
- `04.02.03` **Cut Command** — extrair campos · P
- `04.02.04` **Sort** — ordenar · P
- `04.02.05` **Uniq** — remover e contar repetidos · P
- `04.02.06` **Tr-Command** — trocar e apagar caracteres · P

### 04.03 Transformação

- `04.03.01` **Paste** — juntar arquivos lado a lado · P
- `04.03.02` **join Command** — juntar arquivos por uma chave · P
- `04.03.03` **Split Command** — dividir arquivos · P
- `04.03.04` **Expand** — tabulação para espaços · P
- `04.03.05` **Unexpand** — espaços para tabulação · P

## 05 Revisão do servidor e troubleshooting

### 05.01 Revisão do servidor

- `05.01.01` **Server Review** — checklist de saúde de um servidor · M · [PS]
- `05.01.02` **Uptime and Load** — uptime e o que significa a carga média · M
- `05.01.03` **Authentication Logs** — quem entrou, quem tentou entrar · M · [PS]
- `05.01.04` **Running Services** — o que está rodando e escutando · M
- `05.01.05` **Available Memory and Disk** — free, df, du · M · [PS]

### 05.02 Troubleshooting

- `05.02.01` **Troubleshooting** — método para achar e resolver problemas no Linux · G · [PS]

## 06 Processos

### 06.01 Gestão de processos

- `06.01.01` **Process Management** — o que é um processo, PID, estados · M
- `06.01.02` **Listing and Finding Processes** — ps, top, htop, pgrep · M
- `06.01.03` **Background and Foreground Processes** — &, jobs, fg, bg, nohup · M
- `06.01.04` **Process Signals** — SIGTERM, SIGKILL, SIGHUP e outros · M
- `06.01.05` **Kill Processes** — kill, pkill, killall · P
- `06.01.06` **Process Priorities** — nice e renice · P
- `06.01.07` **Process Forking** — fork, exec e a árvore de processos · M

## 07 Usuários e permissões

### 07.01 Gestão de usuários

- `07.01.01` **User Management** — visão geral de contas no Linux · M
- `07.01.02` **Create, Update, and Delete Users** — useradd, usermod, userdel, passwd · M · [PS]
- `07.01.03` **Users and Groups** — grupos, /etc/passwd, /etc/group · M · [PS]
- `07.01.04` **Permissions** — permissões na prática, sudoers, ACL básica · M · [PS]

## 08 Serviços (systemd)

### 08.01 Gestão de serviços

- `08.01.01` **Service Management** — systemd, units e o ciclo de vida de um serviço · G · [PS]
- `08.01.02` **Checking Service Status** — systemctl status · P · [PS]
- `08.01.03` **Starting / Stopping Services** — start, stop, restart, enable, disable · P · [PS]
- `08.01.04` **Checking Service Logs** — journalctl · M · [PS]
- `08.01.05` **Creating Services** — escrever um unit file próprio · M · [PS]

## 09 Pacotes

### 09.01 Gestão de pacotes

- `09.01.01` **Package Management** — apt/dnf, pacotes e dependências · M · [PS]
- `09.01.02` **Repositories** — repositórios, chaves e fontes · M
- `09.01.03` **Finding and Installing Packages** — buscar e instalar · P · [PS]
- `09.01.04` **Listing Installed Packages** — o que está instalado · P
- `09.01.05` **Install, Remove, and Upgrade Packages** — manter o sistema atualizado · M · [PS]
- `09.01.06` **Snap** — pacotes snap · P

## 10 Discos e sistemas de arquivos

### 10.01 Discos e filesystems

- `10.01.01` **Disks and Filesystems** — visão geral: discos, partições, filesystems · M
- `10.01.02` **Filesystems** — ext4, xfs, btrfs e quando usar · M
- `10.01.03` **Inodes** — o que é um inode e quando ele acaba · M
- `10.01.04` **Mounts** — mount, umount, /etc/fstab · M · [PS]
- `10.01.05` **Adding Disks** — particionar, formatar e montar um disco novo · G · [PS]

### 10.02 Volumes e memória

- `10.02.01` **LVM (Logical Volume Manager)** — volumes lógicos e redimensionamento · G
- `10.02.02` **Swap Space** — swap, quando ajuda e quando atrapalha · M

## 11 Boot e logs

### 11.01 Inicialização

- `11.01.01` **Booting Linux** — do firmware ao systemd · G
- `11.01.02` **Boot Loaders** — GRUB e o que ele faz · M
- `11.01.03` **System Logs** — /var/log, journald, rsyslog · M · [PS]

## 12 Rede no Linux

### 12.01 Fundamentos de rede no Linux

- `12.01.01` **Networking** — configuração de rede no Linux: ip, nmcli, netplan · G · [PS]
- `12.01.02` **TCP/IP** — a pilha TCP/IP vista do Linux · M
- `12.01.03` **Subnetting** — sub-redes aplicadas à configuração do host · M
- `12.01.04` **Ethernet, ARP and RARP** — ip neigh e a tabela ARP · M
- `12.01.05` **DHCP** — cliente DHCP no Linux · M · [PS]
- `12.01.06` **IP Routing** — ip route e a tabela de rotas · M · [PS]
- `12.01.07` **DNS Resolution** — resolv.conf, systemd-resolved, dig · M · [PS]
- `12.01.08` **ICMP** — ICMP e o que ele diagnostica · P

### 12.02 Ferramentas de rede

- `12.02.01` **Ping** — testar alcance · P · [PS]
- `12.02.02` **Traceroute** — ver o caminho · P
- `12.02.03` **Netstat** — conexões e portas (hoje: ss) · M · [PS]
- `12.02.04` **Packet Analysis** — tcpdump e leitura de pacotes · G
- `12.02.05` **SSH** — acesso remoto, chaves, config, túneis · G · [PS]
- `12.02.06` **File Transfer** — scp, rsync, sftp · M · [PS]

### 12.03 Firewall

- `12.03.01` **Netfilter** — iptables/nftables e ufw · G · [PS]

## 13 Shell script

### 13.01 Programação em shell

- `13.01.01` **Shell Programming** — scripts: estrutura, shebang, execução · M · [PS]
- `13.01.02` **Literals** — strings, aspas e escapes · P
- `13.01.03` **Variables** — variáveis, expansão e substituição de comando · M
- `13.01.04` **Conditionals** — if, test, [[ ]], case · M
- `13.01.05` **Loops** — for, while, until · M
- `13.01.06` **Debugging** — set -x, set -euo pipefail, shellcheck · M

## 14 Containers

### 14.01 Containerização no Linux

- `14.01.01` **Containerization** — o que o Linux oferece para isolar processos · M
- `14.01.02` **Container Runtime** — runc, containerd e o que eles fazem · M
- `14.01.03` **Cgroups** — limitar CPU, memória e I/O · M
- `14.01.04` **Ulimits** — limites por processo e usuário · P
- `14.01.05` **Docker** — ponte para a trilha Docker · M
