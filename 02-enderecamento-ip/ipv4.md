# Endereçamento IPv4

O IPv4 identifica interfaces em uma rede usando um endereço de 32 bits, normalmente escrito em quatro números separados por pontos.

Exemplo: `192.168.1.10`

## Conceitos importantes

- **Endereço IP:** identifica uma interface na rede.
- **Rede:** indica a qual rede o endereço pertence.
- **Gateway:** caminho usado para alcançar outras redes.
- **DNS:** traduz nomes de domínio em endereços IP.

## Ver o endereço no Ubuntu

Execute:

```bash
ip -br addr
```

Para consultar as rotas:

```bash
ip route
```

## Atenção

Os endereços usados em redes privadas são diferentes dos endereços públicos usados para comunicação na internet.
