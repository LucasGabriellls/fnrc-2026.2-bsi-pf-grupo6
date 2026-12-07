onfiguração Netplan (`configs/netplan/g6-pc1-vm1.yaml`)

Este documento regista a configuração de rede estática aplicada na máquina virtual **`g6-pc1-vm1`** do **Grupo 6** (`grupo6.bsi-26-2.maceio.lab`) por meio do Netplan, bem como a impossibilidade de exportar o ficheiro `.yaml` da VM para a máquina física.

---

## 1. Parâmetros de Rede Configurados no Netplan

O ficheiro ativo `/etc/netplan/00-installer-config.yaml` define a configuração da interface de rede principal da VM gerida pelo `networkd`.

![Ficheiro /etc/netplan/00-installer-config.yaml aberto no nano na VM g6-pc1-vm1](imagens/g6_pc1_vm1_netplan_00_installer_config.png)

A captura **`g6_pc1_vm1_netplan_00_installer_config.png`** apresenta o conteúdo do ficheiro:
* **Versão e backend:** `version: 2` com `renderer: networkd`
* **Interface:** `enp0s3` (em modo Bridge no VirtualBox)
* **DHCP IPv4:** `dhcp4: false` (endereçamento estático)
* **Endereço IPv4 e máscara:** `192.168.26.97/28` (primeiro endereço útil do bloco do Grupo 6)

---

## 2. Limitação na Exportação do Ficheiro para a Máquina Física

Embora a configuração esteja ativa na VM e corresponda ao padrão esperado para o ficheiro `configs/netplan/g6-pc1-vm1.yaml` no repositório, **não foi possível exportar o ficheiro da VM para a máquina física**.

Devido às mesmas restrições de transferência entre a máquina virtual em modo texto e o host físico (sem acesso SSH a partir do host, sem envio direto ao GitHub a partir da VM, sem cópia direta de texto da janela para a área de transferência e sem montagem funcional da pasta compartilhada no convidado), o ficheiro `.yaml` não pôde ser copiado para `configs/netplan/` no computador, ficando a evidência registada pela captura de tela do terminal.
