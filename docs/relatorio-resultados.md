# Relatório de testes SMB

**Responsável:** Mayke Giraldi  
**Data:** 10/12/2026  
**Virtualização:** Oracle VirtualBox  
**Máquina de auditoria:** Kali Linux  
**Máquina avaliada:** Metasploitable 2  
**Rede:** Interna do VirtualBox (`LAB-CYBER`)  
**IP do Kali:** 192.168.77.10  
**IP do Metasploitable:** 192.168.77.20

## Reconhecimento

Comando utilizado:

```bash
nmap -sV -p 139,445 192.168.77.20
```

O Nmap encontrou as duas portas abertas:

| Porta | Estado | Serviço |
|---|---|---|
| TCP 139 | open | NetBIOS-SSN / Samba |
| TCP 445 | open | Samba |

O resultado identificou o serviço como `Samba smbd 3.X - 4.X` e o workgroup como `WORKGROUP`. A versão exata não foi identificada.

## Enumeração de usuários

Foi executado `enum4linux -U`. O servidor aceitou a sessão sem usuário e senha e retornou 35 nomes de contas, entre eles `games`, `nobody`, `bind`, `proxy`, `syslog`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service` e `ftp`.

A saída também informou o workgroup `WORKGROUP` e o SID `(NULL SID)`.

## Enumeração de compartilhamentos

Foram usados `enum4linux -S` e `smbclient -L //192.168.77.20 -N`.

| Compartilhamento | Tipo | Resultado sem autenticação |
|---|---|---|
| `print$` | Disk | Mapeamento negado |
| `tmp` | Disk | Mapeamento e listagem permitidos |
| `opt` | Disk | Mapeamento negado |
| `IPC$` | IPC | Serviço IPC anunciado |
| `ADMIN$` | IPC | Mapeamento negado |

A listagem de `tmp` mostrou `.ICE-unix`, `4512.jsvc_up`, `.X11-unix` e `.X0-lock`, além de `.` e `..`. Os arquivos não foram abertos. A permissão de escrita não foi testada.

## Autenticação da conta de laboratório

Foi criada no Metasploitable 2 a conta `labuser` e cadastrada no Samba. No Kali, o comando abaixo foi executado:

```bash
smbclient -L //192.168.77.20 -U labuser
```

A autenticação foi aceita e o servidor listou o compartilhamento pessoal `labuser`. Uma consulta a esse compartilhamento também listou `.profile`, `.bashrc` e `.bash_logout`. Os conteúdos não foram abertos nem modificados.

## Teste com Medusa

O Medusa v2.3 foi executado contra a conta `labuser`, usando o módulo `smbnt` e três candidatos de senha. A ferramenta retornou `ACCOUNT FOUND` e `SUCCESS`, indicando que um dos candidatos foi aceito.

A saída do módulo também apresentou `SUCCESS (ADMIN$ - Access Allowed)`. O arquivo de log local não foi incluído no repositório porque contém a senha encontrada.

### Verificação do ADMIN$

Depois do resultado do Medusa, foi feita uma tentativa de listar o compartilhamento `ADMIN$`:

```bash
smbclient //192.168.77.20/ADMIN$ -U labuser -c 'ls'
```

O servidor retornou `NT_STATUS_NETWORK_ACCESS_DENIED listing \\*`. Portanto, a indicação do Medusa de acesso permitido ao `ADMIN$` não foi confirmada pela tentativa direta com smbclient. O relatório não considera o acesso administrativo comprovado.

## Análise

Os testes mostraram que o servidor permite enumeração anônima de contas e listagem do compartilhamento `tmp`. Também foi possível autenticar a conta de laboratório com uma senha presente na pequena lista de candidatos usada no teste.

Esses resultados demonstram o risco de manter enumeração anônima habilitada e aceitar senhas previsíveis. Não foi confirmado acesso ao conteúdo do compartilhamento `ADMIN$`.

## Recomendações

- Desabilitar sessões anônimas e enumeração de contas quando não forem necessárias.
- Limitar o acesso SMB às máquinas que precisam do serviço.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Utilizar senhas longas e exclusivas.
- Monitorar falhas repetidas de autenticação.
- Atualizar o Samba e desabilitar SMBv1 quando possível.

## Limitações

A versão exata do Samba não foi identificada. A permissão de escrita no compartilhamento `tmp` não foi testada. A tentativa direta de listar `ADMIN$` foi negada, apesar da mensagem apresentada pelo Medusa. O cenário foi limitado a SMB; FTP e DVWA não foram testados.
