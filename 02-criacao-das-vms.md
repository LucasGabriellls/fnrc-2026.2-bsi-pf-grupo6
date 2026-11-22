# Criação das Máquinas Virtuais

## 1. Objetivo

Criar uma máquina virtual base com Ubuntu Server 22.04.5 LTS, contendo as configurações e ferramentas necessárias para servir como modelo para as máquinas virtuais dos integrantes do Grupo 6.

## 2. Máquina virtual base

**Nome:** `ubuntu-base`

**Configurações utilizadas:**

| Recurso | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server 22.04.5 LTS |
| Arquitetura | 64 bits |
| Memória RAM durante instalação | 1536 MB |
| Processadores | 1 CPU |
| Disco virtual | 32 GB |
| Tipo de disco | VDI |
| Alocação | Dinamicamente alocado |
| Adaptador de rede | NAT |

## 3. Instalação do sistema operacional

Durante a instalação do Ubuntu Server, foram realizadas as seguintes configurações:

- Idioma do instalador: inglês.
- Layout do teclado: Português (Brasil).
- Configuração de rede inicial por DHCP.
- Particionamento manual utilizando LVM.
- Partição `/boot` de aproximadamente 1 GB em EXT4.
- Volume lógico principal montado em `/`, formatado em EXT4.
- Criação de volume lógico para swap.
- Nome do servidor: `ubuntu-base`.
- Usuário administrador: `administrador`.

O Ubuntu Pro foi ignorado durante a instalação e o serviço OpenSSH Server foi habilitado.

## 4. Atualização e instalação de ferramentas

Com a máquina conectada à internet por meio do adaptador NAT, foram executados:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y net-tools traceroute
```

Esses comandos atualizaram os pacotes do sistema e instalaram ferramentas para diagnóstico e análise de rede.

## 5. Criação dos usuários

Foram criadas contas individuais para os integrantes do grupo:

```bash
for u in matheus.henrique lucas.gabriel jean.marcos guilherme.pontes; do
  sudo useradd -m -s /bin/bash "$u"
  sudo passwd "$u"
done
```

Cada usuário recebeu um diretório pessoal e um shell Bash.

## 6. Script de validação

Foi obtido o script `validacao-pf.sh` disponibilizado pelo projeto de referência:

```bash
URL=https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main
wget $URL/projeto-final/validacao-pf.sh
```

O arquivo foi ajustado para identificar o Grupo 6 e os usuários correspondentes.

As configurações foram alteradas para:

```bash
GRUPO=6

USUARIOS=(
  "matheus.henrique"
  "lucas.gabriel"
  "jean.marcos"
  "guilherme.pontes"
)
```

## 7. Exportação da máquina virtual

Após concluir as configurações, a máquina `ubuntu-base` foi desligada e exportada pelo VirtualBox utilizando a opção **Exportar Appliance**.

Configurações da exportação:

- Formato: OVF 2.0.
- Arquivo: `ubuntu-base.ova`.
- Política de endereços MAC: remover todos os endereços MAC dos adaptadores de rede.
- Arquivo de manifesto: habilitado.
- Inclusão de imagens ISO: desabilitada.

Foi calculado o hash SHA-256 do arquivo exportado para permitir a verificação de sua integridade:

```powershell
Get-FileHash 'CAMINHO\ubuntu-base.ova' -Algorithm SHA256
```

**Hash SHA-256:**

```text
E6FC74BB3A558BE7486084FE9E532080E6997008CDAC7C116727C98076FBA5A4
```

## 8. Disponibilização para o grupo

O arquivo `ubuntu-base.ova` deverá ser compartilhado com os demais integrantes para que possam importar a máquina-base no VirtualBox e realizar as configurações específicas de suas respectivas máquinas virtuais.