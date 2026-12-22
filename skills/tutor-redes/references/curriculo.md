# Currículo — Redes

Base: todos os assuntos do roadmap oficial **roadmap.sh/network-engineer**
(lista extraída do repositório do roadmap.sh no GitHub). Os nomes dos assuntos ficam
em inglês, como no roadmap, para facilitar buscas. O agrupamento em disciplinas e
tópicos foi feito para esta trilha, seguindo as seções do roadmap.

Total: 19 disciplinas, 197 assuntos.

## Como ler

- Hierarquia: **Disciplina → Tópico → Assunto**.
- ID: `DD.TT.AA` (ex.: `01.02.09` = Fundamentos → Terminologia básica → IP Address).
  O mesmo ID é usado na planilha de progresso.
- `[PS]` = assunto usado no Projeto Servidor (ver `projeto-servidor.md`).

## Ordem de estudo

- A ordem das disciplinas é a ordem sugerida, mas o aluno pode pular para o que
  precisa. Antes de começar um assunto, confira os pré-requisitos naturais (ex.:
  Subnetting exige IP Address, Subnet Masks e binário) e ofereça uma revisão rápida
  se estiverem abaixo do nível 2.
- Os comandos da disciplina 16 (ping, ipconfig, traceroute, nslookup, netstat) e o
  Wireshark entram **desde a disciplina 01**: use-os como ferramenta de prática
  sempre que o assunto pedir, mesmo antes de estudá-los formalmente.
- Disciplinas 15 (Cloud), 17 (Automação) e 19 (Certificações) são as menos
  urgentes para quem está começando.

## 01 Fundamentos

### 01.01 Introdução

- `01.01.01` **Introduction** — o que é engenharia de redes e o que um profissional da área faz
- `01.01.02` **What are Networks?** — o que é uma rede e por que ela existe
- `01.01.03` **How does the Internet Work?** — o caminho de uma requisição do seu PC até um site

### 01.02 Terminologia básica

- `01.02.01` **Network** — rede como conjunto de nós e enlaces
- `01.02.02` **Internet** — a rede de redes
- `01.02.03` **Host** — qualquer dispositivo com endereço na rede
- `01.02.04` **Client** — quem pede um serviço
- `01.02.05` **Server** — quem oferece um serviço
- `01.02.06` **Protocol** — conjunto de regras de comunicação
- `01.02.07` **Packet** — unidade de dados da camada 3
- `01.02.08` **Frame** — unidade de dados da camada 2
- `01.02.09` **IP Address** — endereço lógico de um host [PS]
- `01.02.10` **MAC Address** — endereço físico da interface
- `01.02.11` **Port** — identifica o serviço dentro do host
- `01.02.12` **Socket** — IP + porta + protocolo
- `01.02.13` **Bandwidth** — capacidade máxima do enlace
- `01.02.14` **Latency** — atraso de ida (ou ida e volta)
- `01.02.15` **Throughput** — vazão efetivamente obtida
- `01.02.16` **Cloud** — nuvem como conceito: recursos sob demanda pela internet

### 01.03 Modelos de comunicação

- `01.03.01` **Client-Server Network** — arquitetura cliente-servidor
- `01.03.02` **Peer-to-Peer Network** — arquitetura par-a-par

## 02 Tipos de rede e meios físicos

### 02.01 Por abrangência

- `02.01.01` **PAN** — rede pessoal
- `02.01.02` **LAN** — rede local [PS]
- `02.01.03` **WLAN** — rede local sem fio
- `02.01.04` **MAN** — rede metropolitana
- `02.01.05` **WAN** — rede de longa distância
- `02.01.06` **SAN** — rede de armazenamento

### 02.02 Redes virtuais

- `02.02.01` **Virtual Networks** — redes definidas em software sobre a infraestrutura física

### 02.03 Meios de transmissão

- `02.03.01` **Transmission Media Types** — par trançado, fibra óptica, coaxial e sem fio

## 03 Modelos OSI e TCP/IP

### 03.01 Modelo OSI

- `03.01.01` **OSI Model** — visão geral das 7 camadas
- `03.01.02` **Physical** — camada 1: bits no meio físico
- `03.01.03` **Data Link** — camada 2: quadros e endereço MAC
- `03.01.04` **Network** — camada 3: pacotes e roteamento
- `03.01.05` **Transport (OSI)** — camada 4: entrega fim a fim
- `03.01.06` **Session** — camada 5: controle de sessão
- `03.01.07` **Presentation** — camada 6: formato, codificação e criptografia
- `03.01.08` **Application (OSI)** — camada 7: serviços ao usuário

### 03.02 Modelo TCP/IP

- `03.02.01` **TCP/IP Model** — o modelo usado na prática
- `03.02.02` **Network Access** — acesso à rede (enlace + físico)
- `03.02.03` **Internet** — camada de internet (IP)
- `03.02.04` **Transport (TCP/IP)** — camada de transporte (TCP/UDP)
- `03.02.05` **Application (TCP/IP)** — camada de aplicação

### 03.03 Relação entre camadas

- `03.03.01` **IP vs MAC vs ARP** — como endereço lógico e físico se encontram

## 04 Endereçamento IP

### 04.01 Fundamentos de endereçamento

- `04.01.01` **IP Addressing** — estrutura do endereço IPv4 [PS]
- `04.01.02` **IPv4 vs IPv6** — diferenças e coexistência
- `04.01.03` **Public vs Private Addresses** — faixas privadas e endereços roteáveis
- `04.01.04` **Default Gateway** — a saída da sub-rede [PS]

### 04.02 Sub-redes

- `04.02.01` **Subnet Masks** — máscara e prefixo [PS]
- `04.02.02` **Subnetting** — dividir uma rede em sub-redes
- `04.02.03` **CIDR** — notação e roteamento sem classes
- `04.02.04` **VLSM** — máscaras de tamanho variável
- `04.02.05` **Supernetting** — agregação de rotas

### 04.03 NAT

- `04.03.01` **NAT / PAT** — tradução de endereços e portas
- `04.03.02` **Static vs Dynamic NAT** — mapeamento fixo vs pool
- `04.03.03` **PAT / NAT Overload** — muitos hosts atrás de um IP
- `04.03.04` **NAT64** — comunicação entre IPv6 e IPv4

## 05 Hardware de rede

### 05.01 Dispositivos

- `05.01.01` **Network Devices** — visão geral dos equipamentos
- `05.01.02` **Hub** — repetidor multiporta (e por que caiu em desuso)
- `05.01.03` **Switches** — comutação na camada 2
- `05.01.04` **Routers** — encaminhamento na camada 3
- `05.01.05` **Modems** — modulação e acesso ao provedor
- `05.01.06` **Access Points** — ponte entre Wi-Fi e rede cabeada
- `05.01.07` **Controllers** — gerência centralizada de APs

## 06 Switching

### 06.01 Fundamentos de switching

- `06.01.01` **Switching** — como o switch decide para onde mandar o quadro
- `06.01.02` **MAC Address Tables** — aprendizado e encaminhamento
- `06.01.03` **ARP** — resolução de IP para MAC

### 06.02 Segmentação e redundância

- `06.02.01` **VLANs** — segmentação lógica e 802.1Q [PS]
- `06.02.02` **STP** — prevenção de loops na camada 2
- `06.02.03` **Link Aggregation** — agregação de enlaces (LACP)

## 07 Roteamento

### 07.01 Fundamentos de roteamento

- `07.01.01` **Routing** — tabela de rotas e decisão de encaminhamento
- `07.01.02` **Static vs Dynamic Routing** — rotas manuais vs protocolos

### 07.02 Protocolos internos (IGP)

- `07.02.01` **RIP** — vetor de distância
- `07.02.02` **OSPF** — estado de enlace
- `07.02.03` **EIGRP** — vetor de distância avançado

### 07.03 Protocolo externo (EGP)

- `07.03.01` **BGP** — o roteamento da internet

### 07.04 Roteamento avançado

- `07.04.01` **MPLS** — encaminhamento por rótulos
- `07.04.02` **VRFs** — múltiplas tabelas de rotas no mesmo roteador

## 08 Protocolos e serviços

### 08.01 Transporte

- `08.01.01` **TCP** — conexão, confiabilidade e controle de fluxo
- `08.01.02` **UDP** — datagramas sem conexão

### 08.02 Serviços de infraestrutura

- `08.02.01` **DNS** — resolução de nomes [PS]
- `08.02.02` **DHCP** — configuração automática de hosts [PS]
- `08.02.03` **NTP** — sincronização de horário
- `08.02.04` **SNTP** — versão simplificada do NTP
- `08.02.05` **ICMP** — mensagens de controle e erro
- `08.02.06` **SNMP** — gerência de dispositivos

### 08.03 Aplicação e acesso remoto

- `08.03.01` **HTTP / HTTPS** — a web [PS]
- `08.03.02` **SSL / TLS** — criptografia no transporte [PS]
- `08.03.03` **WebSocket** — canal bidirecional sobre HTTP
- `08.03.04` **SSH** — acesso remoto seguro [PS]
- `08.03.05` **FTP / SFTP** — transferência de arquivos
- `08.03.06` **SMTP / IMAP** — envio e leitura de e-mail

### 08.04 Resolvedores DNS públicos

- `08.04.01` **Google Public DNS** — 8.8.8.8
- `08.04.02` **Cloudflare** — 1.1.1.1
- `08.04.03` **OpenDNS** — resolvedor com filtragem
- `08.04.04` **Quad9** — resolvedor com bloqueio de ameaças

## 09 Wireless, IoT e mobile

### 09.01 Wi-Fi

- `09.01.01` **Wireless Networking** — fundamentos de rádio e Wi-Fi
- `09.01.02` **WiFi Standards** — 802.11 a/b/g/n/ac/ax/be
- `09.01.03` **Access Points & Controllers** — arquiteturas autônoma e controlada
- `09.01.04` **AP Placement & Coverage** — posicionamento e cobertura
- `09.01.05` **Channel Planning** — canais e interferência
- `09.01.06` **Roaming & Band Steering** — troca de AP e de banda
- `09.01.07` **Wireless Site Surveys** — medição em campo

### 09.02 Segurança wireless

- `09.02.01` **Wireless Security** — ameaças e defesas no Wi-Fi
- `09.02.02` **WPA vs WPS** — WPA2/WPA3 e o problema do WPS

### 09.03 Curto alcance e IoT

- `09.03.01` **Bluetooth Basics** — rede pessoal por rádio
- `09.03.02` **NFC** — comunicação por proximidade
- `09.03.03` **Zigbee & Z-Wave** — malhas de baixo consumo (automação)
- `09.03.04` **LoRaWAN** — longo alcance e baixo consumo

### 09.04 Mobile e satélite

- `09.04.01` **Mobile Networks** — 4G e 5G
- `09.04.02` **Hotspot and Tethering** — compartilhar a rede móvel
- `09.04.03` **Satellite** — enlaces via satélite

## 10 Desempenho e QoS

### 10.01 Qualidade de serviço

- `10.01.01` **QoS (Quality of Service)** — por que e como priorizar tráfego
- `10.01.02` **Traffic Management** — visão geral de gestão de tráfego
- `10.01.03` **Traffic Shaping** — suavizar e limitar taxa
- `10.01.04` **Packet Prioritization** — marcação e filas (DSCP)

## 11 Alta disponibilidade e balanceamento

### 11.01 Alta disponibilidade

- `11.01.01` **High Availability** — eliminar pontos únicos de falha
- `11.01.02` **Failover** — troca automática para o reserva

### 11.02 Redundância de gateway (FHRP)

- `11.02.01` **HSRP** — gateway redundante (Cisco)
- `11.02.02` **VRRP** — gateway redundante (padrão aberto)
- `11.02.03` **GLBP** — redundância com balanceamento (Cisco)

### 11.03 Balanceamento de carga

- `11.03.01` **Load Balancing** — distribuir carga entre servidores
- `11.03.02` **Load Balancer** — o equipamento ou serviço
- `11.03.03` **Round Robin** — algoritmo de rodízio
- `11.03.04` **Least Connections** — algoritmo de menor número de conexões

## 12 Segurança de redes

### 12.01 Firewalls

- `12.01.01` **Firewalls** — conceito e posicionamento [PS]
- `12.01.02` **Packet Filtering** — filtragem sem estado
- `12.01.03` **Stateful Inspection** — filtragem com estado
- `12.01.04` **Circuit Level Gateway** — controle na camada de sessão
- `12.01.05` **Proxy** — intermediário na camada de aplicação
- `12.01.06` **Web Application (WAF)** — firewall de aplicação web
- `12.01.07` **Next-Generation (NGFW)** — firewall de nova geração

### 12.02 Controle de acesso

- `12.02.01` **ACLs** — listas de controle de acesso
- `12.02.02` **Security Groups** — firewall de instância na nuvem
- `12.02.03` **Zero Trust Architecture** — nunca confiar, sempre verificar

### 12.03 Ameaças e defesa

- `12.03.01` **Network Attacks** — spoofing, MITM, scanning e outros
- `12.03.02` **DoS & DDoS** — negação de serviço
- `12.03.03` **IDS / IPS** — detecção e prevenção de intrusão

### 12.04 Criptografia

- `12.04.01` **Encryption Basics** — simétrica, assimétrica, hash e certificados

## 13 VPN e túneis

### 13.01 VPNs

- `13.01.01` **VPNs** — conceito de rede privada virtual
- `13.01.02` **Site-to-Site vs Remote Access** — ligar redes vs ligar usuários [PS]
- `13.01.03` **IPSec vs SSL VPN** — duas famílias de VPN
- `13.01.04` **GRE / IPSec Tunnels** — encapsulamento e criptografia
- `13.01.05` **MPLS VPN** — VPN oferecida pela operadora

## 14 Design de rede

### 14.01 Princípios

- `14.01.01` **Network Design Principles** — hierarquia, modularidade, redundância
- `14.01.02` **Design Best Practices** — boas práticas consolidadas

### 14.02 Topologias de projeto

- `14.02.01` **Two-Tier** — núcleo colapsado
- `14.02.02` **Three-Tier** — acesso, distribuição e núcleo
- `14.02.03` **Spine-Leaf** — topologia de data center

### 14.03 Overlay

- `14.03.01` **VXLAN** — camada 2 sobre camada 3

## 15 Cloud e SD-WAN

### 15.01 Fundamentos de cloud

- `15.01.01` **Cloud Networking Basics** — VPC, sub-redes e gateways na nuvem
- `15.01.02` **Cloud Network Types** — pública, privada e híbrida
- `15.01.03` **Cloud Routing** — tabelas de rota na nuvem
- `15.01.04` **Cloud VPN** — ligar a rede local à nuvem

### 15.02 Provedores

- `15.02.01` **AWS** — rede na AWS
- `15.02.02` **Azure** — rede no Azure
- `15.02.03` **GCP** — rede no Google Cloud

### 15.03 WAN definida por software

- `15.03.01` **SD-WAN** — WAN gerenciada por software

## 16 Ferramentas e troubleshooting

### 16.01 Comandos essenciais

- `16.01.01` **ping** — testar alcance e latência [PS]
- `16.01.02` **traceroute / tracert** — ver o caminho até o destino
- `16.01.03` **ipconfig / ifconfig** — ver a configuração de rede (no Linux: ip) [PS]
- `16.01.04` **nslookup** — testar DNS (no Linux também: dig)
- `16.01.05` **netstat** — conexões e portas (no Linux: ss) [PS]
- `16.01.06` **speedtest** — medir velocidade
- `16.01.07` **Nmap** — descobrir hosts e portas (só na sua rede)

### 16.02 Análise de pacotes

- `16.02.01` **Packet Analysis** — ler o tráfego de verdade
- `16.02.02` **Wireshark** — a ferramenta de captura

### 16.03 Troubleshooting

- `16.03.01` **Troubleshooting** — resolver problemas com método [PS]
- `16.03.02` **Troubleshooting Methodologies** — de baixo pra cima, dividir e conquistar
- `16.03.03` **Common Network Issues** — os defeitos que mais aparecem

### 16.04 Simuladores

- `16.04.01` **Network Simulators** — por que e quando simular
- `16.04.02` **Cisco Packet Tracer** — simulador visual da Cisco
- `16.04.03` **GNS3** — emulador com imagens reais
- `16.04.04` **EVE-NG** — laboratório multi-fornecedor

## 17 Automação

### 17.01 Base

- `17.01.01` **Network Automation** — por que automatizar
- `17.01.02` **Linux for Networking** — o Linux como ferramenta de rede [PS]
- `17.01.03` **Shell & Scripting** — scripts no terminal [PS]
- `17.01.04` **Python for Networking** — Python aplicado a redes

### 17.02 Bibliotecas e ferramentas

- `17.02.01` **Netmiko** — SSH programático em equipamentos
- `17.02.02` **NAPALM** — abstração multi-fornecedor
- `17.02.03` **Ansible** — automação declarativa

### 17.03 APIs e modelos de dados

- `17.03.01` **APIs** — APIs para redes
- `17.03.02` **NETCONF** — configuração via XML/SSH
- `17.03.03` **RESTCONF** — configuração via HTTP
- `17.03.04` **YANG** — linguagem de modelagem de dados

### 17.04 Infraestrutura como código

- `17.04.01` **Infrastructure as Code** — infra versionada
- `17.04.02` **Terraform** — IaC declarativo

## 18 Observabilidade

### 18.01 Monitoramento

- `18.01.01` **Observability** — métricas, logs e traces
- `18.01.02` **NetFlow / sFlow** — telemetria de fluxos
- `18.01.03` **Prometheus** — coleta de métricas [PS]
- `18.01.04` **Grafana** — painéis [PS]
- `18.01.05` **Datadog** — observabilidade SaaS
- `18.01.06` **Dynatrace** — observabilidade SaaS

## 19 Certificações

### 19.01 Certificações

- `19.01.01` **CompTIA Network+** — base neutra de fornecedor
- `19.01.02` **CompTIA Security+** — base de segurança
- `19.01.03` **CCNA** — associado Cisco
- `19.01.04` **CCNP** — profissional Cisco
- `19.01.05` **Cloud Certifications** — certificações de rede em nuvem
