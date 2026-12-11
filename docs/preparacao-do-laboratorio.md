# Preparação do laboratório

## Máquinas virtuais

O laboratório utiliza duas VMs:

- **Kali Linux:** máquina usada para executar Nmap, enum4linux, Medusa e smbclient.
- **Metasploitable 2:** máquina vulnerável usada como alvo dos testes.

O Metasploitable 2 foi criado para fins de treinamento. Não o conecte à internet, a redes corporativas ou à rede doméstica em modo Bridge.

## Rede no VirtualBox

As duas máquinas foram configuradas com um adaptador de rede conectado a **Rede Interna (Internal Network)**. O nome da rede deve ser o mesmo nas duas VMs: `LAB-CYBER`.

O endereçamento usado foi:

| Máquina | Interface | Endereço |
|---|---|---|
| Kali Linux | `eth0` | `192.168.77.10/24` |
| Metasploitable 2 | `eth0` | `192.168.77.20/24` |

No Kali, o endereço foi configurado com:

```bash
sudo ip address add 192.168.77.10/24 dev eth0
sudo ip link set eth0 up
```

No Metasploitable 2:

```bash
sudo ifconfig eth0 192.168.77.20 netmask 255.255.255.0 up
```

A comunicação foi conferida no Kali:

```bash
ping -c 4 192.168.77.20
```

Essas configurações de IP são temporárias e podem precisar ser refeitas depois de reiniciar as VMs.

## Ferramentas no Kali

As ferramentas usadas no laboratório foram Nmap, enum4linux, Medusa e smbclient. Para conferir se estão disponíveis:

```bash
command -v nmap
command -v enum4linux
command -v medusa
command -v smbclient
```

Se precisar instalar alguma ferramenta, faça isso somente no Kali e antes de voltar a deixá-lo conectado apenas à rede interna.
