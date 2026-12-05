# TCP e UDP

TCP e UDP são protocolos da camada de transporte.

| Característica | TCP | UDP |
|---|---|---|
| Estabelece conexão | Sim | Não |
| Confirma recebimento | Sim | Não por padrão |
| Ordem dos dados | Controla a ordem | Não garante a ordem |
| Uso típico | Web, SSH, transferência de arquivos | DNS, chamadas e aplicações em tempo real |

## Ver conexões no Linux

```bash
ss -tun
```

Para mostrar sockets em escuta:

```bash
ss -tuln
```

As opções mostram informações diferentes. Consulte `man ss` para conhecer todos os parâmetros.
