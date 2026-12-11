# Relatório de resultados

> Relatório incremental do laboratório. Apenas resultados observados foram registrados. As etapas ainda não executadas permanecem como pendentes.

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

Comando executado no Kali:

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

A detecção de versão do Nmap apresentou a faixa `Samba smbd 3.X - 4.X`. A versão exata não foi determinada.

## 3. Enumeração de usuários

Ferramenta: enum4linux v0.9.1, opção `-U`.

O servidor informou:

```text
Server 192.168.77.20 allows sessions using username '', password ''
```

A sessão anônima foi aceita e a enumeração retornou **35 nomes de contas**, incluindo `games`, `nobody`, `bind`, `proxy`, `syslog`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros.

O workgroup retornado foi `WORKGROUP` e o SID informado foi `(NULL SID)`.

**Interpretação:** a enumeração de nomes de contas foi possível sem autenticação. Isso não prova que todas essas contas estejam habilitadas para autenticação SMB.

## 4. Enumeração de compartilhamentos

Ferramentas: enum4linux v0.9.1, opção `-S`, e smbclient com acesso anônimo.

Compartilhamentos listados:

| Nome | Tipo | Resultado observado sem autenticação |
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

Uma listagem anônima de `tmp` mostrou as entradas `.ICE-unix`, `4512.jsvc_up`, `.X11-unix` e `.X0-lock`, além de `.` e `..`. Foram observados apenas nomes e metadados; o conteúdo desses itens não foi aberto. A permissão de escrita não foi determinada.

O smbclient informou `Anonymous login successful` e apresentou a mesma lista de compartilhamentos.

## 5. Validação de autenticação com conta controlada

Foi criada no Metasploitable 2 uma conta de laboratório chamada `labuser`, cadastrada e habilitada no Samba. A autenticação foi validada no Kali com:

```bash
smbclient -L //192.168.77.20 -U labuser
```

Resultado observado: a autenticação foi aceita e o servidor listou, entre outros, o compartilhamento:

```text
labuser    Disk    Home Directories
```

**Interpretação:** foi confirmada uma autenticação SMB válida para a conta controlada `labuser`. A autenticação de `labuser` também permitiu listar seu compartilhamento pessoal e visualizar os nomes dos arquivos padrão `.profile`, `.bashrc` e `.bash_logout`. Os conteúdos não foram abertos nem alterados. A permissão de escrita não foi testada.

### Resultado da listagem autenticada

Após autenticar como `labuser`, o comando `smbclient //192.168.77.20/labuser -U labuser -c 'ls'` listou os itens `.profile`, `.bashrc` e `.bash_logout` no compartilhamento pessoal. Isso confirma autenticação SMB e permissão de listagem/leitura de diretório para essa conta. Os conteúdos dos arquivos não foram abertos nem modificados.

## 6. Auditoria com Medusa

- **Ferramenta:** Medusa v2.3.
- **Módulo:** `smbnt`.
- **Alvo:** 192.168.77.20.
- **Conta avaliada:** `labuser`.
- **Execução observada:** duas tentativas foram processadas, conforme duas linhas `ACCOUNT CHECK` exibidas no terminal.
- **Sucesso:** não confirmado na saída compartilhada; ela não contém uma linha `ACCOUNT FOUND ... [SUCCESS]`. O arquivo de saída `/tmp/medusa-smb-lab.log` ainda precisa ser inspecionado localmente.
- **Observação:** a saída do terminal exibiu os valores candidatos. O log bruto não deve ser publicado se contiver senhas.

## 7. Análise de risco preliminar

Os testes confirmaram três fatos distintos:

1. As portas TCP 139 e 445 estão abertas e oferecem o serviço Samba.
2. Uma sessão anônima permitiu enumerar nomes de contas e listar o compartilhamento `tmp`.
3. Uma autenticação SMB da conta de laboratório `labuser` foi aceita.

A exposição de nomes de contas e a listagem anônima de um compartilhamento podem revelar informações úteis para reconhecimento. A relevância dos arquivos depende do conteúdo e das permissões, que ainda não foram avaliados. A existência de uma conta de teste válida não demonstra, por si só, falha de senha no serviço: a senha foi definida deliberadamente para o exercício.

## 8. Recomendações

- Desabilitar Null Sessions e enumeração anônima quando não forem necessárias.
- Restringir SMB por firewall às redes e máquinas que realmente precisam do serviço.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Restringir leitura e escrita de compartilhamentos conforme o princípio do menor privilégio.
- Usar senhas fortes e exclusivas, políticas de autenticação e MFA quando suportado.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando a compatibilidade permitir e manter o Samba atualizado.

## 9. Limitações e próximas etapas

- A versão exata do Kali e a versão exata do Samba não foram determinadas.
- A permissão de escrita no compartilhamento `tmp` não foi testada.
- A auditoria controlada com Medusa ainda não foi executada.
- Não foram adicionadas capturas de tela ao repositório.

## 10. Conclusão parcial

O laboratório confirmou exposição SMB, enumeração anônima de usuários e listagem anônima do compartilhamento `tmp`. Também confirmou autenticação bem-sucedida da conta controlada `labuser`. A próxima etapa é documentar a auditoria de autenticação com Medusa, mantendo o escopo restrito à conta de teste e à VM Metasploitable 2.
