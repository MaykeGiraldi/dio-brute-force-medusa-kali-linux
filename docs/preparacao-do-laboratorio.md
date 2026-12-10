# Preparação do laboratório

## Objetivo

Construir uma rede isolada com duas máquinas virtuais: Kali Linux (auditoria) e Metasploitable 2 (alvo intencionalmente vulnerável).

## Configuração de rede recomendada

### VirtualBox

1. Desligue as duas VMs.
2. Em **Configurações > Rede**, selecione um adaptador `Host-only Adapter` ou `Internal Network` para o Metasploitable 2.
3. Configure o Kali para usar o mesmo adaptador/rede.
4. Se precisar baixar pacotes no Kali, adicione um segundo adaptador NAT apenas ao Kali. Não adicione NAT ou Bridge ao Metasploitable 2.
5. Inicie as VMs e confira os endereços com `ip a` no Kali e `ifconfig` no Metasploitable 2.
6. Faça um snapshot do Metasploitable 2 antes dos testes.

A interface pode variar conforme a versão do VirtualBox. O requisito importante é que o alvo fique acessível apenas pela rede isolada do laboratório.

## Identificação do endereço do alvo

No console do Metasploitable 2:

```bash
ifconfig
```

Anote o endereço IPv4 da interface de rede ativa. No Kali, confira o endereço e as rotas:

```bash
ip -br address
ip route
```

Defina o endereço real do alvo no terminal do Kali:

```bash
export ALVO="IP_REAL_DO_METASPLOITABLE"
```

Valide a variável antes de executar qualquer teste:

```bash
printf 'Alvo configurado: %s\\n' "$ALVO"
ping -c 4 "$ALVO"
```

Se não houver conectividade, pare e corrija a configuração da rede. Não tente endereços aleatórios ou redes externas.

## Ferramentas no Kali

Verifique se as ferramentas já estão instaladas:

```bash
command -v nmap
command -v medusa
command -v enum4linux
command -v smbclient
```

Se alguma estiver ausente, instale-a pelos repositórios oficiais da distribuição, apenas no Kali:

```bash
sudo apt update
sudo apt install -y nmap medusa enum4linux smbclient
```

A disponibilidade do pacote `enum4linux` pode variar conforme a versão dos repositórios. Se não estiver disponível, registre essa limitação e continue com as ferramentas presentes.

## Checklist de segurança

- [ ] Metasploitable 2 está em rede Host-only/Internal Network.
- [ ] Metasploitable 2 não está em Bridge nem exposto à internet.
- [ ] Kali e Metasploitable 2 estão na mesma rede isolada.
- [ ] O IP do alvo foi confirmado no console da VM.
- [ ] Um snapshot do alvo foi criado.
- [ ] O teste será limitado ao IP confirmado.
