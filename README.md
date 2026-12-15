# Rede de uma prefeitura com VLANs e ACLs (Cisco Packet Tracer)

Estudo de caso fictício, feito para praticar segmentação de redes, configuração de equipamentos, protocolos e entender como tudo isso funciona na prática.

## Problemas
- Com todos os setores na mesma rede, um malware em um único computador consegue alcançar os demais com facilidade.
- Com apenas um servidor, uma falha nele pode interromper os serviços da prefeitura.

## Soluções
- **Segmentação:** cada setor fica em sua própria VLAN, e as ACLs controlam quem acessa o quê, limitando a propagação de ameaças.
- **Servidor reserva:** um segundo servidor fica disponível para assumir os serviços caso o principal falhe.

## Topologia
- 1 switch de camada 3 (3560-24PS)
- 3 switches de acesso (2960), representando um por andar
- 2 servidores (principal e reserva)
- 1 access point, 12 PCs e 1 smartphone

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

## Funções implementadas até o momento
- VLANs por setor e roteamento entre elas
- DHCP no switch de camada 3
- DNS (`sistema.prefeitura.local`)
- Página da prefeitura (HTTP)
- ACLs de controle de acesso
- Wi-Fi público com WPA2-PSK
- Servidor reserva com troca manual

Outros serviços ainda serão implementados (veja os próximos passos).

| Servidor | IP | Função |
|---|---|---|
| Principal | 192.168.70.10 | Página da prefeitura (HTTP) |
| Reserva | 192.168.70.11 | Reserva do principal e DNS |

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

## Testes

| Origem | Destino | Resultado |
|---|---|---|
| Gabinete | Servidor principal | Responde |
| Gabinete | Finanças | Bloqueado |
| TI | Gabinete | Responde |
| Wi-Fi público | Servidor principal | Bloqueado |
| Gabinete | sistema.prefeitura.local | Página abre |

## Problemas que resolvi

### O nome do sistema não abria
O ping para o servidor DNS falhava porque o IP dele estava digitado como `198.162.70.11`. Corrigi para `192.168.70.11`.

![IP digitado errado](imagens/erro-ip.png)

![Ping sem resposta](imagens/erro-ping.png)

## Limitações
- A segmentação limita a propagação de malware, mas não a impede.
- Dentro da mesma VLAN os dispositivos continuam se comunicando.
- As ACLs não substituem um firewall: não acompanham as conexões, e respostas UDP dos setores para a TI são bloqueadas.
- Há um único switch de camada 3, que é um ponto único de falha.
- O DNS roda só no servidor reserva: se ele falhar, o nome deixa de funcionar.

### Limitações da ferramenta
- Não há SFTP, e o FTP não cria pastas separadas por usuário.
- A troca para o servidor reserva precisa ser feita manualmente.

## Próximos passos
- Acrescentar um segundo switch de camada 3, com HSRP, para assumir caso o primeiro pare de funcionar.
- Implementar novos serviços: FTP, e-mail, NTP, Syslog, HTTPS e mais páginas.
- Colocar um firewall na borda da rede.

## O que aprendi
- Entendi melhor a segmentação de redes, configurando VLANs, endereços IP, gateways e Wi-Fi.
- Aprendi um pouco sobre DHCP, DNS e conexões TCP.
- Simulei testes de conectividade com ICMP (ping) e me acostumei a verificar, a cada configuração, se tudo funcionava como deveria.
- Percebi que um simples erro de digitação pode interromper uma conexão importante.
- Comecei a pensar em possíveis falhas, tanto de segurança quanto de disponibilidade dos serviços.

## Futuro do projeto
Quero ampliar a rede, simulando uma prefeitura maior, com mais dispositivos e serviços.

Sugestões, críticas e novos conhecimentos são muito bem-vindos!
