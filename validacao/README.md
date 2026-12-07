utomatizada do Ambiente (`validacao-pf.sh`)

Este documento apresenta o procedimento de execução, os parâmetros configurados e os resultados obtidos na validação automatizada das máquinas virtuais do **Grupo 6** por meio do script institucional **`validacao-pf.sh`** (*Validação do Projeto Final – Fundamentos de Redes de Computadores, BSI 2026.02*).

---

## 1. Estrutura e Parâmetros do Script `validacao-pf.sh`

O script `validacao-pf.sh` realiza uma auditoria completa na máquina virtual em que é executado, verificando de forma automatizada seis eixos principais de configuração:

1. **Endereçamento IPv4 e interface de rede:** valida o IP estático atribuído à interface `enp0s3` dentro da sub-rede `192.168.26.96/28` (`192.168.26.97` a `192.168.26.104`).
2. **Identidade do host (`hostname`):** confere o *hostname* estático e o FQDN no domínio `grupo6.bsi-26-2.maceio.lab`.
3. **Resolução local de nomes (`/etc/hosts`):** verifica o mapeamento de todas as 8 VMs do grupo.
4. **Usuários e permissões:** valida a existência da conta administrativa (`administrador`) e dos usuários dos integrantes do grupo com diretório `/home` e shell `/bin/bash`.
5. **Serviço SSH:** verifica se o daemon `sshd` está ativo (`active`) e escutando na porta `22/TCP`.
6. **Conectividade entre as VMs:** testa alcance via ICMP (`ping`) e disponibilidade da porta `22/TCP` (SSH) entre a máquina local e todas as demais VMs do grupo.

![Configuração dos parâmetros do Grupo 6 no script validacao-pf.sh](imagens/g6_pc1_vm1_script_validacao_pf.png)

A imagem **`g6_pc1_vm1_script_validacao_pf.png`** registra o arquivo `validacao-pf.sh` aberto no editor `GNU nano 6.2` na VM `g6-pc1-vm1`, evidenciando o bloco `CONFIGURAÇÃO DO GRUPO` ajustado para o projeto:
* **`GRUPO=6`** e **`TURMA="bsi-26-2"`**, definindo automaticamente o domínio `grupo6.bsi-26-2.maceio.lab` e a faixa de endereçamento útil de `192.168.26.97` a `192.168.26.104`;
* **`USUARIOS=( "lucas.souza" "matheus.pimentel" "jean.silva" "guilherme.pinto" )`** e **`ADMIN="administrador"`**;
* **`IFACE="enp0s3"`**, correspondendo à interface de rede configurada em modo Bridge no VirtualBox.

---

## 2. Execução do Script e Resultados Obtidos

Conforme instruído no cabeçalho do script, a validação foi executada com privilégios de superusuário na VM `g6-pc1-vm1` (`192.168.26.97`), redirecionando simultaneamente a saída para o terminal e para o arquivo de registro local via `tee`:

```bash
sudo bash validacao-pf.sh | tee "validacao-\$(hostname -s).txt"
