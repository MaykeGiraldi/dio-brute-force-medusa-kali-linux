# Análise dos resultados e recomendações

## Achados

### Serviço SMB

O Nmap encontrou as portas TCP 139 e 445 abertas no Metasploitable 2 e identificou o serviço Samba.

### Enumeração sem autenticação

O enum4linux conseguiu abrir uma sessão sem usuário e senha e retornou 35 nomes de contas. Essa informação pode facilitar o reconhecimento das contas existentes no servidor.

### Compartilhamento tmp

A sessão anônima conseguiu mapear e listar o compartilhamento `tmp`. A listagem mostrou nomes de arquivos e diretórios, mas os conteúdos não foram abertos. A permissão de escrita não foi testada.

### Senha previsível

O Medusa encontrou uma senha válida para a conta de laboratório `labuser` usando uma lista de três candidatos. O teste demonstra como uma senha fraca pode ser descoberta por tentativas automatizadas. Os candidatos são valores fictícios usados somente nessa VM.

### Resultado no ADMIN$

O Medusa informou `ADMIN$ - Access Allowed`, mas o smbclient recebeu `NT_STATUS_NETWORK_ACCESS_DENIED` ao tentar listar o compartilhamento. O acesso administrativo não foi confirmado diretamente e não deve ser apresentado como um resultado comprovado.

## Recomendações

- Desabilitar sessões anônimas e enumeração de contas quando não forem necessárias.
- Restringir o acesso às portas 139 e 445 por firewall.
- Revisar o conteúdo e as permissões do compartilhamento `tmp`.
- Utilizar senhas longas, exclusivas e não previsíveis.
- Monitorar falhas repetidas de autenticação.
- Desabilitar SMBv1 quando possível e manter o Samba atualizado.
- Conceder às contas somente as permissões necessárias.
