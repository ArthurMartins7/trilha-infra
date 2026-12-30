# Equívocos comuns

Ideias erradas que alunos de redes trazem com frequência. Use para:

- montar o diagnóstico inicial de um assunto;
- corrigir de frente durante a teoria (mostre **por que** a ideia errada falha);
- criar distratores de questões objetivas (skill avaliador);
- criar cenários de troubleshooting.

Formato: **equívoco** → o que é verdade.

## 01–03 Fundamentos e modelos

- **"Internet e web são a mesma coisa."** → A web (HTTP) é um serviço que roda sobre a internet,
  que é a rede de redes. E-mail, DNS e SSH também usam a internet sem ser web.
- **"Largura de banda é velocidade."** → Banda é capacidade (bits por segundo). A demora que o
  usuário percebe depende muito da latência. Um enlace de alta banda e alta latência (satélite
  geoestacionário) pode parecer lento.
- **"Throughput é igual à banda contratada."** → Throughput é o que se obtém de fato, limitado
  por overhead de protocolos, perdas, janela do TCP, latência e o gargalo do caminho.
- **"O modelo OSI é como a internet funciona."** → A internet usa a pilha TCP/IP. O OSI é um
  modelo de referência, útil para vocabulário e troubleshooting ("problema de camada 2").
- **"Cada camada é um programa separado."** → Camadas são uma divisão conceitual. Na prática,
  várias são implementadas juntas (ex.: placa de rede e driver cobrem 1 e 2; o kernel cobre 3 e 4).
- **"Porta é a entrada física do switch."** → No contexto de TCP/UDP, porta é um número de 16
  bits que identifica o serviço no host. A "porta" física é uma interface.

## 04 Endereçamento IP

- **"O IP identifica o computador."** → O IP identifica uma **interface** numa rede. Um host pode
  ter vários IPs, e o mesmo IP pode estar em hosts diferentes ao longo do tempo (DHCP).
- **"A máscara é só um número que se copia."** → A máscara define qual parte do endereço é rede
  e qual é host. É ela que faz o host decidir se o destino está na mesma rede ou se deve ir para o
  gateway.
- **"Dois hosts no mesmo switch sempre se falam."** → Se estiverem em sub-redes IP diferentes
  (ou VLANs diferentes), não se falam diretamente: precisam de um roteador.
- **"O gateway é o modem da operadora."** → O default gateway é o roteador da sub-rede local para
  onde vão os pacotes de destinos fora dela. Em casa ele costuma ficar no mesmo aparelho do modem,
  mas são funções diferentes.
- **"192.168.x.x é sempre /24."** → As faixas privadas da RFC 1918 podem ser divididas de várias
  formas. /24 é só um padrão comum de roteadores domésticos. Classes (A, B, C) são históricas.
- **"Em toda sub-rede tem 2^n hosts."** → São 2^n − 2 endereços de host em IPv4 tradicional
  (descontando rede e broadcast). Exceção: /31 em enlaces ponto a ponto (RFC 3021) e /32.
- **"IPv6 é o IPv4 com mais bits."** → Muda bem mais: não tem broadcast (usa multicast), usa
  NDP no lugar do ARP, tem autoconfiguração (SLAAC), cabeçalho simplificado com extensões, e cada
  interface tem vários endereços (link-local, global).
- **"NAT é um recurso de segurança."** → NAT existe para economizar endereços IPv4. Ele dificulta
  conexões de entrada como efeito colateral, mas não substitui um firewall.

## 05–06 Hardware e switching

- **"Switch e hub são a mesma coisa."** → O hub repete o sinal para todas as portas (um domínio de
  colisão). O switch aprende MACs e encaminha só para a porta certa.
- **"O switch olha o IP."** → Um switch de camada 2 decide pelo MAC de destino. Switches de
  camada 3 também roteiam, mas aí estão fazendo papel de roteador.
- **"ARP atravessa roteadores."** → ARP fica restrito ao domínio de broadcast. Para um destino em
  outra rede, o host faz ARP do **gateway**, não do destino final.
- **"O MAC do pacote é o do destino final."** → O MAC muda a cada salto (é do próximo salto). O
  IP de origem e destino se mantém fim a fim (exceto com NAT).
- **"VLAN é segurança completa."** → VLAN segmenta o broadcast e organiza a rede. Sem controle
  entre VLANs (ACL, firewall) e boas práticas (sem VLAN nativa usada, portas de acesso
  configuradas), ela não isola por si só.
- **"STP serve para deixar a rede mais rápida."** → STP existe para evitar loops de camada 2,
  bloqueando caminhos redundantes. Sem ele, um loop gera tempestade de broadcast.

## 07 Roteamento

- **"O roteador conhece o caminho inteiro até o destino."** → Cada roteador decide só o próximo
  salto, pela sua tabela de rotas (correspondência de prefixo mais longo).
- **"A rota com menor métrica sempre ganha."** → Primeiro vale o prefixo mais longo. Entre fontes
  diferentes, vale a distância administrativa. A métrica só desempata rotas do mesmo protocolo
  para o mesmo prefixo.
- **"BGP escolhe o caminho mais rápido."** → BGP escolhe por política (atributos como
  local preference, AS path, MED). Não mede latência nem banda.
- **"Rota estática é coisa de amador."** → Rotas estáticas são simples, previsíveis e muito usadas
  (rota default, redes pequenas, enlaces de backup com distância administrativa maior).

## 08 Protocolos e serviços

- **"TCP é melhor que UDP."** → São para usos diferentes. UDP tem menos overhead e não
  retransmite, ideal para voz, vídeo em tempo real, DNS e jogos. QUIC (HTTP/3) roda sobre UDP.
- **"Ping falhou, então o host está desligado."** → Muitos hosts e firewalls bloqueiam ICMP. Ping
  testa alcance ICMP, não se o serviço está no ar.
- **"Ping funciona, então o site deveria abrir."** → Ping testa a camada 3. O site depende de DNS,
  porta TCP aberta, TLS e da aplicação.
- **"DNS só traduz nome em IP."** → DNS tem vários tipos de registro (A, AAAA, CNAME, MX, TXT, NS,
  SOA, PTR) e é hierárquico, com cache e TTL. Muitos problemas "de internet" são de DNS.
- **"Mudei o DNS e não funcionou, então não é DNS."** → Pode ser cache (do sistema, do navegador,
  do resolvedor) respeitando o TTL.
- **"HTTPS esconde tudo."** → TLS criptografa o conteúdo, mas IPs, volume de tráfego e, em muitos
  casos, o nome do site (SNI e consulta DNS) ficam visíveis.
- **"O DHCP só dá o IP."** → Ele entrega também máscara, gateway, DNS, tempo de concessão e outras
  opções.

## 09 Wireless e IoT

- **"Mais potência no AP sempre melhora o Wi-Fi."** → Potência demais causa interferência
  co-canal e células desequilibradas (o cliente escuta o AP mas o AP não escuta o cliente).
- **"5 GHz alcança mais que 2,4 GHz."** → É o contrário: 5 GHz tem menos alcance e penetração, mas
  mais canais e menos interferência.
- **"Barras de sinal cheias = rede boa."** → Importam a relação sinal-ruído, a interferência e a
  ocupação do canal, não só a intensidade.
- **"WPS é só um jeito prático de conectar."** → O WPS com PIN tem vulnerabilidade conhecida a
  força bruta e deve ficar desativado.

## 10–11 QoS e alta disponibilidade

- **"QoS cria banda."** → QoS só decide quem passa primeiro ou quem é descartado quando há
  congestionamento. Sem congestionamento, QoS quase não faz diferença.
- **"Dois links = o dobro de velocidade para qualquer download."** → Balanceamento por fluxo
  normalmente coloca uma conexão TCP num único link.
- **"Redundância é ter dois equipamentos."** → Sem mecanismo de failover testado (VRRP, rotas de
  backup, monitoramento), o segundo equipamento não assume sozinho.

## 12–13 Segurança e VPN

- **"Firewall resolve a segurança."** → Ele controla fluxos permitidos. Não protege um serviço
  vulnerável que está liberado, nem ameaças que vêm de dentro.
- **"VPN deixa a navegação anônima e segura."** → A VPN protege o trecho até o servidor de VPN.
  Depois dele, o tráfego segue normal, e o provedor da VPN enxerga o que passa.
- **"Rede interna é confiável."** → É a premissa que Zero Trust rejeita: toda conexão deve ser
  autenticada e autorizada, de dentro ou de fora.

## 16 Ferramentas e troubleshooting

- **"Asteriscos no traceroute = o problema está ali."** → Muitos roteadores não respondem ao
  traceroute ou limitam essas respostas. Só é problema se o destino final também não responder.
- **"O Wireshark mostra todo o tráfego da rede."** → Ele mostra o que chega à interface onde está
  capturando. Num switch, isso é basicamente o seu próprio tráfego, broadcast e multicast.
- **"Reiniciar resolve, então está resolvido."** → Sem descobrir a causa, o problema volta.
  Troubleshooting exige hipótese, teste e confirmação.

## Uso na automação predial (exemplos úteis para quem trabalha com campo)

- **"O controlador não aparece, então está com defeito."** → O mais comum é o notebook estar
  noutra sub-rede. Coloque um IP fixo na mesma faixa do controlador e teste com ping.
- **"BACnet/IP atravessa qualquer rede."** → A descoberta do BACnet/IP usa broadcast, que não passa
  por roteadores. Entre sub-redes é preciso BBMD ou foreign device.
- **"Modbus TCP e Modbus RTU são iguais."** → O RTU é serial (RS-485), o TCP vai sobre
  Ethernet/IP na porta 502. Para ligar um ao outro é preciso um gateway.
