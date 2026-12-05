# DNS

DNS significa Domain Name System. Ele permite localizar serviços usando nomes, como `example.com`, em vez de memorizar endereços IP.

## Consulta no Linux

```bash
getent hosts example.com
```

Se o comando retornar um endereço, o sistema conseguiu resolver o nome.

## Diagnóstico

- Verifique se a conexão de rede está funcionando.
- Confira se o sistema recebeu um servidor DNS.
- Compare a resolução de nomes com a conectividade por endereço IP.

## Para revisar

Qual é a função do DNS em uma rede?
