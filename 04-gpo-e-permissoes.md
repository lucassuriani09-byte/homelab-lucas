# 04 — GPO e permissões de pasta

[← Voltar ao README](../README.md)

## GPO: bloquear o Painel de Controle do Financeiro

| Item | Valor |
|---|---|
| GPO | `GPO-Financeiro-BloquearPainel` |
| Ligada em | OU `Financeiro` |
| Configuração | `User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings = Enabled` |

### Passos
1. `Group Policy Management → Financeiro → Create a GPO in this domain, and Link it here`
2. Edição da política acima
3. No cliente: `gpupdate /force`, logoff e login como `LAB\maria.silva`
4. Painel de Controle e Configurações **bloqueados** ✅
5. `gpresult /r` confirma a GPO em *Applied Group Policy Objects*

> Configuração de **usuário** vale para o usuário onde quer que ele logue; configuração de **computador** vale para a máquina, seja quem for o usuário.

## Pasta compartilhada só para o Financeiro

### Princípio
A **OU organiza e recebe GPO**; quem dá **permissão** é o **grupo de segurança**. A permissão vai para o grupo, nunca para cada pessoa — quando entra alguém novo, basta incluí-lo no grupo.

### Configuração
1. Grupo `GRP-Financeiro` (Global / Security) com `maria.silva` como membro
2. Pasta `C:\Compartilhamentos\Financeiro`
3. **Compartilhamento** (`Advanced Sharing`): `Everyone` com controle total — o controle real fica no NTFS
4. **NTFS** (`Security → Advanced`):
   - Herança desativada (convertendo as permissões herdadas em explícitas)
   - Removido o grupo `Users`
   - Mantidos `Administrators` e `SYSTEM`
   - `GRP-Financeiro` com **Modify**

> Compartilhamento e NTFS são duas camadas: quando diferem, vale a **mais restritiva**. Também é válido restringir o compartilhamento ao próprio grupo (segurança em camadas), ao custo de manter dois lugares.

### Testes
| Teste | Resultado |
|---|---|
| Maria acessa `\\192.168.10.10\Financeiro` | ✅ Abre |
| Maria acessa `\\SRV-DC01\Financeiro` logo após ser incluída no grupo | ❌ Acesso negado — token antigo ([ver troubleshooting](06-troubleshooting.md#pasta-abre-pelo-ip-mas-nega-pelo-nome)) |
| Maria acessa pelo nome após novo login | ✅ Abre |
| Usuário fora do grupo (`joao.souza`) | ⏳ Teste negativo pendente |

![Pasta acessada pela Maria](../img/06-pasta-financeiro.png)
