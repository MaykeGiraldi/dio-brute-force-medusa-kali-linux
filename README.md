# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático do bootcamp **Santander | Cibersegurança do Zero à Prática (DIO)**.

> **Aviso de segurança:** execute este projeto exclusivamente em laboratório próprio e isolado, com Kali Linux e Metasploitable 2. Não use os comandos contra redes, servidores, contas ou dispositivos de terceiros. O Metasploitable 2 é intencionalmente vulnerável e não deve ser conectado à internet, à rede corporativa ou a uma rede doméstica compartilhada.

## Objetivo

Demonstrar, em ambiente controlado, como credenciais fracas podem expor um serviço SMB a tentativas automatizadas. O Kali Linux será usado como máquina de auditoria, o Metasploitable 2 como alvo vulnerável e o Medusa para testar uma lista pequena de combinações fictícias.

## Documentação do projeto

- [Preparação do laboratório](docs/preparacao-do-laboratorio.md)
- [Metodologia de execução](docs/metodologia.md)
- [Análise de risco e mitigações](docs/analise-e-mitigacoes.md)
- [Relatório de resultados para preencher](docs/relatorio-resultados.md)
- [Organização e entrega no GitHub](docs/publicacao-no-github.md)
- [Orientações para evidências](evidencias/README.md)

## Ambiente

| Componente | Função |
|---|---|
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| Nmap | Identificação de portas e serviços |
| enum4linux | Enumeração SMB, quando disponível |
| Medusa | Auditoria controlada de autenticação SMB |
| smbclient | Consulta e validação manual de compartilhamentos |

Configure as VMs em uma rede **Host-only** ou **Internal Network**, sem Bridge e sem exposição à internet. Confirme que ambas estão na mesma rede isolada.

## 1. Identificar os endereços

No Metasploitable 2:

```bash
ifconfig
```

No Kali:

```bash
ip -br address
ip route
```

Defina o IP observado para sua VM de laboratório:

```bash
export ALVO="IP_REAL_DO_METASPLOITABLE"
ping -c 4 "$ALVO"
```

Não continue sem confirmar que o endereço pertence à sua VM.

## 2. Identificar o SMB

```bash
mkdir -p logs
nmap -sV -p 139,445 "$ALVO" -oN logs/nmap-smb.txt
```

O resultado indica se as portas TCP 139 e/ou 445 estão acessíveis e pode identificar o serviço. Porta aberta, isoladamente, não comprova vulnerabilidade.

## 3. Enumerar informações SMB

Se as ferramentas estiverem instaladas:

```bash
enum4linux -U "$ALVO" | tee logs/enum4linux-users.txt
smbclient -L "//$ALVO" -N | tee logs/smb-shares-anon.txt
```

Registre apenas usuários e compartilhamentos realmente observados. Não presuma que toda conta Linux esteja habilitada para autenticação SMB.

## 4. Revisar as wordlists

O repositório contém listas **pequenas e fictícias** em `wordlists/` para demonstrar a estrutura esperada. Ajuste-as somente com contas e senhas expressamente destinadas ao laboratório. Não inclua credenciais pessoais ou corporativas, dados reais ou listas massivas.

## 5. Verificar o módulo Medusa

```bash
medusa -d
medusa -M smbnt -q
```

Confirme que o módulo `smbnt` está disponível.

## 6. Teste controlado

Somente depois de confirmar o IP do alvo e revisar as listas:

```bash
medusa -h "$ALVO" \\
  -U wordlists/users_smb.txt \\
  -P wordlists/passwords_smb.txt \\
  -M smbnt \\
  -t 2 \\
  -f \\
  -O logs/medusa-smb.txt
```

| Parâmetro | Função |
|---|---|
| `-h` | Host de laboratório |
| `-U` | Arquivo de usuários |
| `-P` | Arquivo de senhas |
| `-M smbnt` | Módulo SMB/NTLM |
| `-t 2` | Até duas tentativas simultâneas |
| `-f` | Interrompe o teste do host após uma combinação válida |
| `-O` | Arquivo de saída |

Mantenha o teste limitado ao Metasploitable 2. Não utilize listas massivas nem aumente o paralelismo.

## 7. Validação manual

Somente se o Medusa indicar uma combinação válida, valide o acesso no laboratório:

```bash
smbclient -L "//$ALVO" -U "USUARIO_ENCONTRADO"
```

Digite a senha no prompt interativo. Não coloque senhas como argumento nem em histórico de terminal, documentação ou capturas. O resultado deve ser registrado sem expor a credencial.

## 8. Evidências

Adicione capturas reais na pasta `evidencias/`:

1. Topologia e modo de rede isolado.
2. IP da VM Metasploitable 2.
3. Resultado do Nmap.
4. Enumeração SMB.
5. Execução e resultado do Medusa, sem senhas visíveis.
6. Validação com smbclient, sem credenciais visíveis.

Não crie evidências fictícias. Se uma etapa falhar, registre o erro e explique a investigação.

## 9. Análise e conclusão

Preencha [docs/relatorio-resultados.md](docs/relatorio-resultados.md) com os dados reais. Diferencie porta aberta, usuário enumerado, credencial validada e acesso a compartilhamento: são achados diferentes.

A conclusão deve responder:
- O SMB estava acessível?
- Quais informações foram enumeradas?
- O teste identificou alguma combinação válida?
- O que os resultados demonstram sobre senhas fracas?
- Quais controles reduziriam o risco?

Não afirme comprometimento se a execução não demonstrou isso.

## 10. Mitigações

Conforme os achados, considere:
- Senhas longas, únicas e bloqueio de senhas comuns.
- MFA quando suportado.
- Restrição de SMB por firewall às redes necessárias.
- Desativação de SMBv1 quando compatível.
- Revisão de contas, grupos e permissões dos compartilhamentos.
- Monitoramento de falhas repetidas de autenticação.
- Atualizações de segurança e versões suportadas do Samba/Windows.

## Referências

- [Rapid7 — Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Kali Linux — Medusa](https://www.kali.org/tools/medusa/)
- [Medusa — documentação do módulo SMBNT](https://jmk-foofus.github.io/medusa/medusa-smbnt.html)
- [Medusa — manual de opções](https://sources.debian.org/src/medusa/2.3-3/docs/medusa.html)

## Status

- [x] Estrutura e documentação inicial
- [ ] Laboratório configurado e isolado
- [ ] IPs e serviços identificados
- [ ] Enumeração realizada
- [ ] Teste executado e logs revisados
- [ ] Evidências reais adicionadas
- [ ] Relatório preenchido
- [ ] Revisão final

**Autor:** Mayke Giraldi  
**Bootcamp:** Santander | Cibersegurança do Zero à Prática — DIO
