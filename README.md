# Rede de uma prefeitura com VLANs e ACLs (Cisco Packet Tracer)

Estudo de caso fictício, feito para praticar segmentação de redes, configuração de equipamentos, protocolos e entender como tudo isso funciona na prática.

## Problemas
- Com todos os setores na mesma rede, um malware em um único computador consegue alcançar os demais com facilidade.
- Com apenas um servidor, uma falha nele pode interromper os serviços da prefeitura.
- Sem um firewall na borda, não há controle do que sai da rede para a internet.

## Soluções
- **Segmentação:** cada setor fica em sua própria VLAN, e as ACLs controlam quem acessa o quê, limitando a propagação de ameaças.
- **Servidor reserva:** um segundo servidor fica disponível para assumir os serviços caso o principal falhe.
- **Firewall na borda:** um ASA faz NAT e controla o que sai da prefeitura para a internet.

## Topologia
- 1 switch de camada 3 (3560-24PS)
- 3 switches de acesso (2960), representando um por andar
- 2 servidores (SRV-01 principal e SRV-02 reserva)
- 1 access point, 12 PCs e 1 smartphone
- 1 firewall (ASA 5506-X)
- 1 roteador (1941) e 1 servidor, que simulam a internet

![Topologia](imagens/topologia.png)

| VLAN | Setor | Rede |
|---|---|---|
| 10 | Gabinete | 192.168.10.0/24 |
| 20 | Administração e RH | 192.168.20.0/24 |
| 30 | Finanças e Tributos | 192.168.30.0/24 |
| 40 | Saúde | 192.168.40.0/24 |
| 50 | Educação | 192.168.50.0/24 |
| 60 | TI | 192.168.60.0/24 |
| 70 | Servidores | 192.168.70.0/24 |
| 80 | Wi-Fi público | 192.168.80.0/24 |

| Enlace | Rede | Observação |
|---|---|---|
| 3560 e firewall | 10.0.0.0/30 | Faixa privada, separada dos setores |
| Firewall e roteador (ISP) | 203.0.113.0/30 | Faixa reservada para documentação |
| Servidor da internet | 198.51.100.0/24 | Faixa reservada para documentação |

As faixas `203.0.113.x` e `198.51.100.x` simulam a internet sem risco de conflito com endereços reais.

## Funções implementadas até o momento
- VLANs por setor e roteamento entre elas
- DHCP no switch de camada 3
- DNS (`sistema.prefeitura.local`)
- Página da prefeitura (HTTP)
- ACLs de controle de acesso
- Wi-Fi público com WPA2-PSK
- Servidor reserva com troca manual
- Firewall (ASA) com NAT e inspeção de ICMP
- Regras de saída no firewall: o Wi-Fi só acessa HTTPS, e os setores, HTTPS, DNS e ping

Outros serviços ainda serão implementados (veja os próximos passos).

| Servidor | IP | Função |
|---|---|---|
| SRV-01 (principal) | 192.168.70.10 | Página da prefeitura (HTTP) |
| SRV-02 (reserva) | 192.168.70.11 | Reserva do principal e DNS |

### Servidor reserva
Na ferramenta, a troca para o servidor reserva é feita manualmente: se o principal falhar, altera-se o registro DNS para `192.168.70.11`, com o serviço HTTP ligado no reserva. Na vida real, é possível usar outras soluções, como um balanceador de carga ou um cluster de alta disponibilidade, para evitar a troca manual.

## Regras de acesso
- Os setores acessam os servidores, mas não uns aos outros.
- A TI alcança os setores. Eles só respondem ao ping e a conexões TCP.
- O Wi-Fi público não acessa a rede interna.

```
access-list 101 permit udp any any eq bootps
access-list 101 permit ip any 192.168.70.0 0.0.0.255
access-list 101 permit icmp any 192.168.60.0 0.0.0.255 echo-reply
access-list 101 permit tcp any 192.168.60.0 0.0.0.255 established
access-list 101 deny ip any 192.168.0.0 0.0.255.255
access-list 101 permit ip any any

access-list 180 permit udp any any eq bootps
access-list 180 deny ip any 192.168.0.0 0.0.255.255
access-list 180 permit ip any any
```

A ACL 101 é aplicada na entrada das VLANs 10 a 50, e a ACL 180, na VLAN 80.

### Firewall
O ASA separa a rede interna (`inside`, nível 100) da internet simulada (`outside`, nível 0). Ele traduz os endereços internos com NAT, de modo que a internet enxerga só o IP `203.0.113.2`, e permite a volta das respostas de ping com a inspeção de ICMP.

Regras de saída, aplicadas na entrada da interface `inside`:

```
access-list SAIDA extended permit tcp 192.168.80.0 255.255.255.0 any eq 443
access-list SAIDA extended deny ip 192.168.80.0 255.255.255.0 any
access-list SAIDA extended permit icmp 192.168.0.0 255.255.0.0 any
access-list SAIDA extended permit tcp 192.168.0.0 255.255.0.0 any eq 443
access-list SAIDA extended permit udp 192.168.0.0 255.255.0.0 any eq 53
access-group SAIDA in interface inside
```

O bloqueio do Wi-Fi vem antes das regras dos setores porque ele também está dentro da faixa `192.168.0.0/16`: a primeira regra que combina decide.

## Testes

| Origem | Destino | Resultado |
|---|---|---|
| Gabinete | Servidor principal | Responde |
| Gabinete | Finanças | Bloqueado |
| TI | Gabinete | Responde |
| Wi-Fi público | Servidor principal | Bloqueado |
| Gabinete | sistema.prefeitura.local | Página abre |
| Gabinete | Servidor da internet (198.51.100.10) | Responde, passando pelo firewall |

## Problemas que resolvi

### O nome do sistema não abria
O ping para o servidor DNS falhava porque o IP dele estava digitado como `198.162.70.11`. Corrigi para `192.168.70.11`.

![IP digitado errado](imagens/erro-ip.png)

![Ping sem resposta](imagens/erro-ping.png)

### Os PCs internos não acessavam a internet
Depois de configurar o firewall, os PCs internos não alcançavam o servidor da internet. Testei o caminho trecho por trecho (3560, firewall, roteador ISP e servidor) até encontrar a falha, corrigi e confirmei com o ping do PC ao servidor da internet.

### Testes entre o Wi-Fi e a internet simulada
Testei o ping do smartphone (VLAN 80) até o servidor da internet e também no sentido contrário, para entender o que o firewall e o NAT permitem em cada direção.

### Conexão com o site da prefeitura
Depois das alterações na rede, refiz o teste de acesso ao site da prefeitura (`sistema.prefeitura.local`) para confirmar que o DNS e o servidor continuavam funcionando.

### O servidor da internet alcança a rede interna?
Testei se o servidor da internet consegue acessar o servidor interno, para verificar que a rede interna não fica exposta a quem está do lado de fora.

## Limitações
- A segmentação limita a propagação de malware, mas não a impede.
- Dentro da mesma VLAN os dispositivos continuam se comunicando.
- As ACLs não substituem um firewall: não acompanham as conexões, e respostas UDP dos setores para a TI são bloqueadas.
- Há um único switch de camada 3, que é um ponto único de falha.
- O DNS roda só no servidor reserva: se ele falhar, o nome deixa de funcionar.
- O firewall é um ponto único de falha da saída para a internet.
- O firewall filtra pela porta, e não pelo conteúdo: ele não confere se o tráfego da porta 443 é mesmo HTTPS.
- Isso limita o acesso entre as redes, mas não torna a rede à prova de invasão: faltam senhas de administração nos switches, desligar portas sem uso e restringir as VLANs nos trunks.

### Limitações da ferramenta
- Não há SFTP, e o FTP não cria pastas separadas por usuário.
- A troca para o servidor reserva precisa ser feita manualmente.
- A internet é apenas simulada, por um roteador e um servidor.
- O ASA do Packet Tracer não tem todos os comandos de um equipamento real.

## Próximos passos
- Acrescentar um segundo switch de camada 3, com HSRP, para assumir caso o primeiro pare de funcionar.
- Implementar novos serviços: FTP, e-mail, NTP, Syslog, HTTPS e mais páginas.
- Reforçar a segurança dos equipamentos: senhas de administração, portas sem uso desligadas e VLANs permitidas nos trunks.
- Dar redundância ao firewall.

## O que aprendi
- Entendi melhor a segmentação de redes, configurando VLANs, endereços IP, gateways e Wi-Fi.
- Aprendi um pouco sobre DHCP, DNS e conexões TCP.
- Simulei testes de conectividade com ICMP (ping) e me acostumei a verificar, a cada configuração, se tudo funcionava como deveria.
- Percebi que um simples erro de digitação pode interromper uma conexão importante.
- Comecei a pensar em possíveis falhas, tanto de segurança quanto de disponibilidade dos serviços.

## Futuro do projeto
Quero ampliar a rede, simulando uma prefeitura maior, com mais dispositivos e serviços.

Sugestões, críticas e novos conhecimentos são muito bem-vindos!
