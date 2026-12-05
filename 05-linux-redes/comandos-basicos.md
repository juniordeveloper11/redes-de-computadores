# Comandos básicos de rede no Linux

Anotações para diagnóstico inicial de rede no Ubuntu MATE e em outras distribuições Linux.

## 1. Ver interfaces e endereços IP

```bash
ip addr
ip -br addr
```

## 2. Consultar rotas e gateway

```bash
ip route
```

## 3. Testar conectividade

```bash
ping -c 4 1.1.1.1
ping -c 4 example.com
```

O primeiro teste verifica conectividade com um endereço IP. O segundo também depende da resolução DNS.

## 4. Ver portas e sockets

```bash
ss -tuln
ss -tun
```

- `-t`: TCP
- `-u`: UDP
- `-l`: sockets em escuta
- `-n`: mostra números sem tentar resolver nomes

## 5. Consultar informações de DNS

```bash
getent hosts example.com
```

## 6. Consultar o manual

```bash
man ip
man ss
man ping
```

Use esses comandos em seu próprio computador ou em ambientes autorizados.
