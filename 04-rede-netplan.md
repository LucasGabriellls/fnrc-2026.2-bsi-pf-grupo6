ca em Ponte e IP Estático (`Netplan`)

Este documento apresenta a fundamentação técnica, o planejamento de endereçamento, a configuração e a validação de rede em **Placa em modo Bridge** com **endereçamento IP estático** via **Netplan** para máquinas virtuais Linux (`Ubuntu Server`) no ambiente de laboratório.

---

## 1. Fundamentação: Placa em Ponte (*Bridge*) vs. Outros Modos de Rede em VMs

Em ambientes de virtualização (como o Oracle VirtualBox), a forma como o adaptador de rede da máquina virtual se conecta à rede física ou virtual determina sua visibilidade na rede, a origem do endereçamento e o alcance da comunicação com o hospedeiro (*host*), outras VMs e demais dispositivos da sub-rede.

### 1.1. Funcionamento da Placa em Ponte (*Bridge*)

No modo **Placa em modo Bridge**, o hipervisor cria um acoplamento de Camada 2 (enlace de dados) entre a interface de rede virtual da VM e a interface física ativa do hospedeiro (por exemplo, `Realtek PCIe GbE Family Controller`).

Na prática, esse modo produz os seguintes efeitos arquiteturais:
* **Participação direta no domínio de broadcast/sub-rede local:** a VM passa a comportar-se como um nó independente na mesma rede local física (LAN) do hospedeiro, e não como um processo oculto atrás de tradução de endereços.
* **Identidade própria no nível de enlace:** a interface virtual possui seu próprio endereço MAC (ex.: `08:00:27:d9:ca:e5`), permitindo que switches, roteadores e tabelas ARP identifiquem a VM como um host distinto na rede.
* **Comunicação bidirecional direta:** outros hosts da mesma sub-rede local podem alcançar diretamente a VM (e vice-versa), respeitando regras de *firewall*, roteamento e políticas de rede do ambiente.

### 1.2. Comparação com NAT e Rede Interna

| Característica | NAT (*Network Address Translation*) | Placa em Ponte (*Bridge*) | Rede Interna (*Internal Network*) |
| :--- | :--- | :--- | :--- |
| **Acesso da VM à rede externa / internet** | Sim, via tradução de endereço do *host* | Sim, diretamente pela rede física do *host* | Não, isolada na rede virtual interna |
| **Acesso direto de outros hosts da LAN à VM** | Não por padrão (exige *Port Forwarding*) | Sim, na mesma sub-rede da interface *bridge* | Não, restrito a VMs na mesma rede interna |
| **IP da VM na rede local do laboratório** | Não possui IP próprio na LAN física | Possui endereço na sub-rede da LAN física | Endereço apenas na rede virtual interna |
| **Caso de uso típico** | Acesso simples de saída sem expor a VM na LAN | Laboratórios de rede, servidores de teste e VMs acessíveis na LAN | Comunicação isolada exclusiva entre VMs |

---

## 2. Configuração da Placa em Ponte no VirtualBox (`vbox_rede_bridge_basic.png`)

Para integrar a VM diretamente à rede física do hospedeiro, o **Adaptador 1** foi configurado em **Placa em modo Bridge** conectado à placa de rede física:

![Adaptador 1 configurado em Placa em modo Bridge no VirtualBox](./imagens/vbox_rede_bridge_basic.png)

A imagem **`vbox_rede_bridge_basic.png`** apresenta a janela de configurações da máquina virtual na seção **Rede** (**Adaptador 1**), evidenciando:
* A caixa **Habilitar Placa de Rede** marcada;
* O campo **Ligado a** definido como **Placa em modo Bridge**;
* A interface física selecionada em **Nome** como **Realtek PCIe GbE Family Controller**, ligando a interface virtual da VM diretamente ao segmento de rede física do hospedeiro.

---

## 3. Importância do IP Estático e Configuração no Netplan (`ubuntu_base_nano_netplan_estatico.png`)

Em ambientes de laboratório e infraestrutura, depender exclusivamente de atribuição dinâmica (DHCP) pode gerar mudanças de endereço IP ao longo do tempo ou entre reinicializações/reconexões. Configurar **IP estático** garante previsibilidade de acesso, consistência nos testes e organização quando há mais de uma VM na rede.

No Ubuntu Server, o **Netplan** abstrai a configuração de rede por meio de arquivos declarativos em YAML no diretório `/etc/netplan/` (como `/etc/netplan/00-installer-config.yaml`), gerando a configuração efetiva para o *renderer* selecionado (`networkd`).

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.250/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.1
          - 1.1.1.1
          - 8.8.8.8
