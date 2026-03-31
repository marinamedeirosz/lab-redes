# lab DHCP com kathara

lab de redes usando kathara pra simular 3 LANs com roteamento e DHCP automático via dnsmasq

## topologia

![topologia](topologia.png)

- **lan esquerda** — `192.168.1.0/24` — R2 é o gateway (`.1`)
- **lan centro** — `192.168.2.0/24` — R1 é o gateway (`.1`)
- **lan direita** — `192.168.3.0/24` — R3 é o gateway (`.1`)
- **link R1↔R2** — `10.0.0.0/30`
- **link R1↔R3** — `10.0.0.4/30`

## como rodar

```bash
kathara lstart
```

pra parar:

```bash
kathara lclean
```

## DHCP

cada roteador roda dnsmasq servindo DHCP pra sua LAN local:

| roteador | LAN | range DHCP |
|----------|-----|------------|
| R1 | lan centro | 192.168.2.10 – 192.168.2.100 |
| R2 | lan esquerda | 192.168.1.10 – 192.168.1.100 |
| R3 | lan direita | 192.168.3.10 – 192.168.3.100 |

os PCs só fazem `dhclient eth0` e pegam IP automaticamente

## testes

### 1. verificar se os PCs pegaram IP

```bash
kathara exec pc0 -- ip addr show eth0
kathara exec pc4 -- ip addr show eth0
kathara exec pc2 -- ip addr show eth0
```

cada um deve ter um IP dentro do range da sua LAN

### 2. ping entre LANs

```bash
# lan esquerda → lan centro
kathara exec pc0 -- ping -c 2 192.168.2.1

# lan esquerda → lan direita
kathara exec pc0 -- ping -c 2 192.168.3.1

# lan centro → lan direita
kathara exec pc4 -- ping -c 2 192.168.3.1
```

todos devem funcionar com 0% de perda

### 3. verificar rotas nos roteadores

```bash
kathara exec r1 -- ip route
kathara exec r2 -- ip route
kathara exec r3 -- ip route
```