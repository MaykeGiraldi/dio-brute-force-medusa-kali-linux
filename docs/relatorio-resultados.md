# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
- **Compartilhamentos observados:** `print# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (Disk), `tmp` (Disk), `opt` (Disk), `IPC# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC) e `ADMIN# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC).
- **Limitações ou erros:** o enum4linux informou que o servidor permite sessão com usuário e senha vazios (Null Session). A enumeração de nomes não comprova que todas as contas estejam habilitadas para login SMB.
- **Arquivo de evidência:** `evidencias/04-enumeracao-smb.png`

### Evidência de enumeração anônima

O enum4linux registrou: `Server 192.168.77.20 allows sessions using username '', password ''`. Isso demonstra que a sessão anônima foi aceita e permitiu enumerar nomes de contas. O domínio/workgroup retornado foi `WORKGROUP` e o SID apresentado foi `(NULL SID)`.

## 4. Auditoria com Medusa

- **Módulo:** `smbnt`
- **Quantidade de usuários na lista:** [número]
- **Quantidade de senhas na lista:** [número]
- **Threads:** 2
- **Resultado:** [nenhuma combinação válida / combinação válida encontrada / erro técnico]
- **Credencial:** [não publicar senha; registrar apenas que houve ou não validação]
- **Arquivo de log:** `logs/medusa-smb.txt`
- **Arquivo de evidência:** `evidencias/05-medusa.png`

## 5. Validação manual

- **Validação realizada:** [sim/não]
- **Comando/ferramenta:** `smbclient`
- **Resultado observado:** [descrever listagem/erro sem expor senha]
- **Arquivo de evidência:** `evidencias/06-validacao-smb.png`

## 6. Análise de risco

O Nmap identificou as portas TCP 139 e 445 abertas e o serviço Samba. O enum4linux v0.9.1 conseguiu abrir uma sessão anônima sem usuário e senha e enumerou 35 nomes de contas. Isso caracteriza exposição de informações de contas por Null Session. A enumeração não demonstra, por si só, que as contas possam autenticar-se, que uma senha tenha sido descoberta ou que algum compartilhamento esteja acessível.

## 7. Recomendações

Desabilitar a enumeração anônima/Null Session quando não for necessária; restringir SMB por firewall às redes autorizadas; revisar contas e permissões de compartilhamentos; aplicar senhas fortes e únicas; monitorar falhas de autenticação; desativar SMBv1 quando compatível e manter o Samba atualizado.

## 8. Limitações

A enumeração de compartilhamentos foi concluída: o enum4linux indicou `tmp` com mapeamento e listagem anônimos permitidos (`Mapping: OK`, `Listing: OK`, `Writing: N/A`). Os compartilhamentos `print# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
- **Compartilhamentos observados:** `print# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (Disk), `tmp` (Disk), `opt` (Disk), `IPC# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC) e `ADMIN# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC).
- **Limitações ou erros:** o enum4linux informou que o servidor permite sessão com usuário e senha vazios (Null Session). A enumeração de nomes não comprova que todas as contas estejam habilitadas para login SMB.
- **Arquivo de evidência:** `evidencias/04-enumeracao-smb.png`

### Evidência de enumeração anônima

O enum4linux registrou: `Server 192.168.77.20 allows sessions using username '', password ''`. Isso demonstra que a sessão anônima foi aceita e permitiu enumerar nomes de contas. O domínio/workgroup retornado foi `WORKGROUP` e o SID apresentado foi `(NULL SID)`.

## 4. Auditoria com Medusa

- **Módulo:** `smbnt`
- **Quantidade de usuários na lista:** [número]
- **Quantidade de senhas na lista:** [número]
- **Threads:** 2
- **Resultado:** [nenhuma combinação válida / combinação válida encontrada / erro técnico]
- **Credencial:** [não publicar senha; registrar apenas que houve ou não validação]
- **Arquivo de log:** `logs/medusa-smb.txt`
- **Arquivo de evidência:** `evidencias/05-medusa.png`

## 5. Validação manual

- **Validação realizada:** [sim/não]
- **Comando/ferramenta:** `smbclient`
- **Resultado observado:** [descrever listagem/erro sem expor senha]
- **Arquivo de evidência:** `evidencias/06-validacao-smb.png`

## 6. Análise de risco

O Nmap identificou as portas TCP 139 e 445 abertas e o serviço Samba. O enum4linux v0.9.1 conseguiu abrir uma sessão anônima sem usuário e senha e enumerou 35 nomes de contas. Isso caracteriza exposição de informações de contas por Null Session. A enumeração não demonstra, por si só, que as contas possam autenticar-se, que uma senha tenha sido descoberta ou que algum compartilhamento esteja acessível.

## 7. Recomendações

Desabilitar a enumeração anônima/Null Session quando não for necessária; restringir SMB por firewall às redes autorizadas; revisar contas e permissões de compartilhamentos; aplicar senhas fortes e únicas; monitorar falhas de autenticação; desativar SMBv1 quando compatível e manter o Samba atualizado.

## 8. Limitações

 e `opt` tiveram mapeamento negado; `ADMIN# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
- **Compartilhamentos observados:** `print# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (Disk), `tmp` (Disk), `opt` (Disk), `IPC# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC) e `ADMIN# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** 10/12/2026
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** Oracle VirtualBox
- **Máquina de auditoria:** Kali Linux (versão não registrada)
- **Máquina-alvo:** Metasploitable 2
- **Rede:** Rede Interna do VirtualBox (`LAB-CYBER`)
- **IP do Kali:** 192.168.77.10
- **IP do alvo:** 192.168.77.20

## 2. Reconhecimento SMB

- **Porta 139:** aberta (`netbios-ssn`)
- **Porta 445:** aberta (SMB/Samba)
- **Serviço/versão identificados:** Samba `smbd 3.X - 4.X`; workgroup `WORKGROUP` (detecção do Nmap).
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** enum4linux v0.9.1, opção `-U`.
- **Usuários enumerados:** 35 nomes retornados, incluindo `games`, `nobody`, `user`, `www-data`, `root`, `postgres`, `mysql`, `backup`, `msfadmin`, `service`, `ftp` e outros. A lista completa permanece no log local.
 (IPC).
- **Limitações ou erros:** o enum4linux informou que o servidor permite sessão com usuário e senha vazios (Null Session). A enumeração de nomes não comprova que todas as contas estejam habilitadas para login SMB.
- **Arquivo de evidência:** `evidencias/04-enumeracao-smb.png`

### Evidência de enumeração anônima

O enum4linux registrou: `Server 192.168.77.20 allows sessions using username '', password ''`. Isso demonstra que a sessão anônima foi aceita e permitiu enumerar nomes de contas. O domínio/workgroup retornado foi `WORKGROUP` e o SID apresentado foi `(NULL SID)`.

## 4. Auditoria com Medusa

- **Módulo:** `smbnt`
- **Quantidade de usuários na lista:** [número]
- **Quantidade de senhas na lista:** [número]
- **Threads:** 2
- **Resultado:** [nenhuma combinação válida / combinação válida encontrada / erro técnico]
- **Credencial:** [não publicar senha; registrar apenas que houve ou não validação]
- **Arquivo de log:** `logs/medusa-smb.txt`
- **Arquivo de evidência:** `evidencias/05-medusa.png`

## 5. Validação manual

- **Validação realizada:** [sim/não]
- **Comando/ferramenta:** `smbclient`
- **Resultado observado:** [descrever listagem/erro sem expor senha]
- **Arquivo de evidência:** `evidencias/06-validacao-smb.png`

## 6. Análise de risco

O Nmap identificou as portas TCP 139 e 445 abertas e o serviço Samba. O enum4linux v0.9.1 conseguiu abrir uma sessão anônima sem usuário e senha e enumerou 35 nomes de contas. Isso caracteriza exposição de informações de contas por Null Session. A enumeração não demonstra, por si só, que as contas possam autenticar-se, que uma senha tenha sido descoberta ou que algum compartilhamento esteja acessível.

## 7. Recomendações

Desabilitar a enumeração anônima/Null Session quando não for necessária; restringir SMB por firewall às redes autorizadas; revisar contas e permissões de compartilhamentos; aplicar senhas fortes e únicas; monitorar falhas de autenticação; desativar SMBv1 quando compatível e manter o Samba atualizado.

## 8. Limitações

 também teve mapeamento negado. O smbclient confirmou login anônimo e listou os mesmos compartilhamentos. A escrita em `tmp` não foi confirmada. A validação de autenticação com conta de teste e o teste com Medusa ainda não foram executados. A versão exata do Kali e a versão exata do Samba não foram determinadas.

## 9. Conclusão

Até esta etapa, foi confirmado que SMB está acessível nas portas 139 e 445 e que o servidor permite sessão anônima usada para enumerar 35 nomes de contas. Também foi confirmado que o compartilhamento `tmp` pode ser mapeado e listado sem autenticação. A permissão de escrita não foi determinada. Ainda não foi confirmada nenhuma credencial válida nem o acesso autenticado a compartilhamentos. As próximas etapas são enumerar os compartilhamentos e realizar a validação controlada com uma conta criada exclusivamente para o laboratório.
