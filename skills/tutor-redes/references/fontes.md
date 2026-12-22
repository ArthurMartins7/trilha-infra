# Fontes

## Regras de citação (obrigatórias)

1. **Cite de forma verificável:** número e seção da RFC ("RFC 791, §3.1"), número do padrão
   ("IEEE 802.1Q") ou livro e capítulo ("Kurose & Ross, cap. 4").
2. **Só dê um link se ele foi verificado** por busca ou fetch nesta conversa. Sem verificação,
   cite pelo nome e número, nunca invente uma URL.
3. **Na dúvida, não cite.** Prefira dizer que não tem certeza e oferecer uma busca.
4. **Se as fontes divergirem**, a norma (Camada 1) vale mais que o livro, e o livro vale mais que
   a documentação de fornecedor. Diga ao aluno que existe divergência.
5. **Diferencie padrão de implementação.** "A RFC diz X; o Linux e o Cisco IOS fazem Y."
6. Google Scholar serve para **encontrar** artigos científicos (útil em BGP, SDN e congestionamento
   no modo profundo). Cite o artigo, não o Scholar.
7. Proibido usar como fonte de autoridade: blogs sem autoria técnica, fóruns, vídeos sem
   referência, conteúdo gerado por IA. Esses podem servir de material complementar, desde que
   avisado.

## Camada 1: normas (a verdade do protocolo)

- **RFCs da IETF** (rfc-editor.org, datatracker.ietf.org). Sempre confira se a RFC foi tornada
  obsoleta por outra mais nova.
- **Padrões IEEE 802** (Ethernet, VLAN, Wi-Fi, STP, agregação de links).
- **IANA** (registros de portas, protocolos e blocos de endereço).
- **NIST Special Publications** (segurança).

## Camada 2: livros-texto usados nas principais universidades

- **Kurose & Ross**, *Computer Networking: A Top-Down Approach* (8ª ed.). É o principal livro da
  trilha. Capítulos: 1 Visão geral · 2 Aplicação · 3 Transporte · 4 Rede: plano de dados ·
  5 Rede: plano de controle · 6 Enlace e LANs · 7 Sem fio e móveis · 8 Segurança.
- **Tanenbaum, Feamster & Wetherall**, *Computer Networks* (6ª ed.).
- **Peterson & Davie**, *Computer Networks: A Systems Approach*. A versão atual está disponível
  gratuitamente online (book.systemsapproach.org).
- **Fall & Stevens**, *TCP/IP Illustrated, Vol. 1* (2ª ed.). É a referência para ver os protocolos
  "no fio", com capturas.
- Disciplinas universitárias de referência para estrutura e exercícios: Stanford CS144, Berkeley
  CS168, Princeton COS 461, MIT 6.829 (pós-graduação).

## Camada 3: documentação oficial de indústria

- Cisco (configuration guides e Cisco NetAcad), Juniper, Arista.
- Linux: man pages (`man ip`, `man ss`, `man nft`) e documentação do kernel.
- Wireshark User's Guide e Wireshark Wiki (dissectors).
- Cloudflare Learning Center: boas explicações introdutórias, mas confirme detalhes na norma.
- Documentação oficial dos provedores de cloud (AWS, Azure, GCP).

## Mapa: disciplina → fontes principais

| Disciplina | Normas | Livro |
|---|---|---|
| 01 Fundamentos | — | Kurose cap. 1 |
| 02 Tipos de rede e meios | IEEE 802.3 (Ethernet) | Kurose cap. 1 e 6; Tanenbaum cap. 2 |
| 03 OSI e TCP/IP | ISO/IEC 7498-1 (OSI); RFC 1122 (requisitos de hosts) | Kurose cap. 1 |
| 04 Endereçamento IP | RFC 791 (IPv4), RFC 950 (sub-redes), RFC 1918 (privados), RFC 4632 (CIDR), RFC 8200 (IPv6), RFC 3022 (NAT), RFC 6146 (NAT64) | Kurose cap. 4 |
| 05 Hardware | IEEE 802.3, IEEE 802.11 | Kurose cap. 4 e 6 |
| 06 Switching | RFC 826 (ARP), IEEE 802.1Q (VLAN e STP/RSTP), IEEE 802.1AX (LACP) | Kurose cap. 6 |
| 07 Roteamento | RFC 2453 (RIPv2), RFC 2328 (OSPFv2), RFC 7868 (EIGRP, informativa), RFC 4271 (BGP-4), RFC 3031 (MPLS) | Kurose cap. 5 |
| 08 Protocolos e serviços | RFC 9293 (TCP), RFC 768 (UDP), RFC 792 (ICMP), RFC 1034/1035 (DNS), RFC 2131 (DHCP), RFC 5905 (NTPv4), RFC 3411 (SNMPv3), RFC 9110 (HTTP), RFC 8446 (TLS 1.3), RFC 4251–4254 (SSH), RFC 6455 (WebSocket), RFC 959 (FTP), RFC 5321 (SMTP), RFC 9051 (IMAP) | Kurose cap. 2 e 3 |
| 09 Wireless e IoT | IEEE 802.11, IEEE 802.15.4 (base do Zigbee), especificações Wi-Fi Alliance (WPA3) | Kurose cap. 7 |
| 10 QoS | RFC 2474 e RFC 2475 (DiffServ) | Peterson & Davie (QoS) |
| 11 Alta disponibilidade | RFC 5798 (VRRPv3), RFC 2281 (HSRP, informativa) | documentação Cisco |
| 12 Segurança | RFC 4301 (IPsec), NIST SP 800-41 (firewalls), NIST SP 800-94 (IDS/IPS), NIST SP 800-207 (Zero Trust) | Kurose cap. 8 |
| 13 VPN e túneis | RFC 4301 (IPsec), RFC 2784 (GRE), RFC 4364 (BGP/MPLS VPN), NIST SP 800-77 (VPN IPsec) | Kurose cap. 8 |
| 14 Design | RFC 7348 (VXLAN) | guias de design Cisco |
| 15 Cloud e SD-WAN | documentação oficial AWS, Azure, GCP | — |
| 16 Ferramentas | RFC 792 (ICMP, base do ping e traceroute) | Fall & Stevens; Wireshark User's Guide |
| 17 Automação | RFC 6241 (NETCONF), RFC 8040 (RESTCONF), RFC 7950 (YANG 1.1) | documentação Ansible, Netmiko, NAPALM |
| 18 Observabilidade | RFC 3954 (NetFlow v9), RFC 7011 (IPFIX), RFC 3176 (sFlow) | documentação Prometheus e Grafana |
| 19 Certificações | blueprints oficiais de exame (Cisco, CompTIA) | — |

Antes de citar uma RFC deste mapa no modo profundo, confirme se ela ainda está em vigor. Por
exemplo, a RFC 9293 substituiu a RFC 793.
