l — Fundamentos de Redes de Computadores (BSI 2026.2)

**Repositório:** `https://github.com/LucasGabriellls/fnrc-2026.2-bsi-pf-grupo6`  
**Instituição:** Instituto Federal de Alagoas (IFAL) — Campus Maceió  
**Curso:** Bacharelado em Sistemas de Informação (BSI) — Turma `bsi-26-2`  
**Professor:** Alaelson de Castro Jatobá Neto (`alaelson`)  
**Grupo:** Grupo 6  

---

## Integrantes do Grupo e Distribuição de Máquinas

| Integrante | Login Linux | PC | Máquinas Virtuais (VMs) | Endereços IPv4 (`/28`) |
| :--- | :--- | :--- | :--- | :--- |
| **Lucas Gabriel da Silva Souza** | `lucas.souza` | PC 1 | `g6-pc1-vm1` / `g6-pc1-vm2` | `192.168.26.97` / `192.168.26.98` |
| **Matheus Henrique Ferreira Pimentel** | `matheus.pimentel` | PC 2 | `g6-pc2-vm1` / `g6-pc2-vm2` | `192.168.26.99` / `192.168.26.100` |
| **Jean Marcos Correia da Silva** | `jean.silva` | PC 3 | `g6-pc3-vm1` / `g6-pc3-vm2` | `192.168.26.101` / `192.168.26.102` |
| **Guilherme de Oliveira Pontes Pinto** | `guilherme.pinto` | PC 4 | `g6-pc4-vm1` / `g6-pc4-vm2` | `192.168.26.103` / `192.168.26.104` |

---

## Resumo da Infraestrutura de Rede

* **Domínio do Grupo:** `grupo6.bsi-26-2.maceio.lab`
* **Bloco de Endereçamento:** `192.168.26.96/28` (Máscara `255.255.255.240`, hosts utilizáveis de `.97` a `.110`, broadcast `.111`)
* **Faixa Alocada às VMs:** `192.168.26.97` a `192.168.26.104`
* **Modo de Rede no VirtualBox:** Placa em Ponte (*Bridge Adapter*) conectada à interface Ethernet física do laboratório (rede isolada sem gateway padrão nem DNS externo)
* **Sistema Operacional:** Ubuntu Server 22.04.5 LTS (imagem base enxuta `ubuntu-base.ova` com particionamento LVM e OpenSSH Server)

---

## Documentação da Implementação

1. **[01-planejamento.md](01-planejamento.md)** — Plano de endereçamento IPv4 (`/28`), nomenclatura (hostnames e FQDNs), lista de usuários, bloco `/etc/hosts` e topologia do Grupo 6.
2. **[02-criacao-das-vms.md](02-criacao-das-vms.md)** — Especificações de hardware virtual, instalação limpa do Ubuntu Server 22.04 LTS com LVM, preparação e exportação da imagem base (`ubuntu-base.ova`) e clonagem vinculada.
3. **[03-usuarios.md](03-usuarios.md)** — Criação e validação das contas administrativas e dos usuários individuais (`nome.sobrenome`) em todas as 8 VMs.
4. **[04-rede-netplan.md](04-rede-netplan.md)** — Configuração do adaptador de rede em modo Placa em Ponte (*Bridge*) no VirtualBox e endereçamento IPv4 estático via Netplan (`/etc/netplan/00-installer-config.yaml`).
5. **[05-hostname-e-hosts.md](05-hostname-e-hosts.md)** — Definição de hostnames/FQDNs (`hostnamectl`), renovação de `machine-id` e chaves SSH nas VMs clonadas, e mapeamento de resolução local em `/etc/hosts`.
6. **[06-testes.md](06-testes.md)** — Evidências dos testes de conectividade (`ping`), resolução local de nomes (`getent hosts`), acesso remoto (`ssh`) entre os PCs e execução do script oficial `validacao-pf.sh`.

---

## Arquivos de Configuração, Validação e Evidências

* **[configs/](configs/)** — Arquivos de configuração utilizados na infraestrutura:
  * [`configs/hosts`](configs/hosts) — Bloco padronizado do `/etc/hosts` aplicado nas 8 VMs.
  * [`configs/netplan/`](configs/netplan/) — Arquivos YAML do Netplan (`g6-pc1-vm1.yaml` até `g6-pc4-vm2.yaml`).
* **[validacao/](validacao/)** — Relatórios gerados pela execução do script `validacao-pf.sh` em cada máquina virtual (`validacao-g6-pc1-vm1.txt` até `validacao-g6-pc4-vm2.txt`).
* **[imagens/](imagens/)** — Capturas de tela comprovando a topologia, configuração no VirtualBox, interfaces de rede e testes de comunicação.
