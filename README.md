# servidor-dhcp-router-ubuntu
Servidor Ubuntu com DHCP e NAT (router) em WMware


# Servidor DHCP + Router (NAT) em Ubuntu Server

Projeto prático do curso de Cibersegurança (ATEC). Servidor Ubuntu Server em VMware que distribui IPs por DHCP e funciona como router com NAT, dando acesso à Internet aos clientes da rede interna.

## Topologia

- **Servidor (Ubuntu Server 24.04)** com duas placas de rede:
  - `ens33` em NAT: saída para a Internet.
  - `ens37` em LAN Segment: rede interna `192.168.69.0/24`, com o IP fixo `192.168.69.1`.
- **Clientes** (Ubuntu e Windows) ligados ao mesmo LAN Segment, que recebem IP por DHCP.

## O que foi configurado

- **Netplan:** IP fixo na `ens37` (rede interna) e IP automático na `ens33`, obtido por DHCP da rede NAT do VMware.
- **isc-dhcp-server:** a escutar na `ens37`; distribui IPs de `192.168.69.100` a `192.168.69.200`, com gateway `192.168.69.1` e DNS `8.8.8.8`.
- **Routing:** reencaminhamento de pacotes ativo (`net.ipv4.ip_forward=1`).
- **NAT:** regra `MASQUERADE` na `ens33` com `iptables`, tornada persistente com `iptables-persistent`.

## Resultado

Os clientes Linux e Windows recebem IP da POOL DHCP do servidor, usam `192.168.69.1` como gateway e têm acesso à Internet, mesmo depois de reiniciar o servidor.

## Ficheiros

Em [`configs/`](configs/):

- `50-cloud-init.yaml`: configuração de rede (netplan)
- `dhcpd.conf`: configuração do servidor DHCP
- `isc-dhcp-server`: interface em que o DHCP escuta
- `rules.v4`: regras de NAT guardadas

---
Pedro Ribeiro · T0134569 · C. CISEG PL 1026
