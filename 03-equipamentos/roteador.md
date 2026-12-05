# Roteador

O roteador encaminha pacotes entre redes diferentes. Em uma residência, normalmente conecta a rede local à internet.

## Funções comuns

- Encaminhar tráfego entre redes.
- Manter uma tabela de rotas.
- Atuar como gateway da rede local.
- Em equipamentos domésticos, pode oferecer Wi-Fi, DHCP e outras funções.

## Consultar a rota padrão no Linux

```bash
ip route
```

Procure uma linha iniciada por `default`. Ela normalmente indica a rota padrão e o gateway utilizado pelo sistema.
