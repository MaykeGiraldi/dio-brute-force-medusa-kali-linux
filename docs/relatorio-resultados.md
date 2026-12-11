# Relatório de resultados

> Relatório do laboratório SMB. Foram registrados somente resultados observados. Senhas e credenciais não são publicadas.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox, `LAB-CYBER`
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

Comando:

```bash
nmap -sV -p 139,445 192.168.77.20
```

Resultados observados:

| Porta | Estado | Serviço detectado |
|---|---|---|
| TCP 139 | open | NetBIOS-SSN / Samba smbd 3.X–4.X |
| TCP 445 | open | Samba smbd 3.X–4.X |

- **Workgroup:** WORKGROUP
- **MAC observado:** 08:00:27:39:AE:06 (adaptador virtual Oracle VirtualBox).

O Nmap identificou a faixa `Samba smbd 3.X - 4.X`; a versão exata não foi determinada.

## 3. Enumeração de usuários

Ferramenta: enum4linux v0.9.1, opção `-U`.

O servidor informou:

```text
Server 192.168.77.20 allows sessions using username '', password ''
```

A sessão anônima foi aceita e a enumeração retornou **35 nomes de contas**, incluindo `games`, `nobody`, `bind`, `proxy`, `syslog`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros.

O workgroup retornado foi `WORKGROUP` e o SID informado foi `(NULL SID)`.

**Interpretação:** foi possível enumerar nomes de contas sem autenticação. Isso não prova que todas essas contas estejam habilitadas para autenticação SMB.

## 4. Enumeração de compartilhamentos

Ferramentas: enum4linux v0.9.1, opção `-S`, e smbclient com acesso anônimo.

| Compartilhamento | Tipo | Resultado observado sem autenticação |
|---|---|---|
| `print$` | Disk | Mapeamento negado pelo enum4linux |
| `tmp` | Disk | Mapeamento e listagem permitidos |
| `opt` | Disk | Mapeamento negado pelo enum4linux |
| `IPC$` | IPC | Serviço IPC anunciado |
| `ADMIN$` | IPC | Mapeamento negado pelo enum4linux |

O enum4linux apresentou para `tmp`:

```text
//192.168.77.20/tmp     Mapping: OK Listing: OK Writing: N/A
```

Uma listagem anônima de `tmp` mostrou as entradas `.ICE-unix`, `4512.jsvc_up`, `.X11-unix` e `.X0-lock`, além de `.` e `..`. Foram observados apenas nomes e metadados; os conteúdos não foram abertos. A permissão de escrita não foi determinada.

O smbclient informou `Anonymous login successful` e apresentou a mesma lista de compartilhamentos.

## 5. Validação de autenticação com conta controlada

Foi criada no Metasploitable 2 uma conta de laboratório chamada `labuser`, cadastrada e habilitada no Samba. No Kali, o comando:

```bash
smbclient -L //192.168.77.20 -U labuser
```

foi concluído com autenticação bem-sucedida e listou o compartilhamento pessoal:

```text
labuser    Disk    Home Directories
```

O acesso autenticado ao compartilhamento pessoal também listou `.profile`, `.bashrc` e `.bash_logout`. Os conteúdos não foram abertos nem modificados. A permissão de escrita não foi testada.

## 6. Auditoria com Medusa

- **Ferramenta:** Medusa v2.3.
- **Módulo:** `smbnt`.
- **Alvo:** 192.168.77.20.
- **Conta avaliada:** `labuser`.
- **Wordlist:** três candidatos testados para uma única conta.
- **Resultado:** o Medusa exibiu `ACCOUNT FOUND` e `SUCCESS`; uma das senhas candidatas foi aceita.
- **Mensagem do módulo:** `SUCCESS (ADMIN$ - Access Allowed)`.
- **Senha:** omitida desta documentação pública.
- **Log local:** `/tmp/medusa-smb-lab.log`; não publicar sem sanitização, pois contém a credencial em texto aberto.

### Validação direta do compartilhamento ADMIN$

Depois do resultado do Medusa, foi executado:

```bash
smbclient //192.168.77.20/ADMIN$ -U labuser -c 'ls'
```

O servidor respondeu:

```text
NT_STATUS_NETWORK_ACCESS_DENIED listing \\*
```

**Interpretação:** existe uma divergência entre a classificação do módulo Medusa e a tentativa direta de listar o conteúdo de `ADMIN$`. O Medusa reportou `Access Allowed`, mas o smbclient não conseguiu listar o compartilhamento. Portanto, o acesso administrativo ao conteúdo de `ADMIN$` **não foi confirmado de forma independente**. O que foi confirmado é a credencial SMB válida de `labuser` e o acesso ao compartilhamento pessoal dessa conta.

A documentação do módulo SMBNT explica que ele usa a resposta associada ao compartilhamento administrativo `ADMIN$` para classificar o nível de acesso. Neste laboratório, a validação direta deve ser mantida no relatório como resultado distinto e divergente, sem afirmar privilégio administrativo confirmado.

## 7. Análise de risco

Os testes confirmaram:

1. As portas TCP 139 e 445 estão abertas e oferecem o serviço Samba.
2. Uma sessão anônima permitiu enumerar nomes de contas.
3. Uma sessão anônima permitiu mapear e listar o compartilhamento `tmp`.
4. O Medusa encontrou uma senha candidata válida para a conta controlada `labuser`.
5. A listagem direta de `ADMIN$` com essa conta foi negada, apesar da classificação `Access Allowed` apresentada pelo Medusa.

A enumeração anônima e a listagem de `tmp` expõem informações sem autenticação. A descoberta da senha de teste demonstra o risco de credenciais previsíveis. Não foi demonstrado acesso administrativo efetivo ao conteúdo de `ADMIN$`.

## 8. Recomendações

- Desabilitar Null Sessions e enumeração anônima quando não forem necessárias.
- Restringir SMB por firewall às redes e máquinas que realmente precisam do serviço.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Restringir leitura e escrita de compartilhamentos conforme o princípio do menor privilégio.
- Usar senhas fortes e exclusivas, políticas de autenticação e MFA quando suportado.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando a compatibilidade permitir e manter o Samba atualizado.
- Garantir que contas comuns não tenham permissões administrativas sem necessidade.

## 9. Limitações e evidências

- A versão exata do Kali e a versão exata do Samba não foram determinadas.
- A permissão de escrita no compartilhamento `tmp` não foi testada.
- O acesso administrativo ao conteúdo de `ADMIN$` não foi confirmado por listagem direta.
- Capturas de tela ainda não foram adicionadas ao repositório. A orientação da DIO indica que essa parte é opcional.
- O log local do Medusa não deve ser publicado sem remoção da senha.

## 10. Conclusão

O laboratório confirmou exposição SMB, enumeração anônima de usuários, listagem anônima do compartilhamento `tmp`, autenticação válida para a conta controlada `labuser` e descoberta de uma senha candidata por meio do Medusa. O acesso ao compartilhamento pessoal `labuser` foi validado. O Medusa reportou `ADMIN$ - Access Allowed`, mas a tentativa direta do smbclient para listar `ADMIN$` recebeu `NT_STATUS_NETWORK_ACCESS_DENIED`; por isso, não afirmamos que o acesso administrativo foi confirmado.

O escopo deste projeto foi concentrado no cenário SMB com Kali Linux, Medusa e Metasploitable 2. O desafio da DIO permite adaptar os cenários propostos, desde que os testes, resultados, limitações e medidas de prevenção sejam documentados.
