# 06 — Troubleshooting

[← Voltar ao README](../README.md)

Problemas reais que apareceram no laboratório, como diagnostiquei e como resolvi.

---

## Placa de rede "Media disconnected"
**Sintoma:** `ipconfig` no servidor mostrava *Media disconnected*.
**Causa:** a placa da VM não estava ligada a nenhum switch virtual (equivalente a um cabo desconectado).
**Solução:** criar o switch interno `LAB-INTERNO` e selecioná-lo no adaptador da VM. Em seguida a placa recebeu um `169.254.x.x` (APIPA — sem DHCP na rede), substituído depois pelo IP fixo.

---

## Windows 10 Home não entra no domínio
**Sintoma:** opção *Domínio* desabilitada em *Alterações de Nome/Domínio do Computador*.
**Diagnóstico:** a própria janela informava que a edição não permite ingressar em domínio; `winver` confirmou Windows 10 Home. Não era falta de internet.
**Solução:** nova VM com edição que ingressa em domínio (Pro/Enterprise).

![Windows Home sem opção de domínio](../img/09-windows-home-dominio.png)

---

## Usuário de domínio barrado na sessão avançada do Hyper-V
**Sintoma:** mensagem sobre direito de *entrar por meio dos Serviços de Área de Trabalho Remota* ao logar como `LAB\maria.silva`.
**Causa:** a **sessão avançada** do Hyper-V usa RDP por baixo; usuário comum não está no grupo local *Remote Desktop Users*.
**Solução:** usar a sessão básica (`Exibir → desmarcar Sessão avançada`) ou adicionar o usuário ao grupo:
```
net localgroup "Usuários da Área de Trabalho Remota" "LAB\maria.silva" /add
```
O fato de o erro aparecer **depois** da senha mostrou que a autenticação no domínio estava funcionando.

![Erro de RDP](../img/07-erro-rdp.jpg)

---

## Pasta abre pelo IP, mas nega pelo nome
**Sintoma:** `\\192.168.10.10\Financeiro` abria, `\\SRV-DC01\Financeiro` dava acesso negado — para a mesma usuária.
**Causa:** a Maria foi incluída no `GRP-Financeiro` com a sessão já aberta. Pelo **nome**, o acesso usa **Kerberos**, com o ticket emitido no login (lista de grupos antiga). Pelo **IP**, a autenticação cai para **NTLM**, que consultou o AD na hora.
**O que não resolveu:** `gpupdate /force` — ele atualiza políticas, não o token de grupos.
**Solução:** novo login (o reinício também resolveu). Verificação: `whoami /groups` deve listar `LAB\GRP-Financeiro`.

![Acesso negado pelo nome](../img/08-acesso-negado-token.png)

---

## `nslookup` com timeout, mas resolvendo o domínio
**Sintoma:** *DNS request timed out* e *Servidor: UnKnown*, seguido da resposta correta `lab.local → 192.168.10.10`.
**Causa:** o `nslookup` tenta primeiro descobrir o nome do servidor DNS pelo IP (consulta reversa), e não havia **zona de pesquisa reversa**.
**Solução (opcional):** `DNS → Reverse Lookup Zones → New Zone`, rede `192.168.10`.

---

## Kernel panic na instalação do Ubuntu
**Sintoma:** `KERNEL PANIC! ... Attempted to kill init! exitcode=0x0000000b`.
**Pista:** o Hyper-V mostrava apenas ~1,4 GB atribuídos, embora a ideia fosse 4 GB → **memória dinâmica** ligada.
**Causa:** o instalador carrega boa parte de si na RAM; com memória dinâmica começando baixa, faltou memória.
**Solução:** RAM fixa de 4 GB e memória dinâmica desmarcada. Se persistisse, o próximo passo seria conferir o hash SHA256 do ISO (`Get-FileHash`).

![Kernel panic](../img/10-kernel-panic.png)

---

## Hyper-V Manager não conecta ao servidor local
**Sintoma:** *Erro durante a tentativa de conexão com o servidor... Verifique se o serviço Gerenciamento de Máquinas Virtuais está em execução*.
**Causa:** o serviço `vmms` caiu depois de uma VM travada (kernel panic) e de tentativas de desligá-la à força.
**Solução:** `Restart-Service vmms` (PowerShell como administrador). As VMs não são afetadas — só o serviço de gerenciamento.
**Lição:** desligar VM travada com o botão de *Desligar* forçado uma única vez e esperar; matar processo `vmwp.exe` só como último recurso.

---

## `netplan try`: "expected sequence"
**Sintoma:**
```
Error in network definition: expected sequence
        -192.168.10.20/42
```
**Causa:** dois erros na mesma linha — faltava espaço após o `-` (sem ele o YAML não entende como item de lista) e a máscara estava `/42` (o máximo em IPv4 é `/32`).
**Solução:** `- 192.168.10.20/24`.
**Lição:** ler a mensagem de erro — a seta `^` apontava exatamente o lugar.

![Erro do netplan](../img/11-netplan-erro.png)

---

## `ping`: Destination Host Unreachable
**Sintoma:** `From 192.168.10.20 ... Destination Host Unreachable` ao pingar o servidor.
**Causa:** o `SRV-DC01` estava desligado; a consulta **ARP** não teve resposta.
**Diferença importante:**
- *Destination Host Unreachable* → ninguém respondeu ao ARP (host desligado, IP errado ou outra sub-rede)
- Só *timeout*, sem resposta → o host existe, mas não responde ao ping (geralmente firewall)

O `From 192.168.10.20` ainda confirmou que o IP fixo do Linux estava aplicado.

![Ping unreachable](../img/12-ping-unreachable.png)
