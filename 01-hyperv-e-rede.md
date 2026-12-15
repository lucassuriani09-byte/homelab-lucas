# 01 — Hyper-V e rede do laboratório

[← Voltar ao README](../README.md)

## Objetivo
Criar uma rede isolada onde as VMs conversam entre si, com endereçamento planejado como numa empresa pequena.

## Switch virtual
| Switch | Tipo | Uso |
|---|---|---|
| `LAB-INTERNO` | Interno | Rede do lab (`192.168.10.0/24`). Conversa entre VMs e host, **sem internet** e sem a faixa de IP mudar sozinha |
| `Default Switch` | Padrão do Hyper-V (NAT) | Só para VMs que precisam baixar pacotes (a VM Linux) |

Criado em **Gerenciador do Hyper-V → Gerenciador de Comutador Virtual → Interno**.

> Por que não usar só o Default Switch? A faixa de IP dele muda de tempos em tempos, e um controlador de domínio precisa de IP fixo e previsível.

## Plano de endereçamento
| Faixa | Uso |
|---|---|
| `192.168.10.1` | Reservado para um futuro roteador/gateway |
| `192.168.10.2` – `.99` | IPs fixos (servidores) |
| `192.168.10.10` | `SRV-DC01` |
| `192.168.10.20` | `srv-zabbix` |
| `192.168.10.100` – `.200` | Escopo do DHCP (clientes) |

Máscara `255.255.255.0` (`/24`): os três primeiros octetos identificam a rede, o último identifica o host.

## Configuração do IP fixo do servidor
`ncpa.cpl` → Ethernet → Propriedades → IPv4:

| Campo | Valor | Motivo |
|---|---|---|
| IP | `192.168.10.10` | Servidor precisa de endereço que não muda |
| Máscara | `255.255.255.0` | Rede `/24` |
| Gateway | *(vazio)* | Rede isolada, sem saída |
| DNS preferencial | `192.168.10.10` | O próprio servidor será o DNS do domínio |

![IP fixo do servidor](../img/02-ip-fixo-servidor.png)

## Checkpoints
Antes de cada etapa grande (AD, DHCP, GPO) foi criado um **ponto de verificação** (`Ação → Ponto de verificação`), permitindo voltar ao estado anterior em segundos.

## Conceitos praticados
- **Gateway** é a "perna" do roteador dentro da rede do host — sempre um IP da mesma sub-rede da máquina.
- **Roteamento** encaminha pacotes entre sub-redes sem alterar os IPs; **NAT** troca IP privado por público na saída para a internet.
- O roteador decide o caminho pela **tabela de rotas**; dentro da rede final, o **ARP** descobre qual máquina tem o IP de destino.
