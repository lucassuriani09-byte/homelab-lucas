# 02 — Windows Server 2022 e Active Directory

[← Voltar ao README](../README.md)

## Objetivo
Criar um domínio com cadastro central de usuários e computadores, como numa empresa.

## 1. Preparação do servidor
- Instalação do **Windows Server 2022 Standard (Desktop Experience)**
- Renomeado para `SRV-DC01` **antes** de instalar o AD (trocar o nome de um controlador de domínio depois é bem mais trabalhoso)
- IP fixo `192.168.10.10` ([ver rede](01-hyperv-e-rede.md))

![Server Manager](../img/01-server-manager.png)

## 2. Instalação e promoção
1. `Manage → Add Roles and Features → Active Directory Domain Services`
2. `Promote this server to a domain controller`
3. **Add a new forest** → domínio raiz `lab.local`
4. Mantidos **DNS Server** e **Global Catalog**; senha de **DSRM** (modo de recuperação) definida e guardada
5. Aviso de delegação de DNS ignorado (esperado em domínio interno)
6. Após reiniciar, o login passou a ser `LAB\Administrator`

## 3. Estrutura do domínio
- **OU** `Financeiro` (com proteção contra exclusão acidental)
- Usuário **Maria Silva** (`maria.silva`) dentro da OU
- Computador `PC-MARIA` movido de `Computers` para a OU `Financeiro`

![OU Financeiro com usuário](../img/03-ad-ou-usuario.png)

> Os contêineres padrão `Users` e `Computers` **não recebem GPO**. Por isso usuários e máquinas foram movidos para uma OU.

## 4. Ingresso da estação no domínio
1. VM Windows 10 no switch `LAB-INTERNO`, recebendo IP pelo DHCP
2. `Propriedades do Sistema → Alterar → Membro de: Domínio → lab.local`
3. Reinício e login com `LAB\maria.silva`
4. Teste de conectividade: `ping` do servidor para a estação

> A primeira tentativa falhou porque a VM era **Windows 10 Home**, que não ingressa em domínio. Ver [troubleshooting](06-troubleshooting.md#windows-10-home-não-entra-no-domínio).

## Comandos úteis
| Comando | Para quê |
|---|---|
| `whoami` | Confirma se a sessão é de domínio (`lab\maria.silva`) ou local |
| `whoami /groups` | Lista os grupos do token da sessão |
| `ipconfig /all` | Mostra IP, DHCP e servidores DNS |
