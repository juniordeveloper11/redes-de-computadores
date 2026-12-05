# Laboratório 01 — Diagnóstico básico de rede no Linux

**Objetivo:** observar as informações de rede do próprio computador usando comandos nativos do Linux.

**Ambiente:** Ubuntu MATE ou outra distribuição Linux.

## Etapa 1 — Identificar as interfaces

```bash
ip -br addr
```

Anote o nome da interface ativa e o endereço IPv4 apresentado.

## Etapa 2 — Consultar o gateway

```bash
ip route
```

Identifique a linha iniciada por `default`.

## Etapa 3 — Testar conectividade por IP

```bash
ping -c 4 1.1.1.1
```

Observe se houve respostas.

## Etapa 4 — Testar resolução DNS

```bash
getent hosts example.com
```

Observe se o nome foi associado a um endereço IP.

## Etapa 5 — Observar portas em escuta

```bash
ss -tuln
```

Observe quais portas aparecem e em quais endereços locais estão associadas.

## Registro dos resultados

Preencha com os dados encontrados no seu computador:

- Interface de rede:
- Endereço IPv4:
- Gateway padrão:
- Teste de conectividade:
- Resultado da consulta DNS:
- Portas em escuta:

## Conclusão

Escreva o que aprendeu e quais comandos foram mais úteis.

**Nota de segurança:** este laboratório é somente de observação do próprio computador. Não faça testes em redes ou dispositivos de terceiros sem autorização.
