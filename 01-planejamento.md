nejamento da Infraestrutura do Grupo 6

Este documento registra o planejamento de endereçamento IPv4, nomenclatura (hostnames e FQDNs), distribuição de máquinas virtuais, contas de usuários, resolução estática de nomes (`/etc/hosts`) e topologia lógica/física do **Grupo 6** da turma `bsi-26-2` (IFAL — Campus Maceió).

---

## 1. Parâmetros Gerais da Sub-rede

* **Número do Grupo:** `6`
* **Domínio do Grupo:** `grupo6.bsi-26-2.maceio.lab`
* **Bloco de Rede Alocado:** `192.168.26.96/28`
* **Máscara de Sub-rede:** `255.255.255.240` (`/28`)
* **Endereço de Rede:** `192.168.26.96`
* **Endereço de Broadcast:** `192.168.26.111`
* **Faixa de Hosts Utilizáveis:** `192.168.26.97` a `192.168.26.110` (14 endereços válidos)
* **Endereços Utilizados pelas VMs:** `192.168.26.97` a `192.168.26.104` (8 endereços)
* **Gateway Padrão / DNS Externo:** Não configurados (rede isolada de laboratório em camada 2 via switch físico)

---

## 2. Tabela de Endereçamento e Nomenclatura das VMs

| PC Físico | Integrante Responsável | Nome da VM (Apelido) | Hostname Completo (FQDN) | Endereço IPv4 | Máscara |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC 1** | Lucas Gabriel da Silva Souza | `g6-pc1-vm1` | `g6-pc1-vm1.grupo6.bsi-26-2.maceio.lab` | `192.168.26.97` | `/28` (`255.255.255.240`) |
| **PC 1** | Lucas Gabriel da Silva Souza | `g6-pc1-vm2` | `g6-pc1-vm2.grupo6.bsi-26-2.maceio.lab` | `192.168.26.98` | `/28` (`255.255.255.240`) |
| **PC 2** | Matheus Henrique Ferreira Pimentel | `g6-pc2-vm1` | `g6-pc2-vm1.grupo6.bsi-26-2.maceio.lab` | `192.168.26.99` | `/28` (`255.255.255.240`) |
| **PC 2** | Matheus Henrique Ferreira Pimentel | `g6-pc2-vm2` | `g6-pc2-vm2.grupo6.bsi-26-2.maceio.lab` | `192.168.26.100` | `/28` (`255.255.255.240`) |
| **PC 3** | Jean Marcos Correia da Silva | `g6-pc3-vm1` | `g6-pc3-vm1.grupo6.bsi-26-2.maceio.lab` | `192.168.26.101` | `/28` (`255.255.255.240`) |
| **PC 3** | Jean Marcos Correia da Silva | `g6-pc3-vm2` | `g6-pc3-vm2.grupo6.bsi-26-2.maceio.lab` | `192.168.26.102` | `/28` (`255.255.255.240`) |
| **PC 4** | Guilherme de Oliveira Pontes Pinto | `g6-pc4-vm1` | `g6-pc4-vm1.grupo6.bsi-26-2.maceio.lab` | `192.168.26.103` | `/28` (`255.255.255.240`) |
| **PC 4** | Guilherme de Oliveira Pontes Pinto | `g6-pc4-vm2` | `g6-pc4-vm2.grupo6.bsi-26-2.maceio.lab` | `192.168.26.104` | `/28` (`255.255.255.240`) |

---

## 3. Planejamento de Usuários do Sistema

Todas as 8 máquinas virtuais possuem a conta administrativa padrão e as contas individuais dos 4 integrantes do grupo, permitindo acesso remoto autenticado via SSH entre quaisquer nós:

| Conta / Login | Nome Completo | Perfil / Grupo |
| :--- | :--- | :--- |
| `administrador` | Administrador do Sistema | Conta administrativa (`sudo`) |
| `lucas.souza` | Lucas Gabriel da Silva Souza | Integrante — PC 1 |
| `matheus.pimentel` | Matheus Henrique Ferreira Pimentel | Integrante — PC 2 |
| `jean.silva` | Jean Marcos Correia da Silva | Integrante — PC 3 |
| `guilherme.pinto` | Guilherme de Oliveira Pontes Pinto | Integrante — PC 4 |

---

## 4. Bloco Padronizado do `/etc/hosts`

Para garantir a resolução local de nomes (tanto pelo apelido curto quanto pelo FQDN) sem depender de servidor DNS, o bloco abaixo foi planejado para compor o arquivo `/etc/hosts` de todas as 8 VMs (e salvo em [`configs/hosts`](configs/hosts)):

```text
# Rede do grupo 6 - grupo6.bsi-26-2.maceio.lab
192.168.26.97 g6-pc1-vm1.grupo6.bsi-26-2.maceio.lab g6-pc1-vm1
192.168.26.98 g6-pc1-vm2.grupo6.bsi-26-2.maceio.lab g6-pc1-vm2
192.168.26.99 g6-pc2-vm1.grupo6.bsi-26-2.maceio.lab g6-pc2-vm1
192.168.26.100 g6-pc2-vm2.grupo6.bsi-26-2.maceio.lab g6-pc2-vm2
192.168.26.101 g6-pc3-vm1.grupo6.bsi-26-2.maceio.lab g6-pc3-vm1
192.168.26.102 g6-pc3-vm2.grupo6.bsi-26-2.maceio.lab g6-pc3-vm2
192.168.26.103 g6-pc4-vm1.grupo6.bsi-26-2.maceio.lab g6-pc4-vm1
192.168.26.104 g6-pc4-vm2.grupo6.bsi-26-2.maceio.lab g6-pc4-vm2
