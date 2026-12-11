# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático do bootcamp **Santander | Cibersegurança do Zero à Prática (DIO)**.

> **Aviso de segurança:** execute este projeto exclusivamente em laboratório próprio e isolado, com Kali Linux e Metasploitable 2. Não use os comandos contra redes, servidores, contas ou dispositivos de terceiros. O Metasploitable 2 é intencionalmente vulnerável e não deve ser conectado à internet, à rede corporativa ou a uma rede doméstica compartilhada.

## 1. Objetivo e escopo

Demonstrar, em ambiente controlado, como uma senha previsível pode ser identificada em uma auditoria de autenticação SMB. O laboratório utiliza Kali Linux como máquina de auditoria, Metasploitable 2 como alvo vulnerável, enum4linux para enumeração, Medusa para testar uma pequena wordlist e smbclient para validar a autenticação e o acesso aos compartilhamentos.

**Escopo escolhido:** este repositório concentra-se no cenário SMB. Os cenários FTP e DVWA mencionados como exemplos no desafio não foram implementados. A página "Entendendo o Desafio" da DIO informa que o desafio é flexível e permite adaptar os cenários, desde que o aprendizado, os testes e os resultados sejam documentados.

## 2. Documentação

- [Preparação do laboratório](docs/preparacao-do-laboratorio.md)
- [Metodologia de execução](docs/metodologia.md)
- [Análise de risco e mitigações](docs/analise-e-mitigacoes.md)
- [Relatório com resultados observados](docs/relatorio-resultados.md)
- [Organização e entrega no GitHub](docs/publicacao-no-github.md)
- [Orientações para evidências](evidencias/README.md)

## 3. Ambiente utilizado

| Componente | Função |
|---|---|
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| Oracle VirtualBox | Virtualização |
| Rede Interna `LAB-CYBER` | Comunicação isolada entre as VMs |
| Nmap | Identificação de portas e serviços |
| enum4linux | Enumeração SMB |
| Medusa | Auditoria controlada de autenticação SMB |
| smbclient | Validação de autenticação e consulta de compartilhamentos |

Endereçamento usado no laboratório:

| Máquina | Endereço |
|---|---|
| Kali Linux | `192.168.77.10` |
| Metasploitable 2 | `192.168.77.20` |

A rede foi configurada como **Internal Network** no VirtualBox, com o mesmo nome nas duas VMs. O Metasploitable 2 não deve usar Bridge nem ficar exposto à internet.

## 4. Reconhecimento SMB

Defina o IP observado no alvo:

```bash
export ALVO="192.168.77.20"
mkdir -p logs
```

Identifique as portas SMB:

```bash
nmap -sV -p 139,445 "$ALVO" -oN logs/nmap-smb.txt
```

No laboratório, o Nmap encontrou TCP 139 e TCP 445 abertas e identificou Samba `smbd 3.X - 4.X`. A versão exata não foi determinada.

## 5. Enumeração de usuários e compartilhamentos

Enumere nomes de contas:

```bash
enum4linux -U "$ALVO" | tee logs/enum4linux-users.txt
```

Enumere compartilhamentos:

```bash
enum4linux -S "$ALVO" | tee logs/enum4linux-shares.txt
smbclient -L "//$ALVO" -N | tee logs/smb-shares-anon.txt
```

No laboratório, a sessão anônima foi aceita e o enum4linux retornou 35 nomes de contas. O compartilhamento `tmp` pôde ser mapeado e listado anonimamente. Os conteúdos dos arquivos listados não foram abertos.

## 6. Preparar uma conta de laboratório

No **terminal do Metasploitable 2**, crie uma conta exclusiva para o exercício (se ainda não existir):

```bash
sudo useradd -m -s /bin/bash labuser
sudo smbpasswd -a labuser
sudo smbpasswd -e labuser
```

Defina uma senha fictícia apenas para o laboratório quando o Samba solicitar. Não use senha pessoal ou corporativa e não registre o segredo no repositório.

No Kali, confirme a autenticação e liste o compartilhamento pessoal:

```bash
smbclient -L "//$ALVO" -U labuser
smbclient "//$ALVO/labuser" -U labuser -c 'ls'
```

No teste realizado, a autenticação foi bem-sucedida e foram listados `.profile`, `.bashrc` e `.bash_logout` no compartilhamento pessoal.

## 7. Wordlists e auditoria com Medusa

As listas em `wordlists/` contêm apenas candidatos fictícios usados na conta descartável do laboratório. Foram testados três candidatos para uma única conta (`labuser`). Não use essas listas contra sistemas externos.

Verifique se o módulo SMBNT está disponível:

```bash
medusa -M smbnt -q
```

Execução equivalente ao teste registrado:

```bash
medusa -h "$ALVO" \\
  -u labuser \\
  -P wordlists/passwords_smb.txt \\
  -M smbnt \\
  -t 1 \\
  -f \\
  -O /tmp/medusa-smb-lab.log
```

- `-h`: host do laboratório.
- `-u`: usuário único avaliado.
- `-P`: arquivo com candidatos de senha.
- `-M smbnt`: módulo SMB/NTLM.
- `-t 1`: uma tentativa simultânea.
- `-f`: interrompe o teste após encontrar uma combinação válida.
- `-O`: arquivo de saída local.

**Resultado observado:** Medusa v2.3 exibiu `ACCOUNT FOUND` e `SUCCESS` para a conta de laboratório `labuser`. O valor da senha não é reproduzido neste README. O log local pode conter credenciais e não deve ser publicado sem sanitização.

## 8. Validação com smbclient

A autenticação e o compartilhamento pessoal de `labuser` foram validados com `smbclient`.

O Medusa também reportou `SUCCESS (ADMIN$ - Access Allowed)`. Entretanto, a tentativa direta de listar `ADMIN$` com `smbclient` retornou `NT_STATUS_NETWORK_ACCESS_DENIED listing \\*`. Por isso, o acesso administrativo ao conteúdo de `ADMIN$` não foi confirmado de forma independente. O relatório mantém essa divergência explícita e não afirma privilégio administrativo comprovado.

## 9. Resultados resumidos

| Etapa | Resultado |
|---|---|
| Comunicação entre VMs | Confirmada |
| Nmap | TCP 139 e 445 abertas; Samba identificado |
| enum4linux `-U` | 35 nomes de contas enumerados por sessão anônima |
| enum4linux `-S` | `tmp` mapeado e listado anonimamente |
| smbclient anônimo | Login anônimo e lista de compartilhamentos confirmados |
| smbclient autenticado | Conta `labuser` autenticada e compartilhamento pessoal listado |
| Medusa | Senha candidata válida encontrada para `labuser` |
| smbclient em `ADMIN$` | Listagem negada; acesso administrativo não confirmado |

O relatório completo está em [docs/relatorio-resultados.md](docs/relatorio-resultados.md).

## 10. Mitigações

- Desabilitar Null Sessions e enumeração anônima quando não forem necessárias.
- Restringir SMB por firewall às redes e máquinas que realmente precisam do serviço.
- Revisar conteúdo e permissões dos compartilhamentos.
- Aplicar senhas fortes e exclusivas; bloquear senhas comuns.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando a compatibilidade permitir.
- Manter Samba e sistemas operacionais atualizados.
- Aplicar o princípio do menor privilégio às contas e compartilhamentos.

## 11. Evidências

A DIO apresenta capturas de tela como opcionais. A pasta `evidencias/` contém instruções para adicionar capturas reais, caso desejado. Não foram incluídas capturas nesta versão do repositório. Nunca publique imagens que revelem senhas ou outros dados sensíveis.

## Referências

- [DIO — Santander | Cibersegurança do Zero à Prática](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/)
- [Medusa — código do módulo SMBNT](https://github.com/jmk-foofus/medusa/blob/master/src/modsrc/smbnt.c)
- [Nmap — Manual](https://nmap.org/book/)

## 12. Status do projeto

- [x] Laboratório isolado configurado no VirtualBox
- [x] Comunicação entre Kali e Metasploitable 2
- [x] Reconhecimento de portas SMB
- [x] Enumeração anônima de usuários e compartilhamentos
- [x] Conta SMB de laboratório criada e autenticada
- [x] Teste controlado com Medusa
- [x] Validação do compartilhamento pessoal com smbclient
- [x] Resultados e limitações registrados no relatório
- [ ] Capturas de tela organizadas (opcional na entrega DIO)

**Autor:** Mayke Giraldi  
**Bootcamp:** Santander | Cibersegurança do Zero à Prática — DIO
