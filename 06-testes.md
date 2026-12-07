tes de Rede, Conectividade SSH e Resolução de Nomes

Este documento apresenta os procedimentos executados e os resultados observados nos testes de conectividade IPv4 (`ping`), disponibilidade e acesso remoto (`ssh`) e resolução de nomes no ambiente de máquinas virtuais do **Grupo 6** (`grupo6.bsi-26-2.maceio.lab`, sub-rede `192.168.26.96/28`, endereços úteis de `192.168.26.97` a `192.168.26.104`).

---

## 1. Pré-requisito de Interface e Testes de `ping` (ICMP)

Na máquina virtual **`g6-pc1-vm1`** (`192.168.26.97`), confirmou-se inicialmente que a interface de rede principal `enp0s3` (em modo Bridge no VirtualBox) estava operacional (`UP`) com o endereço IPv4 estático esperado[cite: 10].

![Estado da interface enp0s3 com IP estático 192.168.26.97/28 na VM g6-pc1-vm1](imagens/g6_pc1_vm1_ip_br_addr_enp0s3.png)

A saída de `ip -br addr show enp0s3` na captura **`g6_pc1_vm1_ip_br_addr_enp0s3.png`** mostra a interface `enp0s3` no estado `UP` com o endereço `192.168.26.97/28`, além dos endereços IPv6 configurados na interface[cite: 10].

### 1.1. Teste de alcance por endereço IPv4 (`ping`)

Para validar a conectividade de camada de rede (ICMP Echo Request / Echo Reply) com a segunda VM do primeiro posto (`g6-pc1-vm2`), executou-se o envio de três pacotes:

```bash
ping -c 3 192.168.26.98
