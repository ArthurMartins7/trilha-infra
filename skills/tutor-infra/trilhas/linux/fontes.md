# Fontes — Linux

Regras de citação em `references/fontes.md`.

## Camada 1: documentação oficial e padrões

- **man pages** (projeto Linux man-pages, man7.org): a referência para comandos, chamadas de
  sistema e arquivos de configuração. Sempre cite a seção (ex.: `ls(1)`, `fork(2)`,
  `signal(7)`, `fstab(5)`).
- **GNU Coreutils Manual** e **GNU Bash Reference Manual**.
- **POSIX / IEEE Std 1003.1** (The Open Group Base Specifications): o que é portátil entre
  sistemas Unix.
- **Filesystem Hierarchy Standard (FHS) 3.0** (Linux Foundation).
- **Documentação do systemd** (man pages `systemd(1)`, `systemd.unit(5)`, `systemd.service(5)`,
  `journalctl(1)`).
- **Documentação do kernel Linux** (docs.kernel.org).
- **Documentação oficial das distribuições:** Debian Administrator's Handbook, Ubuntu Server
  documentation, Red Hat Enterprise Linux documentation.
- **nftables wiki** (netfilter.org) e man pages do OpenSSH (`ssh(1)`, `sshd_config(5)`).

## Camada 2: livros-texto e cursos de referência

- **William Shotts**, *The Linux Command Line* (disponível gratuitamente online). Principal livro
  das disciplinas 01 a 04 e 13.
- **Brian Ward**, *How Linux Works* (3ª ed.). Boot, processos, discos, rede, systemd.
- **Nemeth, Snyder, Hein, Whaley e Mackin**, *UNIX and Linux System Administration Handbook*
  (5ª ed.). Referência de administração.
- **Michael Kerrisk**, *The Linux Programming Interface*. Processos, sinais, fork, limites (modo
  profundo).
- **MIT, *The Missing Semester of Your CS Education***: shell, editores, scripts, linha de comando.
- **Linux Foundation, *Introduction to Linux* (LFS101)**: curso introdutório gratuito.

## Camada 3: documentação de comunidade e indústria

- **Arch Wiki**: muito completa e precisa. Avise quando a distribuição do aluno fizer diferente.
- Documentação e tutoriais da Red Hat e da Canonical.
- **ShellCheck** (análise de scripts) e sua wiki de erros comuns.

## Mapa: disciplina → fontes principais

| Disciplina | Documentação | Livro |
|---|---|---|
| 01 Fundamentos e navegação | `man(1)`, FHS 3.0, `hier(7)` | Shotts, parte 1 |
| 02 Shell | Bash Reference Manual, `bash(1)` | Shotts, partes 1 e 2 |
| 03 Arquivos | `chmod(1)`, `ln(1)`, `tar(1)`, Coreutils | Shotts; Ward |
| 04 Processamento de texto | Coreutils, `grep(1)`, `gawk(1)` (GNU Awk User's Guide) | Shotts, parte 3 |
| 05 Revisão do servidor e troubleshooting | `uptime(1)`, `free(1)`, `df(1)`, `journalctl(1)` | Nemeth et al. |
| 06 Processos | `ps(1)`, `signal(7)`, `kill(1)`, `nice(1)`, `fork(2)` | Ward; Kerrisk |
| 07 Usuários e permissões | `useradd(8)`, `passwd(5)`, `group(5)`, `sudoers(5)` | Nemeth et al. |
| 08 Serviços (systemd) | documentação do systemd | Ward |
| 09 Pacotes | `apt(8)`, `dpkg(1)`, `dnf(8)`, `snap` | documentação da distribuição |
| 10 Discos e sistemas de arquivos | `mount(8)`, `fstab(5)`, `lvm(8)`, `mkswap(8)`, `inode(7)` | Ward; Nemeth et al. |
| 11 Boot e logs | documentação do GRUB, `bootup(7)`, `journald.conf(5)` | Ward |
| 12 Rede no Linux | `ip(8)`, `ss(8)`, `resolv.conf(5)`, `tcpdump(1)`, `ssh(1)`, `rsync(1)`, nftables wiki | Ward; trilha Redes |
| 13 Shell script | Bash Reference Manual, ShellCheck | Shotts, parte 4 |
| 14 Containers | `cgroups(7)`, `namespaces(7)`, `ulimit` (bash), especificação OCI | Ward; trilha Docker |
