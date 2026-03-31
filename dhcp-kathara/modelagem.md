# documento de modelagem — lab DHCP com kathara

## 1. descrição do cenário

simulação de uma rede com 3 sub-redes (LANs) interligadas por 3 roteadores, onde cada roteador atua como servidor DHCP da sua LAN local usando dnsmasq. os PCs obtêm seus IPs automaticamente via DHCP.

## 2. topologia

![topologia](topologia.png)

a rede é composta por:
- 3 roteadores (R1, R2, R3)
- 6 PCs (PC0–PC5), 2 por LAN
- 5 domínios de colisão (3 LANs + 2 links ponto-a-ponto)

## 3. endereçamento IP

### 3.1 sub-redes

| sub-rede | rede | máscara | gateway | uso |
|----------|------|---------|---------|-----|
| lan esquerda | 192.168.1.0/24 | 255.255.255.0 | 192.168.1.1 (R2) | PC0, PC1 |
| lan centro | 192.168.2.0/24 | 255.255.255.0 | 192.168.2.1 (R1) | PC4, PC5 |
| lan direita | 192.168.3.0/24 | 255.255.255.0 | 192.168.3.1 (R3) | PC2, PC3 |
| link R1-R2 | 10.0.0.0/30 | 255.255.255.252 | — | ponto-a-ponto |
| link R1-R3 | 10.0.0.4/30 | 255.255.255.252 | — | ponto-a-ponto |

### 3.2 interfaces dos roteadores

| roteador | interface | endereço IP | rede conectada |
|----------|-----------|-------------|----------------|
| R1 | eth0 | 10.0.0.1/30 | link R1-R2 |
| R1 | eth1 | 192.168.2.1/24 | lan centro |
| R1 | eth2 | 10.0.0.5/30 | link R1-R3 |
| R2 | eth0 | 192.168.1.1/24 | lan esquerda |
| R2 | eth1 | 10.0.0.2/30 | link R1-R2 |
| R3 | eth0 | 192.168.3.1/24 | lan direita |
| R3 | eth1 | 10.0.0.6/30 | link R1-R3 |

### 3.3 PCs (DHCP)

| PC | LAN | range DHCP | gateway |
|----|-----|------------|---------|
| PC0 | lan esquerda | 192.168.1.10 – 100 | 192.168.1.1 |
| PC1 | lan esquerda | 192.168.1.10 – 100 | 192.168.1.1 |
| PC4 | lan centro | 192.168.2.10 – 100 | 192.168.2.1 |
| PC5 | lan centro | 192.168.2.10 – 100 | 192.168.2.1 |
| PC2 | lan direita | 192.168.3.10 – 100 | 192.168.3.1 |
| PC3 | lan direita | 192.168.3.10 – 100 | 192.168.3.1 |

## 4. configuração DHCP

cada roteador roda dnsmasq servindo DHCP pra sua LAN:

| roteador | interface | range | lease | gateway | DNS |
|----------|-----------|-------|-------|---------|-----|
| R1 | eth1 | .10 – .100 | 12h | 192.168.2.1 | 8.8.8.8 |
| R2 | eth0 | .10 – .100 | 12h | 192.168.1.1 | 8.8.8.8 |
| R3 | eth0 | .10 – .100 | 12h | 192.168.3.1 | 8.8.8.8 |

## 5. tabela de roteamento

### R1 (central)

| destino | via | interface |
|---------|-----|-----------|
| 192.168.2.0/24 | diretamente conectado | eth1 |
| 10.0.0.0/30 | diretamente conectado | eth0 |
| 10.0.0.4/30 | diretamente conectado | eth2 |
| 192.168.1.0/24 | 10.0.0.2 | eth0 |
| 192.168.3.0/24 | 10.0.0.6 | eth2 |

### R2

| destino | via | interface |
|---------|-----|-----------|
| 192.168.1.0/24 | diretamente conectado | eth0 |
| 10.0.0.0/30 | diretamente conectado | eth1 |
| 192.168.2.0/24 | 10.0.0.1 | eth1 |
| 192.168.3.0/24 | 10.0.0.1 | eth1 |
| 10.0.0.4/30 | 10.0.0.1 | eth1 |

### R3

| destino | via | interface |
|---------|-----|-----------|
| 192.168.3.0/24 | diretamente conectado | eth0 |
| 10.0.0.4/30 | diretamente conectado | eth1 |
| 192.168.1.0/24 | 10.0.0.5 | eth1 |
| 192.168.2.0/24 | 10.0.0.5 | eth1 |
| 10.0.0.0/30 | 10.0.0.5 | eth1 |

## 6. plano de testes

### teste 1 — DHCP funciona

| comando | resultado esperado |
|---------|--------------------|
| `kathara exec pc0 -- ip addr show eth0` | IP em 192.168.1.10–100 |
| `kathara exec pc4 -- ip addr show eth0` | IP em 192.168.2.10–100 |
| `kathara exec pc2 -- ip addr show eth0` | IP em 192.168.3.10–100 |

### teste 2 — ping no gateway

| origem | comando | esperado |
|--------|---------|----------|
| PC0 | `ping -c 2 192.168.1.1` | 0% perda |
| PC4 | `ping -c 2 192.168.2.1` | 0% perda |
| PC2 | `ping -c 2 192.168.3.1` | 0% perda |

### teste 3 — ping entre LANs

| origem | destino | comando | esperado |
|--------|---------|---------|----------|
| PC0 | lan centro | `ping -c 2 192.168.2.1` | 0% perda |
| PC0 | lan direita | `ping -c 2 192.168.3.1` | 0% perda |
| PC4 | lan direita | `ping -c 2 192.168.3.1` | 0% perda |

### teste 4 — rotas estáticas

| comando | verificar |
|---------|-----------|
| `kathara exec r1 -- ip route` | rotas pra 192.168.1.0/24 e 192.168.3.0/24 |
| `kathara exec r2 -- ip route` | rotas pra 192.168.2.0/24 e 192.168.3.0/24 |
| `kathara exec r3 -- ip route` | rotas pra 192.168.1.0/24 e 192.168.2.0/24 |
