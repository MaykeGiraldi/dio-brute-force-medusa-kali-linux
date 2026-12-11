# Relatório de resultados

> Relatório incremental do laboratório. Registra somente resultados observados. Não inclui senhas em texto aberto.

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

A detecção do Nmap apresentou a faixa `Samba smbd 3.X - 4.X`; a versão exata não foi determinada.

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

Foi criada no Metasploitable 2 uma conta de laboratório chamada `labuser`, cadastrada e habilitada no Samba. A autenticação foi validada no Kali com:

```bash
smbclient -L //192.168.77.20 -U labuser
```

Resultado observado: a autenticação foi aceita e o servidor listou, entre outros, o compartilhamento:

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
- **Classificação reportada pelo módulo:** `ADMIN$ - Access Allowed`.
- **Senha:** omitida desta documentação pública.
- **Log local:** `/tmp/medusa-smb-lab.log`; não publicar sem sanitização, pois contém a credencial em texto aberto.

**Interpretação técnica importante:** a documentação/código do módulo SMBNT explica que ele tenta autenticar e conectar ao compartilhamento administrativo oculto `ADMIN$` para inferir o nível de acesso. O próprio módulo define `SUCCESS (ADMIN$ - Access Allowed)` como credencial de nível administrativo; `Access Denied` indica credencial válida de nível de usuário. Portanto, o resultado observado é um indício forte de que `labuser` recebeu acesso administrativo segundo a verificação do Medusa. Essa classificação será confirmada por uma tentativa de listagem somente leitura do compartilhamento `ADMIN$` com smbclient.

## 7. Análise de risco preliminar

Os testes confirmaram:

1. As portas TCP 139 e 445 estão abertas e oferecem o serviço Samba.
2. Uma sessão anônima permitiu enumerar nomes de contas.
3. Uma sessão anônima permitiu mapear e listar o compartilhamento `tmp`.
4. O Medusa encontrou uma senha candidata válida para a conta controlada `labuser`.
5. O módulo SMBNT classificou o resultado como `ADMIN$ - Access Allowed`, que sua documentação associa a acesso de nível administrativo.

A enumeração anônima e a listagem de `tmp` expõem informações sem autenticação. A descoberta de uma senha de teste fraca demonstra o risco de credenciais previsíveis. A indicação de acesso administrativo é especialmente relevante, mas será confirmada por acesso direto de leitura ao compartilhamento `ADMIN$`.

## 8. Recomendações

- Desabilitar Null Sessions e enumeração anônima quando não forem necessárias.
- Restringir SMB por firewall às redes e máquinas que realmente precisam do serviço.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Restringir leitura e escrita de compartilhamentos conforme o princípio do menor privilégio.
- Usar senhas fortes e exclusivas, políticas de autenticação e MFA quando suportado.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando a compatibilidade permitir e manter o Samba atualizado.
- Garantir que contas comuns não tenham acesso administrativo a compartilhamentos como `ADMIN$`.

## 9. Limitações e próximas etapas

- A versão exata do Kali e a versão exata do Samba não foram determinadas.
- A permissão de escrita no compartilhamento `tmp` não foi testada.
- O acesso indicado pelo Medusa ao compartilhamento `ADMIN$` ainda precisa de validação direta com smbclient.
- Não foram adicionadas capturas de tela ao repositório.
- O log local do Medusa não deve ser publicado sem remoção da senha.

## 10. Conclusão parcial

O laboratório confirmou exposição SMB, enumeração anônima de usuários, listagem anônima do compartilhamento `tmp` e autenticação válida para a conta controlada `labuser`. O Medusa encontrou uma senha candidata válida e reportou `ADMIN$ - Access Allowed`, indicador que o próprio módulo associa a credenciais de nível administrativo. A validação direta do acesso a `ADMIN$` e a inclusão das capturas de evidência são os próximos passos.
