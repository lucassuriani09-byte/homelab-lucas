# 05 — Linux (Ubuntu Server) e Zabbix

[← Voltar ao README](../README.md)

## VM `srv-zabbix`
| Item | Valor |
|---|---|
| Sistema | Ubuntu Server 24.04 LTS (versão com suporte garantido do Zabbix 7.0) |
| Memória | 4 GB **fixos** (memória dinâmica desligada — ver [kernel panic](06-troubleshooting.md#kernel-panic-na-instalação-do-ubuntu)) |
| CPU | 2 vCPUs |
| Placa 1 | `Default Switch` → DHCP, saída para a internet |
| Placa 2 | `LAB-INTERNO` → IP fixo `192.168.10.20/24` |
| Acesso remoto | OpenSSH Server |

## IP fixo com netplan
No Ubuntu a rede é configurada em arquivos YAML em `/etc/netplan/`.

```bash
ls /etc/netplan/                                   # descobrir o arquivo
cat /etc/netplan/00-installer-config.yaml          # ver a config atual
sudo cp /etc/netplan/00-installer-config.yaml /root/00-installer-config.yaml.bak   # backup fora da pasta
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    eth0:            # Default Switch
      dhcp4: true
    eth1:            # LAB-INTERNO
      dhcp4: false
      addresses:
        - 192.168.10.20/24
```

```bash
sudo netplan try     # aplica e desfaz sozinho em 120 s se não for confirmado
ip a                 # confere o IP
```

> O backup fica fora de `/etc/netplan/` porque o netplan lê **todos** os `.yaml` da pasta.

## Validação
| Teste | Resultado |
|---|---|
| `ping -c 4 8.8.8.8` | ✅ 0% de perda (saída pela placa do Default Switch) |
| `ping -c 4 192.168.10.10` com o servidor desligado | ❌ *Destination Host Unreachable* (esperado) |
| `ping -c 4 192.168.10.10` com o servidor ligado | ✅ Resposta |

![Ping para a internet](../img/13-ping-internet-linux.png)

## Zabbix 7.0 LTS — em andamento
Arquitetura escolhida: **Zabbix Server + MySQL + frontend PHP no Apache + agente**.

| Peça | Papel |
|---|---|
| Zabbix Server | Coleta as métricas e dispara alertas |
| MySQL | Guarda o histórico das métricas |
| Frontend (Apache + PHP) | Painel web com gráficos |
| Agente | Instalado em cada host monitorado, responde ao server |

Etapas: repositório oficial do Zabbix → pacotes → banco `zabbix` com usuário dedicado → importação do schema → `DBPassword` em `/etc/zabbix/zabbix_server.conf` → `systemctl enable --now` dos serviços → assistente web em `http://<ip>/zabbix`.

**Próximo:** agente Zabbix no `SRV-DC01`, painel com CPU/memória/disco e alerta disparado ao parar um serviço de propósito.

## Comandos Linux praticados
| Comando | Para quê |
|---|---|
| `ip a` | Placas de rede e IPs (equivalente ao `ipconfig`) |
| `ping -c 4 <ip>` | Teste de conectividade com 4 pacotes |
| `sudo` | Executar como administrador |
| `nano` / `cat` | Editar / exibir arquivos |
| `systemctl status/restart/enable` | Gerenciar serviços |
| `apt update` / `apt install` | Atualizar a lista de pacotes / instalar |
