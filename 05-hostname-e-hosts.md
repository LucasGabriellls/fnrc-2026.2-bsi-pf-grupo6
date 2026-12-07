
stname e `/etc/hosts`

Este documento aborda o papel do **hostname** na identificação de máquinas em redes e sistemas Linux, a configuração persistente do nome do host via `hostnamectl` e a resolução local de nomes por meio do arquivo `/etc/hosts`.

---

## 1. Papel do Hostname e Resolução Local de Nomes (`/etc/hosts`)

Em redes de computadores e sistemas operacionais multiusuário/multihost, endereços IP (como `192.168.1.250`) identificam interfaces na rede, enquanto **nomes de host (*hostnames*)** oferecem identificação legível para administradores, serviços, logs e scripts.

* **Hostname (`Static hostname` / `hostname`):** identifica a própria máquina no sistema operacional e na rede (podendo seguir um padrão estruturado de laboratório, grupo, estação/VM e domínio, como `g0-pc1-vm1.grupo0.bsi-26-2.maceio.lab`).
* **Resolução local via `/etc/hosts`:** o arquivo `/etc/hosts` mapeia endereços IP diretamente para nomes de host locais antes ou sem depender de consultas externas a servidores DNS.
* **Importância em laboratório e testes:** permite associar nomes conhecidos aos IPs locais ou estáticos das máquinas (`127.0.0.1` / `127.0.1.1` para o próprio host e IPs da sub-rede para outras máquinas), facilitando testes de conectividade, leitura de logs e independência de resolução externa.

---

## 2. Configuração do Hostname com `hostnamectl`

No Ubuntu Server (`systemd`), o utilitário `hostnamectl` permite inspecionar e alterar o nome do host de forma persistente (atualizando a configuração gerenciada pelo sistema, como `/etc/hostname`), sem exigir edição manual isolada para refletir no kernel e nas próximas inicializações.

```bash
hostnamectl
hostname
sudo hostnamectl set-hostname g0-pc1-vm1.grupo0.bsi-26-2.maceio.lab
hostname
