# 05 — Hostname e Resolução Local de Nomes (`/etc/hosts`)

Este documento detalha a padronização dos nomes de host (*hostnames*) nas máquinas virtuais do **Grupo 6**, a configuração persistente do nome do sistema por meio do `hostnamectl` e a estruturação da resolução local de nomes no arquivo `/etc/hosts` utilizando o bloco compartilhado em **`configs/hosts`**.

---

## 1. Fundamentação: Identificação de Hosts e Ordem de Resolução no Linux

Em ambientes de rede corporativos e de laboratório, endereços IPv4 identificam interfaces na camada de rede, enquanto **nomes de host (*hostnames*)** e **FQDNs (*Fully Qualified Domain Names*)** fornecem identificação legível para administração remota, registros de auditoria (*logs*) e serviços.

### 1.1. Ordem de Resolução de Nomes (`/etc/nsswitch.conf`)

No Ubuntu Server, o mecanismo *Name Service Switch* (`/etc/nsswitch.conf`) define a linha `hosts: files dns`. Essa ordem instrui o sistema operacional a consultar primeiro o arquivo local **`/etc/hosts`** (`files`) antes de enviar consultas externas aos servidores DNS configurados no Netplan.

Em redes de laboratório sem um servidor DNS autoritativo dedicado para o domínio interno (`grupo6.bsi-26-2.maceio.lab`), o `/etc/hosts` garante que todas as máquinas virtuais traduzam nomes completos e *aliases* curtos para seus respectivos endereços IPv4 estáticos de forma imediata e determinística.

### 1.2. Padrão de Nomenclatura do Grupo 6

Cada máquina virtual segue a convenção hierárquica `<grupo>-<estacao>-<vm>.grupo6.bsi-26-2.maceio.lab`:
* **Identificador do grupo:** `g6` (Grupo 6);
* **Estação física hospedeira:** `pc1` até `pc4`;
* **Instância da máquina virtual:** `vm1` ou `vm2`;
* **Domínio do laboratório:** `grupo6.bsi-26-2.maceio.lab`.

---

## 2. Configuração Persistente do Hostname com `hostnamectl`

O utilitário `hostnamectl` (integrado ao `systemd`) consulta e altera o nome estático do host (`Static hostname`), atualizando `/etc/hostname` e o parâmetro ativo do kernel sem exigir reinicialização imediata.

```bash
hostnamectl
hostname
sudo hostnamectl set-hostname g0-pc1-vm1.grupo0.bsi-26-2.maceio.lab
hostname
