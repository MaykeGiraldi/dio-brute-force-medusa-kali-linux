# Análise de risco e medidas de mitigação

## O que o teste demonstra

Uma autenticação SMB que aceita senhas previsíveis pode permitir que uma pessoa não autorizada acesse compartilhamentos ou recursos protegidos. O Medusa automatiza tentativas de autenticação; o resultado deve ser interpretado junto com a enumeração e a validação manual.

É importante separar quatro situações:

1. **Porta aberta:** indica que um serviço está acessível; não prova vulnerabilidade por si só.
2. **Usuário enumerado:** revela a existência de uma conta; não prova que sua senha foi descoberta.
3. **Credencial validada:** demonstra que uma combinação foi aceita pelo serviço testado.
4. **Acesso a compartilhamento:** demonstra quais recursos ficaram acessíveis com aquela conta e quais permissões foram concedidas.

## Riscos observados que podem ser discutidos

- Senhas curtas, comuns ou reutilizadas.
- Contas antigas ou desnecessárias ainda habilitadas.
- Compartilhamentos SMB com permissões excessivas.
- Exposição desnecessária das portas 139/445 a redes amplas.
- Monitoramento insuficiente de falhas repetidas de autenticação.
- Uso de versões antigas de SMB/Samba sem suporte ou correções.

Inclua no relatório apenas os riscos que tenham relação com o que foi realmente observado. Não classifique como encontrado algo que não foi testado.

## Recomendações

- Utilizar senhas longas, únicas e bloqueio de senhas comuns.
- Evitar reutilização de credenciais entre serviços.
- Aplicar MFA nas interfaces e serviços que ofereçam suporte.
- Restringir SMB por firewall às redes e máquinas que realmente precisam dele.
- Desabilitar SMBv1 e protocolos legados quando a compatibilidade permitir.
- Revisar contas, grupos, compartilhamentos e permissões periodicamente.
- Monitorar falhas repetidas de autenticação e gerar alertas para padrões anormais.
- Aplicar atualizações de segurança e manter versões suportadas do Samba/Windows.
- Configurar políticas de bloqueio ou limitação de tentativas de acordo com o ambiente, avaliando o risco de negação de serviço.
