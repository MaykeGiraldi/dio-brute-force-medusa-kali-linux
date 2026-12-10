# Relatório de resultados

> Preencha este documento somente após executar o laboratório. Apague as instruções entre colchetes antes de publicar. Não invente saídas nem resultados.

## 1. Identificação do teste

- **Data:** [AAAA-MM-DD]
- **Responsável:** Mayke Giraldi
- **Ambiente de virtualização:** [VirtualBox/VMware/ou outro]
- **Máquina de auditoria:** [versão do Kali Linux]
- **Máquina-alvo:** Metasploitable 2
- **Rede:** [Host-only/Internal Network]
- **IP do Kali:** [IP observado]
- **IP do alvo:** [IP observado]

## 2. Reconhecimento SMB

- **Porta 139:** [aberta/fechada/filtrada]
- **Porta 445:** [aberta/fechada/filtrada]
- **Serviço/versão identificados:** [resultado do Nmap]
- **Arquivo de evidência:** `evidencias/03-nmap-smb.png`

## 3. Enumeração

- **Ferramenta utilizada:** [enum4linux/smbclient/outra]
- **Usuários enumerados:** [listar apenas nomes de contas de laboratório]
- **Compartilhamentos observados:** [nomes e observações]
- **Limitações ou erros:** [descrever]
- **Arquivo de evidência:** `evidencias/04-enumeracao-smb.png`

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

[Explique o que a execução demonstrou. Diferencie serviço exposto, usuário enumerado, credencial válida e acesso a compartilhamento. São achados diferentes.]

## 7. Recomendações

[Liste controles aplicáveis: senhas fortes e únicas, MFA quando suportado, limitação de tentativas, monitoramento, restrição de acesso SMB por firewall, desativação de SMBv1 quando compatível e revisão de permissões.]

## 8. Limitações

[Registre limitações de rede, ferramentas, módulos, permissões ou tempo. Explique testes que não puderam ser concluídos.]

## 9. Conclusão

[Resuma os resultados sem extrapolar as evidências. Não declare comprometimento se não houve validação.]
