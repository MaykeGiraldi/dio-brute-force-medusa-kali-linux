# Metodologia

Os testes foram realizados entre duas máquinas virtuais no VirtualBox. O Kali Linux foi usado para executar as ferramentas, e o Metasploitable 2 foi o alvo. As duas VMs estavam na rede interna `LAB-CYBER`.

## Reconhecimento

No Kali, foi feita a identificação das portas SMB:

```bash
export ALVO="192.168.77.20"
nmap -sV -p 139,445 "$ALVO"
```

As portas TCP 139 e 445 apareceram abertas e o serviço foi identificado como Samba.

## Enumeração

Os usuários e compartilhamentos foram consultados com:

```bash
enum4linux -U "$ALVO"
enum4linux -S "$ALVO"
smbclient -L "//$ALVO" -N
```

A sessão anônima foi aceita. Foram retornados 35 nomes de contas e o compartilhamento `tmp` pôde ser listado sem autenticação.

## Conta de teste

A conta `labuser` foi criada no Metasploitable 2 e adicionada ao Samba:

```bash
sudo useradd -m -s /bin/bash labuser
sudo smbpasswd -a labuser
sudo smbpasswd -e labuser
```

A senha foi definida no prompt do Samba e usada apenas no laboratório.

No Kali, a autenticação foi conferida com:

```bash
smbclient -L "//$ALVO" -U labuser
smbclient "//$ALVO/labuser" -U labuser -c 'ls'
```

O login foi aceito e o compartilhamento pessoal pôde ser listado.

## Teste com Medusa

O teste foi limitado a uma conta e três candidatos de senha. A execução foi feita com:

```bash
medusa -h "$ALVO" \
  -u labuser \
  -P wordlists/passwords_smb.txt \
  -M smbnt \
  -t 1 \
  -f \
  -O /tmp/medusa-smb-lab.log
```

O Medusa v2.3 encontrou uma combinação válida para `labuser`. O log foi salvo em `/tmp` e não foi adicionado ao GitHub porque contém a credencial.

## Verificação do ADMIN$

O Medusa informou `ADMIN$ - Access Allowed`. Em seguida, foi feita uma tentativa de listagem com smbclient:

```bash
smbclient //192.168.77.20/ADMIN$ -U labuser -c 'ls'
```

A listagem foi negada pelo servidor. Por isso, o resultado do Medusa não foi tratado como confirmação independente de acesso administrativo.

## Encerramento

Os resultados foram registrados no relatório. O laboratório deve permanecer isolado e a senha usada na conta de teste não deve ser reutilizada em outros serviços.
