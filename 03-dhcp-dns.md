# 03 — DHCP e DNS

[← Voltar ao README](../README.md)

## DHCP

### Instalação
1. `Add Roles and Features → DHCP Server`
2. `Complete DHCP configuration` → **autorização no AD** (impede que um DHCP não autorizado distribua IPs na rede do domínio)

### Escopo `LAB-REDE10`
| Configuração | Valor |
|---|---|
| Faixa | `192.168.10.100` – `192.168.10.200` |
| Máscara | `255.255.255.0` |
| Lease | 8 dias (padrão) |
| 003 Router | *não configurado* (rede sem gateway) |
| 006 DNS Servers | `192.168.10.10` |
| 015 DNS Domain Name | `lab.local` |

![Escopo DHCP](../img/04-dhcp-escopo.png)

### Validação
- No cliente: `ipconfig /all` → *DHCP Enabled: Yes*, IP dentro da faixa, DNS `192.168.10.10`
- No servidor: `DHCP → Scope → Address Leases` mostra a concessão do `PC-MARIA`

## DNS

Instalado junto com o AD. É o que permite às estações **encontrarem o controlador de domínio**.

### Validação
```
nslookup lab.local
```
![nslookup](../img/05-nslookup.png)

A resposta `lab.local → 192.168.10.10` confirma a resolução. O *timeout* e o servidor *UnKnown* no início vêm da falta de **zona de pesquisa reversa** (IP → nome), que o AD não cria sozinho — não afeta o funcionamento.

### Teste de falha proposital
1. DNS do `PC-MARIA` alterado manualmente para `8.8.8.8`
2. `ipconfig /flushdns` e `nslookup lab.local` → **falha**: um DNS público não conhece o domínio interno
3. Voltado para *Obter automaticamente*, `ipconfig /renew` → resolução normal de novo

**Conclusão:** em problemas de login ou GPO no domínio, a primeira verificação é se o cliente aponta para o DNS do controlador de domínio.
