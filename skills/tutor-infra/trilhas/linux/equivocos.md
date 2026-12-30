# Equívocos comuns — Linux

Use para o diagnóstico, para corrigir de frente durante a teoria, para distratores do avaliador e
para cenários de troubleshooting. Formato: **equívoco** → o que é verdade.

## 01–02 Fundamentos e shell

- **"Linux é o sistema operacional inteiro."** → Linux é o kernel. Uma distribuição (Ubuntu,
  Debian, Fedora) junta o kernel com ferramentas GNU, gerenciador de pacotes, systemd e outros
  programas.
- **"O terminal é o shell."** → O terminal (ou emulador de terminal) é a janela. O shell (bash,
  zsh) é o programa que interpreta os comandos dentro dela.
- **"Diretório e pasta do Windows funcionam igual."** → No Linux existe uma árvore única a partir
  de `/`, sem letras de unidade. Discos aparecem montados em diretórios.
- **"Variável criada no shell vale para os programas que eu rodo."** → Só depois de `export`.
  Sem isso, ela existe apenas no shell atual.
- **"Editei o `.bashrc`, então já vale."** → Vale para novos shells. No shell atual, é preciso
  `source ~/.bashrc`.
- **"Aspas simples e duplas são iguais."** → Aspas duplas expandem variáveis e substituição de
  comando; aspas simples não expandem nada.
- **"`sudo echo texto > /etc/arquivo` funciona."** → O redirecionamento é feito pelo seu shell,
  sem privilégio. Use `echo texto | sudo tee /etc/arquivo`.
- **"Pipe manda tudo para o próximo comando."** → Só a saída padrão (stdout). Os erros (stderr)
  continuam indo para a tela, a menos que sejam redirecionados (`2>&1`).
- **"Usar root o tempo todo evita dor de cabeça."** → Um erro como root pode destruir o sistema.
  Use um usuário comum e `sudo` só quando precisar.

## 03 Arquivos e permissões

- **"`rm` manda para a lixeira."** → No terminal não há lixeira. O que `rm` apaga, foi.
- **"`chmod 777` resolve problema de permissão."** → Dá acesso total a qualquer usuário. Em
  servidor, é falha de segurança. Descubra quem precisa de qual acesso.
- **"Permissão `x` em diretório é executar o diretório."** → Em diretório, `x` permite entrar e
  atravessar; `r` permite listar o conteúdo; `w` permite criar e apagar arquivos dentro.
- **"Link simbólico e hard link são a mesma coisa."** → O hard link é outro nome para o mesmo
  inode. O simbólico é um arquivo que aponta para um caminho e quebra se o alvo sumir.
- **"Para apagar um arquivo preciso de permissão no arquivo."** → Apagar depende da permissão de
  escrita no **diretório** (e do sticky bit, como em `/tmp`).

## 05 Revisão do servidor

- **"Load average 2 é alto."** → Depende do número de núcleos. Em 4 núcleos, carga 2 é metade da
  capacidade.
- **"Memória livre baixa é problema."** → O Linux usa memória livre como cache de disco. O número
  que importa é **available** no `free -h`.
- **"Apaguei o arquivo grande e o disco continua cheio: é bug."** → Se um processo mantém o
  arquivo aberto, o espaço só volta quando ele fechar (veja com `lsof +L1`). Isso também explica
  `df` e `du` mostrarem valores diferentes.

## 06 Processos

- **"`kill -9` é o jeito certo de parar um processo."** → Primeiro `SIGTERM` (padrão do `kill`),
  que deixa o processo encerrar limpo. `SIGKILL` (-9) é o último recurso: sem limpeza, arquivos
  temporários e locks podem ficar para trás.
- **"Fechar o terminal não afeta o que está rodando."** → Os processos ligados ao terminal
  recebem `SIGHUP`. Use `nohup`, `tmux`/`screen` ou um serviço systemd.
- **"Processo zumbi está consumindo CPU."** → Zumbi já terminou; é só uma entrada na tabela
  esperando o pai ler o status de saída.

## 07–09 Usuários, serviços e pacotes

- **"Dar `sudo` para todo mundo facilita."** → Cada pessoa deve ter o mínimo de privilégio. Use
  grupos e regras específicas no `sudoers` (editado com `visudo`).
- **"`systemctl start` faz o serviço subir no boot."** → `start` inicia agora. `enable` faz subir
  no boot. Para os dois: `systemctl enable --now`.
- **"`apt update` atualiza os programas."** → `update` só atualiza a lista de pacotes. Quem
  atualiza é `apt upgrade` (ou `full-upgrade`).
- **"Baixar um .deb ou script da internet e instalar é igual a usar o repositório."** → Fora do
  repositório não há verificação de assinatura nem atualização automática. Prefira os
  repositórios oficiais.

## 10–11 Discos e boot

- **"Swap é memória a mais."** → Swap fica no disco e é muito mais lento. Serve para aliviar
  picos e evitar que o sistema mate processos por falta de memória, não para substituir RAM.
- **"Montei o disco, então ele monta sozinho no próximo boot."** → Só com entrada no
  `/etc/fstab` (de preferência pelo UUID). E um erro no `fstab` pode impedir o boot: teste com
  `mount -a` antes de reiniciar.
- **"Acabou o espaço só quando o disco está cheio."** → Também acaba quando os **inodes**
  acabam (muitos arquivos pequenos). Veja com `df -i`.

## 12 Rede no Linux

- **"`ifconfig` é o comando padrão."** → Hoje o padrão é o `ip` (iproute2). `ifconfig` e
  `netstat` são legados (substitutos: `ip` e `ss`).
- **"Para mudar o DNS é só editar o `/etc/resolv.conf`."** → Em muitas distribuições ele é
  gerado pelo systemd-resolved ou pelo NetworkManager e a edição some. Configure pela ferramenta
  que gerencia a rede.
- **"Configurei o IP com `ip addr add`, está resolvido."** → Comandos `ip` não sobrevivem a um
  reboot. A configuração permanente fica no netplan, NetworkManager ou equivalente.
- **"Bloqueei no firewall, mas mexi pelo SSH e perdi o acesso."** → Antes de aplicar regras
  remotas, libere a porta do SSH e tenha um jeito de desfazer (console, tempo de expiração).

## 13 Shell script

- **"O script para no primeiro erro."** → Por padrão, continua. Use `set -euo pipefail` com
  consciência do que cada opção faz.
- **"`[ $var = x ]` sempre funciona."** → Com a variável vazia ou com espaços, quebra. Use aspas
  (`"$var"`) ou `[[ ]]` no bash.

## 14 Containers

- **"Container é uma VM leve."** → Container é um processo isolado com namespaces e limitado por
  cgroups, usando o **mesmo kernel** do host. VM tem kernel próprio.
