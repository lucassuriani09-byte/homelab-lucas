# 🖥️ Homelab de Infraestrutura — Windows Server, Active Directory, Linux e Zabbix

Laboratório pessoal montado em **Hyper-V** para praticar, na mão, as tarefas do dia a dia de suporte N2, NOC e analista de infraestrutura: domínio Active Directory, DNS, DHCP, GPO, permissões de pasta, Linux e monitoramento.

Tudo aqui foi configurado por mim, testado e — sempre que possível — **quebrado de propósito para aprender a diagnosticar e consertar**. Os problemas reais que enfrentei estão documentados em [Troubleshooting](docs/06-troubleshooting.md).

---

## 🗺️ Topologia

```mermaid
flowchart LR
    subgraph HOST["PC físico (Hyper-V)"]
        subgraph LAB["Switch interno LAB-INTERNO — rede 192.168.10.0/24"]
            DC["SRV-DC01<br/>Windows Server 2022<br/>AD DS · DNS · DHCP<br/>192.168.10.10"]
            PC["PC-MARIA<br/>Windows 10 (cliente do domínio)<br/>IP via DHCP (.100–.200)"]
            ZBX["srv-zabbix<br/>Ubuntu Server 24.04<br/>192.168.10.20"]
        end
        DEF["Default Switch<br/>(NAT / internet)"]
    end
    DC --- PC
    DC --- ZBX
    ZBX -- "2ª placa de rede" --- DEF
    DEF --- NET((Internet))
```

| Máquina | Sistema | Função | IP |
|---|---|---|---|
| `SRV-DC01` | Windows Server 2022 Standard (Desktop Experience) | Controlador de domínio, DNS e DHCP | `192.168.10.10` (fixo) |
| `PC-MARIA` | Windows 10 (edição que ingressa em domínio) | Estação de trabalho do usuário | DHCP (`192.168.10.100` a `.200`) |
| `srv-zabbix` | Ubuntu Server 24.04 LTS | Servidor de monitoramento | `192.168.10.20` (fixo) + DHCP no Default Switch |

- **Domínio:** `lab.local` (NetBIOS: `LAB`)
- **Rede do lab:** `192.168.10.0/24`, isolada, sem gateway
- **Internet:** só a VM Linux tem, por uma segunda placa no Default Switch do Hyper-V

---

## ✅ O que foi implementado

### Virtualização e rede
- [x] VMs no Hyper-V (Geração 1 e 2), com **checkpoints** antes de cada mudança importante
- [x] Switch virtual **interno** dedicado ao lab (`LAB-INTERNO`)
- [x] Plano de endereçamento: IPs fixos para servidores (`.1`–`.99`) e faixa de DHCP para clientes (`.100`–`.200`)
- [x] VM com **duas placas de rede** (uma na rede do lab, outra com saída para a internet)

### Windows Server e Active Directory → [detalhes](docs/02-active-directory.md)
- [x] Windows Server 2022 com IP fixo e nome padronizado (`SRV-DC01`)
- [x] Instalação do **AD DS** e promoção a controlador de domínio (nova floresta `lab.local`)
- [x] **OU** `Financeiro`, usuário de domínio e estação ingressada no domínio
- [x] Login na estação com conta de domínio (`LAB\maria.silva`)

### DNS e DHCP → [detalhes](docs/03-dhcp-dns.md)
- [x] **DHCP** autorizado no AD, escopo `192.168.10.100–200` entregando DNS e sufixo de domínio
- [x] Validação do **DNS** integrado ao AD com `nslookup`
- [x] Teste de falha: DNS do cliente apontado para `8.8.8.8` → domínio deixa de ser encontrado → restaurado

### GPO e permissões → [detalhes](docs/04-gpo-e-permissoes.md)
- [x] **GPO** ligada à OU `Financeiro` bloqueando o Painel de Controle, validada com `gpresult /r`
- [x] **Grupo de segurança** `GRP-Financeiro` e pasta compartilhada `\\SRV-DC01\Financeiro`
- [x] Permissões em duas camadas (**compartilhamento + NTFS**), com herança desativada

### Linux → [detalhes](docs/05-linux-zabbix.md)
- [x] Instalação do Ubuntu Server com OpenSSH
- [x] IP fixo configurado via **netplan** (`netplan try` para aplicar com segurança)
- [x] Comunicação validada entre Linux e Windows Server (`ping`) e saída para a internet
- [ ] **Zabbix 7.0 LTS** (server + MySQL + frontend Apache) — *em andamento*
- [ ] Agente Zabbix no `SRV-DC01` e alertas — *próximo passo*

---

## 🔧 Problemas reais que resolvi

Resumo — o diagnóstico completo de cada um está em [docs/06-troubleshooting.md](docs/06-troubleshooting.md).

| Sintoma | Causa | Solução |
|---|---|---|
| `ipconfig` mostrando *Media disconnected* | Placa da VM sem switch virtual | Criar switch interno e conectar a VM |
| Opção "Domínio" desabilitada no Windows 10 | Edição **Home** não ingressa em domínio | Reinstalar com edição Pro/Enterprise |
| Usuário de domínio barrado ao logar pela sessão avançada do Hyper-V | Sessão avançada usa **RDP**; usuário fora do grupo *Remote Desktop Users* | Sessão básica ou adicionar ao grupo |
| Pasta abre pelo IP, mas dá **acesso negado** pelo nome | Usuário adicionado ao grupo com sessão aberta; o ticket **Kerberos** (usado no acesso por nome) ainda tinha a lista de grupos antiga | Logoff/login para gerar novo token |
| `nslookup` com *timeout* e servidor *UnKnown*, mas resolvendo o domínio | Sem **zona de pesquisa reversa** no DNS | Criar zona reversa (opcional em lab) |
| **Kernel panic** ao instalar o Ubuntu | Pouca RAM por causa da **memória dinâmica** do Hyper-V | RAM fixa de 4 GB, memória dinâmica desligada |
| Hyper-V Manager sem conectar ao host | Serviço `vmms` caiu após VM travada | `Restart-Service vmms` |
| `netplan try`: *expected sequence* | Erro de sintaxe YAML (faltava espaço após `-`) e máscara `/42` em vez de `/24` | Corrigir a linha para `- 192.168.10.20/24` |
| `ping`: *Destination Host Unreachable* | Destino desligado — nenhuma resposta ARP | Ligar o servidor e retestar |

---

## 📚 O que aprendi

- **Redes:** IP, máscara (`255.255.255.0` = `/24`), gateway, roteamento entre sub-redes, NAT, ARP e a diferença entre *host unreachable* e *timeout*
- **DNS no AD:** por que o cliente precisa apontar para o controlador de domínio — e que *"quando o domínio dá erro estranho, olhe o DNS primeiro"*
- **DHCP:** escopo, *lease*, opções (003 Router, 006 DNS, 015 Domain Name) e autorização no AD
- **GPO:** configuração de usuário × computador, ligação a OU, `gpupdate /force` e `gpresult /r`
- **Permissões:** compartilhamento × NTFS (vale a mais restritiva), herança, permissão sempre **por grupo**, nunca por pessoa
- **Kerberos × NTLM:** por que mudanças de grupo só valem após novo login
- **Linux:** `ip a`, `ping`, `sudo`, `nano`, `cat`, `systemctl`, netplan e leitura de mensagens de erro

---

## 🚀 Próximos passos

1. Concluir o Zabbix e monitorar o `SRV-DC01` (CPU, memória, disco, serviços do AD)
2. Criar alertas e testar parando um serviço de propósito
3. VM roteadora (gateway `192.168.10.1`) para dar internet a toda a rede do lab
4. Mais GPOs (mapeamento de unidade, bloqueio de USB, papel de parede)
5. Scripts em **PowerShell** para criar usuários em massa

---

## 📁 Estrutura do repositório

```
├── README.md
├── docs/
│   ├── 01-hyperv-e-rede.md
│   ├── 02-active-directory.md
│   ├── 03-dhcp-dns.md
│   ├── 04-gpo-e-permissoes.md
│   ├── 05-linux-zabbix.md
│   └── 06-troubleshooting.md
└── img/            # prints do laboratório
```

---

**Contato:** [LinkedIn](https://www.linkedin.com/in/SEU-PERFIL) · seu.email@exemplo.com
