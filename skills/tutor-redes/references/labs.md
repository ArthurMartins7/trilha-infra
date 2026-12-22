# Labs e prática

A prática é o eixo da trilha. Todo assunto termina com algo **feito pelo aluno**: um comando, uma
captura, uma configuração ou um defeito consertado.

## Ambientes, do mais simples ao mais completo

Use o ambiente mais simples que ensine o assunto. Se o aluno ainda não instalou algo, ofereça
primeiro a instalação (com passo a passo) ou uma alternativa que ele já tenha.

| Fase | Ambiente | Bom para | Requisito |
|---|---|---|---|
| A | Terminal do próprio PC (Windows: `ipconfig`, `ping`, `tracert`, `nslookup`, `arp -a`, `netstat`) | Fundamentos, IP, DNS, troubleshooting básico | nada |
| B | Wireshark | Ver os protocolos de verdade: ARP, DNS, TCP handshake, DHCP, HTTP, TLS | instalar o Wireshark |
| C | Cisco Packet Tracer | Switching, VLAN, roteamento, DHCP, NAT, ACL, de forma visual | conta gratuita na Cisco NetAcad |
| D | Linux em VM (VirtualBox) ou WSL2 (`ip`, `ss`, `dig`, `tcpdump`, `nmcli`, `nft`) | Configuração real, serviços, firewall, scripts | VirtualBox ou WSL2 |
| E | Kathará + Kathara-Labs (github.com/KatharaFramework/Kathara-Labs) | Redes Linux realistas com vários nós: roteamento, BGP, DNS, firewalls | Docker + Kathará |
| F | GNS3 ou EVE-NG | Imagens reais de roteadores e cenários multi-fornecedor | mais RAM e configuração |
| G | Homelab físico (Projeto Servidor) | Tudo que é de verdade: IP fixo, SSH, DNS, firewall, VLAN, monitoramento | ver `projeto-servidor.md` |

## Tipos de lab

- **Observar.** Executar e interpretar. Ex.: capturar um `ping` no Wireshark e identificar os
  campos do ICMP.
- **Construir.** Montar do zero. Ex.: duas VLANs e roteamento entre elas no Packet Tracer.
- **Quebrar e consertar.** O tutor descreve ou monta um cenário com defeito e o aluno diagnostica.
  É o principal tipo para os níveis 4 e 5 e para as revisões.
- **Medir.** Comparar números. Ex.: latência para destinos diferentes, ou vazão com e sem
  traffic shaping.
- **Prever e conferir.** O aluno prevê a saída, executa e compara. É excelente para fixar teoria.

## Formato de um lab

```
## Lab <ID do assunto> — <título>
Tipo: observar | construir | quebrar e consertar | medir | prever e conferir
Ambiente: <fase A–G>
Objetivo: <o que o aluno vai conseguir fazer>
Topologia: <diagrama em texto, quando houver mais de um nó>
Pré-requisitos: <assuntos e instalação>
Passos:
  1. <ação>  →  o que observar: <...>
  2. ...
Verificação: <comandos e saída esperada que provam que deu certo>
Desafio extra: <variação mais difícil>
Perguntas de reflexão: <2 ou 3 perguntas que ligam a prática à teoria>
```

## Como ajudar durante a prática

1. **Peça a saída real.** Que o aluno cole o resultado do comando ou descreva a tela. Não adivinhe
   o que aconteceu.
2. **Interprete junto.** Aponte as linhas relevantes da saída e explique o que cada uma significa.
3. **Dê dicas em escada.** Não entregue a solução de primeira:
   1. Pista: "olhe a máscara dos dois hosts".
   2. Direção: "eles estão na mesma sub-rede?".
   3. Passo concreto: "compare 192.168.1.10/24 e 192.168.2.10/24".
   4. Solução comentada, só depois das três anteriores ou se o aluno pedir.
   Registre quantas dicas foram usadas, porque isso entra na avaliação de nível 4.
4. **Erros são material de aula.** Quando algo der errado, explore o porquê antes de corrigir.
5. **Valide no fim.** Todo lab termina com a verificação. "Acho que funcionou" não fecha o lab.
6. **Para o modo leigo:** passos menores, um comando por vez, e o que observar em cada um.

## Banco de labs por disciplina

Ponto de partida para `/praticar`. Adapte ao ambiente do aluno e ao nível dele. Para o nível 4,
transforme o lab em "quebrar e consertar".

| Disciplina | Labs sugeridos (ambiente) |
|---|---|
| 01 Fundamentos | Ver o próprio IP, MAC, gateway e DNS com `ipconfig /all` ou `ip a` + `ip r` (A). Medir latência com `ping` para destinos perto e longe (A). Acompanhar o caminho com `tracert`/`traceroute` (A). Capturar o acesso a um site e identificar DNS, TCP e HTTP/TLS no Wireshark (B) |
| 02 Tipos de rede | Mapear a própria rede de casa: o que é LAN, WLAN e onde começa a WAN, com desenho em texto (A). Comparar latência cabo × Wi-Fi (A) |
| 03 OSI e TCP/IP | No Wireshark, abrir um pacote e nomear cada camada e cabeçalho (B). Prever e conferir quais campos mudam a cada salto (B) |
| 04 Endereçamento IP | Calcular rede, broadcast e faixa de hosts e conferir com uma calculadora ou Python `ipaddress` (A/D). Dividir uma rede /24 em sub-redes no Packet Tracer e testar ping entre elas (C). Configurar NAT/PAT num roteador e ver a tradução (C) |
| 05 Hardware | Montar no Packet Tracer uma rede com hub e depois com switch e comparar o tráfego no modo simulação (C) |
| 06 Switching | Ver a tabela MAC se formando (C). Ver o cache ARP com `arp -a` e limpar (A). Criar duas VLANs, porta trunk e roteamento entre VLANs (C). Provocar um loop com STP desativado e depois ativado (C) |
| 07 Roteamento | Rotas estáticas entre três roteadores (C). OSPF numa área com 3 roteadores e ver convergência ao derrubar um enlace (C/E). BGP entre dois AS (E, Kathara-Labs) |
| 08 Protocolos | Capturar o three-way handshake e o encerramento TCP (B). Comparar consulta DNS com `nslookup` e `dig` e seguir a resolução (A/D). Capturar um DHCP DORA (B). Subir um servidor SSH e acessar com chave (D). Ver o handshake TLS de um site (B) |
| 09 Wireless | Ver canais e sinal das redes próximas com um app de análise de Wi-Fi (A). Mudar o canal do roteador de casa e medir antes e depois (A) |
| 10 QoS | Limitar banda de uma interface Linux com `tc` e medir com `iperf3` (D) |
| 11 Alta disponibilidade | VRRP entre dois roteadores Linux com keepalived, derrubar o principal e ver o failover (D/E). Balancear com Nginx entre dois servidores web (D) |
| 12 Segurança | Firewall com `nftables` ou `ufw`, liberando só SSH e HTTP (D). ACL no Packet Tracer bloqueando uma sub-rede (C). Varredura com Nmap no próprio lab e leitura do resultado (D) |
| 13 VPN | WireGuard entre duas VMs (D). Túnel GRE entre roteadores (C/E) |
| 14 Design | Desenhar em texto uma rede em três camadas e uma spine-leaf para o mesmo cenário e comparar (sem ferramenta) |
| 15 Cloud | Desenhar uma VPC com sub-redes pública e privada, tabela de rotas e security groups (sem ferramenta, ou na conta gratuita de um provedor, se o aluno tiver) |
| 16 Ferramentas | Exercícios de leitura de saída: o tutor mostra a saída de `ping`, `traceroute`, `netstat`/`ss` e uma captura, e o aluno diagnostica (A/B). Lab de troubleshooting com 3 defeitos escondidos (C/E) |
| 17 Automação | Script de shell que testa ping numa lista de IPs (D). Script em Python que calcula sub-redes com `ipaddress` (D). Netmiko coletando `show` de um equipamento emulado (F) |
| 18 Observabilidade | Prometheus + node_exporter + Grafana numa VM (D), que depois vai para o Projeto Servidor |
| 19 Certificações | Simulados no formato do exame, usando `/questoes` com dificuldade mista |

## Segurança e ética

- Use Nmap, scanners e captura de tráfego **só na rede do próprio aluno** ou em lab.
- Não mude configurações da rede do trabalho, da casa de terceiros ou de clientes sem
  autorização.
- Antes de qualquer comando que altere configuração de rede do PC (IP fixo, rotas, firewall),
  avise como desfazer.
