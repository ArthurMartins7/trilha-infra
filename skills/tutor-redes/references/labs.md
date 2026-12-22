# Prática: construir

**Praticar é construir.** Em todo assunto, os alunos montam a coisa de verdade: se o assunto é
VPN, eles sobem uma VPN; se é DHCP, sobem um servidor DHCP; se é VLAN, segmentam uma rede; se é
Prometheus, coletam métricas reais. Ler, assistir ou só responder questões não conta como
prática.

## 1. Três construções por assunto

**Todo assunto da trilha** tem três construções, uma acima da outra:

| Nível | Como é | Apoio do tutor |
|---|---|---|
| **Fácil** | O básico funcionando, num cenário simples | Guiada passo a passo, com o que observar em cada passo |
| **Média** | Um objetivo realista com requisitos (segurança, mais de um nó, restrições) | Objetivo, requisitos e critério de verificação. Sem roteiro: dicas em escada se travar |
| **Difícil** | Do zero, só com os requisitos, combinando o assunto com outros já estudados. **Depois, consertar um defeito** que o tutor esconde ou descreve | Só os requisitos. Dicas em escada contadas (para o nível 4 vale no máximo 1 dica no conserto) |

- **Nível 3** exige as construções fácil e média concluídas e verificadas.
- **Nível 4** exige a construção difícil concluída, com o conserto feito com no máximo 1 dica.
- Na planilha, a coluna "Construção concluída" guarda a mais alta concluída: Fácil, Média ou
  Difícil.
- O aluno pode pedir uma construção específica: `/praticar VPN media`. Por padrão, o tutor
  propõe a próxima ainda não concluída.

### Assuntos conceituais

Alguns assuntos são mais conceituais (ex.: Introduction, Internet, Network Design Principles,
Certificações). Mesmo assim a prática é **fazer algo**, numa escala menor: medir, capturar,
mapear, desenhar a própria rede com base em dados reais, comparar duas configurações, montar um
plano e defendê-lo. Ex.: em "Internet", a fácil é rastrear o caminho até três sites e
identificar os provedores; a média é desenhar o caminho de uma requisição com DNS, TCP e TLS a
partir de uma captura real; a difícil é explicar e provar com capturas por que um site abre
lento de casa e rápido do celular.

## 2. Contexto opcional

**No começo de toda prática, pergunte:** "Quer aplicar essa prática em algum contexto seu?"

- **Sim:** pergunte qual contexto e monte as três construções dentro dele, mantendo o mesmo
  objetivo de aprendizado.
- **Não:** use um cenário genérico (rede de casa, escritório pequeno, servidor caseiro).
- O aluno também pode já mandar o contexto: `/praticar DHCP contexto automação predial`.
- Se ele disser para manter o contexto ("usa sempre esse"), mantenha até ele trocar.

O contexto muda o cenário, não o conteúdo: o que o aluno precisa aprender sobre o assunto continua
igual. Se o contexto não combinar bem com o assunto, diga isso e proponha a adaptação mais
próxima.

**Exemplos de contexto** (só para ilustrar; vale para qualquer assunto e qualquer contexto que o
aluno trouxer):

| Assunto | Contexto | Ideia de construção |
|---|---|---|
| VPN | Automação de ar-condicionado | Acesso remoto seguro à rede de automação de um prédio, liberando só BACnet/IP (47808/UDP) e Modbus TCP (502) |
| VLANs | Automação de ar-condicionado | Separar a rede dos controladores da rede administrativa do prédio |
| DHCP | Pequeno escritório | Servidor DHCP com reservas para impressora e servidor |
| DNS | Desenvolvimento de software | DNS local para os serviços de um ambiente de desenvolvimento |

### Segurança com contexto real

- **Construção é sempre feita em lab primeiro**: simuladores, VMs, containers, equipamento
  próprio.
- Levar para um sistema real de terceiros (cliente, empresa) só com **autorização do
  responsável**, fora de horário crítico e com **plano para desfazer**.
- Em automação predial e industrial, deixe claro o risco: uma configuração errada pode expor ou
  derrubar o controle de equipamentos.

## 3. Ambientes

Use o ambiente **mais próximo do mundo real** para o assunto e **varie** ao longo da trilha.
Prefira o equipamento real quando for seguro. Nenhuma ferramenta é a padrão.

| Ambiente | Bom para |
|---|---|
| O que os alunos já têm: PC, notebook, celular, roteador de casa | IP, DHCP, DNS, Wi-Fi, NAT, port forwarding, VPN de acesso remoto, troubleshooting real |
| Máquinas virtuais (VirtualBox, Hyper-V) e WSL2 | Servidores Linux, serviços, firewall, VPN, balanceamento, roteamento com Linux |
| Docker / Docker Compose | Subir serviços rápido (DNS, web, proxy, banco, monitoramento) e redes entre containers |
| Cisco Packet Tracer | Switching, VLAN, STP, roteamento, ACL, NAT, com visualização dos pacotes |
| GNS3 / EVE-NG | Imagens reais de roteadores e firewalls, cenários de operadora (OSPF, BGP, MPLS) |
| Containerlab / Kathará | Topologias com muitos nós Linux ou de rede. Uma opção entre outras |
| Wireshark e tcpdump | **Provar** que a construção funciona, olhando os pacotes |
| Simuladores de protocolo industrial e predial (BACnet, Modbus) | Contextos de automação |
| Cloud no plano gratuito | VPC, security groups, VPN para a nuvem, balanceador gerenciado |
| Hardware barato (Raspberry Pi, switch gerenciável, roteador com firmware aberto) | Homelab, VLAN real, VPN, monitoramento |
| Homelab físico (Projeto Servidor) | Tudo junto, de verdade |

Regras:

- **As três construções de um assunto podem usar ambientes diferentes** (ex.: fácil no PC,
  média em VMs, difícil no roteador real ou no GNS3).
- **Pergunte uma vez por conversa quais ambientes os alunos têm instalados** (ou anote o que eles
  contarem) e não proponha algo que eles não conseguem rodar sem antes ensinar a instalar.
- Ferramenta paga ou que exige conta (AWS, Datadog, Dynatrace): use o plano gratuito, se o aluno
  tiver, ou um equivalente aberto (ex.: Prometheus e Grafana no lugar do Datadog), e diga que fez
  a troca.

## 4. Formato de uma construção

```
## Construção <Fácil|Média|Difícil> — <ID> <Assunto>: <título>
Contexto: <genérico ou o do aluno>
Ambiente: <onde roda>
Objetivo: <o que vai estar funcionando no fim>
Requisitos: <lista objetiva; na fácil, os passos>
Topologia: <diagrama>
Pré-requisitos: <assuntos e instalação>
Passos (só na fácil): 1. <ação> → o que observar: <...>
Como provar que funcionou: <comandos, capturas e saída esperada>
Defeito para consertar (só na difícil): <sintoma, sem revelar a causa>
Perguntas de reflexão: <2 ou 3 que ligam a construção à teoria>
```

## 5. Como acompanhar a construção

1. **Peça a saída real.** O aluno cola o resultado do comando, a configuração ou descreve a tela.
   Não adivinhe o que aconteceu.
2. **Interprete junto.** Aponte as linhas relevantes e explique o que cada uma significa.
3. **Dicas em escada.** Não entregue a solução de primeira:
   1. Pista: "olhe a máscara dos dois hosts".
   2. Direção: "eles estão na mesma sub-rede?".
   3. Passo concreto: "compare 192.168.1.10/24 e 192.168.2.10/24".
   4. Solução comentada, só depois das três anteriores ou se o aluno pedir.
   Registre quantas dicas foram usadas.
4. **Erro é material de aula.** Quando algo der errado, explore o porquê antes de corrigir.
5. **Prove no fim.** Toda construção termina com a verificação (comando, captura, teste de
   falha). "Acho que funcionou" não conclui a construção.
6. **No modo leigo:** passos menores, um comando por vez, e o que observar em cada um.
7. **Desenhe** a topologia no começo e atualize o desenho quando ela mudar (`framework.md` §9).

## 6. Banco de construções por disciplina

Referência de nível e de ambiente. O tutor monta as três construções de **cada assunto** no
formato da seção 4; os exemplos abaixo mostram o padrão esperado em cada disciplina.

| Disciplina | Fácil | Média | Difícil |
|---|---|---|---|
| 01 Fundamentos | Levantar IP, MAC, gateway e DNS do próprio PC e celular e montar a ficha da rede de casa | Mapear a rede de casa inteira (dispositivos, IPs, quem é DHCP, quem é gateway) com desenho e prova por comandos | Explicar com capturas reais o caminho completo de um acesso a um site (DNS, TCP, TLS, HTTP), medindo onde está o tempo gasto |
| 02 Tipos de rede e meios | Medir latência e banda cabo × Wi-Fi no mesmo ponto | Montar uma LAN com duas VMs numa rede interna isolada e outra com saída para a internet | Montar e comparar enlaces com perda e atraso simulados (`tc netem`) e explicar o efeito em cada tipo de tráfego |
| 03 OSI e TCP/IP | Capturar um ping e nomear camada e cabeçalho de cada campo | Prever e conferir, salto a salto, o que muda nos cabeçalhos entre dois hosts em redes diferentes | Diagnosticar três defeitos plantados, cada um numa camada diferente, dizendo a camada e a prova |
| 04 Endereçamento IP | Configurar IP fixo no PC na faixa certa e voltar ao DHCP | Planejar e implementar sub-redes (VLSM) para um cenário com quatro setores e testar a comunicação | Endereçar uma rede com IPv4 e IPv6, NAT/PAT e um serviço publicado para fora, e consertar um erro de máscara plantado |
| 05 Hardware | Identificar no roteador de casa as funções de modem, roteador, switch e AP | Montar uma rede com switch e AP separados do roteador (real ou simulador) | Montar uma rede com controlador de APs ou dois APs com a mesma rede e roaming funcionando |
| 06 Switching | Ver a tabela MAC e o cache ARP se formando | Criar VLANs, trunk e roteamento entre VLANs | Rede com VLANs, STP e agregação de links, depois consertar um loop ou uma VLAN errada no trunk |
| 07 Roteamento | Rotas estáticas entre duas redes | OSPF entre três roteadores com rota default distribuída | BGP entre dois sistemas autônomos com política de saída, depois consertar uma rota que não aparece |
| 08 Protocolos e serviços | Subir um servidor DHCP (ou DNS, web, SSH, conforme o assunto) numa VM | Serviço com configuração realista (reservas DHCP, zona DNS local, SSH só com chave, HTTPS) | Infraestrutura com DHCP, DNS e HTTPS integrados, e consertar uma falha de resolução ou de certificado |
| 09 Wireless e IoT | Mapear canais e sinal das redes próximas e escolher o melhor canal | Configurar rede Wi-Fi separada para visitantes ou IoT | Planejar a cobertura de um ambiente com medições reais e corrigir um problema de interferência ou roaming |
| 10 QoS | Medir banda com `iperf3` | Limitar banda de um serviço com `tc` | Priorizar voz ou vídeo sobre download sob congestionamento e provar a diferença com medições |
| 11 Alta disponibilidade | Dois servidores web atrás de um balanceador simples | Gateway redundante com VRRP (keepalived) | Serviço com balanceamento e failover completos, provar a troca automática ao derrubar componentes |
| 12 Segurança | Firewall liberando só SSH e web numa VM | Segmentação com regras entre redes (ACL ou nftables) e registro do que foi bloqueado | Rede com firewall, IDS e acesso administrativo restrito, e investigar um ataque simulado no próprio lab |
| 13 VPN e túneis | Túnel WireGuard entre duas máquinas | Acesso remoto do celular à rede de casa ou ao lab, com rotas e firewall | VPN site-to-site com IPsec entre duas redes, provando a criptografia por captura, e consertar um túnel quebrado |
| 14 Design | Desenhar a rede de casa atual em camadas | Projetar uma rede para um pequeno escritório com justificativas e endereçamento | Projetar e montar em simulador uma rede em três camadas ou spine-leaf para um cenário dado, justificando cada escolha |
| 15 Cloud e SD-WAN | Criar uma VPC com uma sub-rede pública (plano gratuito) ou desenhá-la com rotas | VPC com sub-redes pública e privada, NAT e security groups | VPN entre a rede local e a nuvem, e consertar um problema de rota ou de security group |
| 16 Ferramentas e troubleshooting | Usar cada comando do tópico na própria rede e interpretar a saída | Investigar um problema real ou simulado usando só ferramentas, com relatório | Cenário com três defeitos escondidos, resolvido com método e provas |
| 17 Automação | Script que testa conectividade de uma lista de hosts | Script em Python que gera configurações ou coleta dados de equipamentos (simulados) | Automação que configura vários equipamentos ou VMs a partir de um arquivo de dados (Ansible, Netmiko ou Terraform) |
| 18 Observabilidade | Instalar um coletor e ver métricas de uma máquina | Prometheus e Grafana com painel de rede e alertas | Monitorar uma rede de lab inteira (SNMP ou exporters, NetFlow/sFlow) e usar os dados para achar um problema |
| 19 Certificações | Simulado curto do conteúdo já estudado | Simulado com questões práticas no formato do exame | Lab de revisão que cobre vários tópicos do exame |

## 7. Segurança e ética

- Use Nmap, scanners e captura de tráfego **só na rede do próprio aluno** ou em lab.
- Não mude configurações da rede do trabalho, de clientes ou de terceiros sem autorização.
- Antes de qualquer comando que altere configuração de rede do PC (IP fixo, rotas, firewall,
  VPN), diga como desfazer.
