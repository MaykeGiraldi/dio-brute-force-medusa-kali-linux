# Simulando um ataque de força bruta com Medusa e Kali Linux

Projeto desenvolvido para o bootcamp **Santander | Cibersegurança do Zero à Prática**, da DIO.

O laboratório foi montado no Oracle VirtualBox com Kali Linux e Metasploitable 2. O foco deste trabalho é a auditoria de autenticação no serviço SMB. Os testes foram feitos em uma rede virtual isolada.

## Objetivo

Identificar serviços SMB expostos, verificar quais informações podem ser obtidas sem autenticação e testar a resistência de uma conta de laboratório a uma lista pequena de senhas.

O escopo deste repositório é o cenário SMB. Os cenários de FTP e DVWA não foram realizados.

## Ambiente

| Máquina ou ferramenta | Uso |
|---|---|
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina de laboratório avaliada |
| Oracle VirtualBox | Ambiente de virtualização |
| Nmap | Identificação de portas e serviços |
| enum4linux | Enumeração de usuários e compartilhamentos SMB |
| Medusa | Teste controlado de autenticação |
| smbclient | Consulta de compartilhamentos e validação de acesso |

As máquinas foram conectadas à rede interna `LAB-CYBER`, sem Bridge. Os endereços usados foram:

| Máquina | Endereço |
|---|---|
| Kali Linux | `192.168.77.10` |
| Metasploitable 2 | `192.168.77.20` |

O Metasploitable 2 é intencionalmente vulnerável. Ele deve permanecer em uma rede de laboratório isolada e não deve ser exposto à internet ou a redes de produção.

## Reconhecimento

No Kali, o Nmap foi usado para verificar as portas SMB:

```bash
export ALVO="192.168.77.20"
nmap -sV -p 139,445 "$ALVO"
```

As portas TCP 139 e 445 foram encontradas abertas. O Nmap identificou o serviço Samba `smbd 3.X - 4.X`; a versão exata não foi determinada.

## Enumeração de usuários e compartilhamentos

A enumeração foi feita com:

```bash
enum4linux -U "$ALVO"
enum4linux -S "$ALVO"
smbclient -L "//$ALVO" -N
```

O servidor aceitou uma sessão anônima. O enum4linux retornou 35 nomes de contas. Também foi possível mapear e listar o compartilhamento `tmp` sem autenticação. Os arquivos encontrados nessa listagem não foram abertos.

## Conta de laboratório

No Metasploitable 2 foi criada uma conta chamada `labuser` e cadastrada no Samba:

```bash
sudo useradd -m -s /bin/bash labuser
sudo smbpasswd -a labuser
sudo smbpasswd -e labuser
```

A senha foi definida exclusivamente para o laboratório. No Kali, a autenticação foi validada com:

```bash
smbclient -L "//$ALVO" -U labuser
smbclient "//$ALVO/labuser" -U labuser -c 'ls'
```

A autenticação funcionou e o compartilhamento pessoal apresentou os arquivos `.profile`, `.bashrc` e `.bash_logout`. Os conteúdos não foram alterados.

## Teste com Medusa

O teste foi limitado à conta `labuser` e a três candidatos de senha guardados em `wordlists/passwords_smb.txt`.

```bash
medusa -h "$ALVO" \
  -u labuser \
  -P wordlists/passwords_smb.txt \
  -M smbnt \
  -t 1 \
  -f \
  -O /tmp/medusa-smb-lab.log
```

O Medusa v2.3 retornou `ACCOUNT FOUND` e `SUCCESS` para a conta de laboratório. A wordlist usada está em `wordlists/passwords_smb.txt` e contém somente candidatos fictícios para essa VM. O arquivo de log foi mantido fora do repositório porque registra a credencial encontrada.

## Resultado da validação do ADMIN$

O Medusa apresentou a mensagem `SUCCESS (ADMIN$ - Access Allowed)`. Em seguida, foi feita uma tentativa direta de listar o compartilhamento:

```bash
smbclient //192.168.77.20/ADMIN$ -U labuser -c 'ls'
```

O servidor respondeu com `NT_STATUS_NETWORK_ACCESS_DENIED`. Por isso, o acesso ao conteúdo de `ADMIN$` não foi confirmado diretamente. A autenticação de `labuser` e o acesso ao compartilhamento pessoal dessa conta foram confirmados.

## Resultados

| Teste | Resultado |
|---|---|
| Nmap | Portas 139 e 445 abertas |
| enum4linux -U | 35 nomes de contas enumerados sem autenticação |
| enum4linux -S | Compartilhamento `tmp` listado anonimamente |
| smbclient anônimo | Sessão anônima aceita |
| smbclient autenticado | Conta `labuser` autenticada e diretório pessoal listado |
| Medusa | Uma senha candidata válida encontrada para `labuser` |
| smbclient em `ADMIN$` | Acesso negado na tentativa de listagem |

O relatório com os comandos e resultados está em [docs/relatorio-resultados.md](docs/relatorio-resultados.md).

## Recomendações

- Desabilitar sessões anônimas e enumeração de usuários quando não forem necessárias.
- Restringir o acesso às portas SMB por firewall.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Utilizar senhas longas e exclusivas.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando possível e manter o Samba atualizado.
- Conceder apenas as permissões necessárias para cada conta.

## Arquivos do repositório

- `docs/preparacao-do-laboratorio.md`: configuração das máquinas virtuais.
- `docs/metodologia.md`: sequência dos testes.
- `docs/analise-e-mitigacoes.md`: análise dos achados e recomendações.
- `docs/relatorio-resultados.md`: registro dos resultados.
- `wordlists/`: listas usadas no teste.

## Referências

- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/)
- [Medusa — módulo SMBNT](https://github.com/jmk-foofus/medusa/blob/master/src/modsrc/smbnt.c)
- [Nmap — Manual](https://nmap.org/book/)

**Autor:** Mayke Giraldi
