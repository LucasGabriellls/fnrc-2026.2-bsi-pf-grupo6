riação das VMs e Instalação do Ubuntu Server

Este documento descreve a criação da máquina virtual matriz no Oracle VirtualBox, as especificações de hardware virtual, a instalação limpa do **Ubuntu Server 22.04.5 LTS** com particionamento LVM, o ajuste fino de memória RAM para execução simultânea, a exportação da imagem base (`ubuntu-base.ova`) e a criação das 8 máquinas virtuais do **Grupo 6** (`g6-pc1-vm1` até `g6-pc4-vm2`).

---

## 1. Especificações de Hardware Virtual

Para permitir tanto uma instalação fluida quanto a execução simultânea das máquinas virtuais em laboratório sem esgotar a memória física dos hospedeiros, adotou-se a seguinte configuração:

| Parâmetro | Configuração na Instalação (`ubuntu_server`) | Configuração Operacional (VMs Clonadas) |
| :--- | :--- | :--- |
| **Sistema Operacional** | Ubuntu Server 22.04.5 LTS (64-bit) | Ubuntu Server 22.04.5 LTS (64-bit) |
| **Memória RAM** | `1536 MB` (1,5 GB) | `549 MB` (ajustada após teste de boot) |
| **Processador (vCPU)** | `1 vCPU` | `1 vCPU` |
| **Armazenamento Virtual** | `32,00 GB` (VDI dinamicamente alocado) | `32,00 GB` (Linked Clone VDI) |
| **Particionamento** | GPT + LVM (`ubuntu-vg`: `/` 29 GB, `swap` 2 GB, `/boot` 1 GB) | Herdado da imagem base |
| **Adaptador de Rede 1** | NAT (durante instalação e pacotes) | Placa em Ponte (*Bridge Adapter*) |

---

## 2. Criação da Máquina Virtual Matriz no VirtualBox

1. No Oracle VirtualBox, criou-se a VM `ubuntu_server` apontando para a imagem ISO `ubuntu-22.04.5-live-server-amd64.iso`, desmarcando a opção de instalação desassistida (*Unattended Installation*) para realizar o particionamento manualmente:

   ![Criação da VM no VirtualBox](imagens/pc1_virtualbox_criar_vm.png)

2. Definiu-se inicialmente `1536 MB` de memória base e `1 vCPU`:

   ![Configuração de Hardware Virtual](imagens/pc1_virtualbox_hardware.png)

3. Criou-se um disco rígido virtual no formato **VDI** com capacidade máxima de `32,00 GB` dinamicamente alocado:

   ![Configuração do Disco Virtual VDI](imagens/pc1_virtualbox_disco.png)

---

## 3. Instalação do Ubuntu Server 22.04.5 LTS

Durante o assistente de instalação (*Subiquity*), foram aplicadas as seguintes definições:

1. **Idioma e Teclado:** Idioma do instalador em *English* e layout de teclado configurado para *Portuguese (Brazil)*.
2. **Tipo de Instalação:** Seleção do pacote padrão **Ubuntu Server**.
3. **Rede e Espelho:** Interface `enp0s3` configurada via DHCP (NAT) para acesso aos repositórios oficiais (`http://archive.ubuntu.com/ubuntu/`), sem proxy.
4. **Particionamento Personalizado com LVM:** Criação de partição `/boot` de `1,000 GB` (`ext4`), volume físico LVM de `30,997 GB` atribuído ao grupo de volumes `ubuntu-vg`, volume lógico `ubuntu-lv` de `29,000 GB` montado em `/` (`ext4`) e volume lógico `swap-lv` de `1,996 GB`:

   ![Resumo do Particionamento LVM](imagens/ubuntu_base_particionamento_lvm.png)

5. **Perfil Administrativo:** Criação do usuário administrativo inicial `administrador`:

   ![Configuração do Perfil Administrador](imagens/ubuntu_base_perfil_admin.png)

6. **Serviço SSH:** Habilitação da instalação do **OpenSSH Server** com autenticação por senha ativada para permitir o gerenciamento remoto entre as VMs:

   ![Configuração do OpenSSH Server](imagens/ubuntu_base_openssh.png)

7. **Conclusão e Atualização Inicial:** Após o término da instalação e reinicialização do sistema (removendo a mídia ISO), realizou-se o primeiro login com o usuário `administrador` e a atualização da lista de pacotes (`sudo apt-get update`):

   ![Conclusão da Instalação](imagens/ubuntu_base_instalacao_concluida.png)

   ![Primeiro Login e Update](imagens/ubuntu_base_update_poweroff.png)

---

## 4. Ajuste Fino de Memória RAM (`549 MB`)

Após a instalação, reduziu-se a memória RAM da VM para `512 MB` visando economizar recursos. No entanto, durante a inicialização do kernel, ocorreu erro de falta de memória na descompressão do `initrd` (`Kernel panic - not syncing: System is deadlocked on memory`).

Elevou-se então a memória base para **`549 MB`**, garantindo inicialização estável com margem suficiente para o sistema e serviços de rede:

![Ajuste de Memória RAM para 549 MB](imagens/ubuntu_base_ajuste_ram_549mb.png)

Com a VM iniciada em `549 MB`, validou-se o consumo de memória e a ativação da partição Swap de `2,0 GiB` através do comando `free -h`:

```bash
free -h
