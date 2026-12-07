riação e Gerenciamento dos Usuários dos Integrantes

Este documento registra o provisionamento das contas de usuário e grupos na máquina virtual base (`ubuntu_server`), cobrindo a criação interativa das contas dos integrantes com `adduser`, a verificação em `/etc/passwd`, a criação do grupo `devs` com `groupadd`, a inclusão de membros via `usermod -aG` e a automação em lote (`aluno01` a `aluno20`) com *shell scripts*.

---

## 1. Criação Interativa das Contas dos Integrantes (`adduser`)

Para provisionar as contas individuais dos integrantes com estrutura completa de diretório pessoal e metadados, utilizou-se o comando `sudo adduser <usuario>`. Diferentemente do `useradd`, o `adduser` opera de forma interativa e guiada no Debian/Ubuntu: cria automaticamente o grupo primário com o mesmo nome do usuário, aloca o próximo UID/GID disponível a partir de `1000`, cria `/home/<usuario>`, copia os arquivos base de `/etc/skel`, solicita a senha de acesso e permite registrar o nome completo no campo GECOS.

| Usuário (`login`) | UID / GID | Nome Completo Registrado | Diretório Pessoal | Shell Padrão |
| :--- | :--- | :--- | :--- | :--- |
| `lucas` | `1001` | Lucas Gabriel da Silva Souza | `/home/lucas` | `/bin/bash` |
| `jean` | `1002` | Jean Marcos Correia da Silva | `/home/jean` | `/bin/bash` |
| `guilherme` | `1003` | Guilherme de Oliveira Pontes Pinto | `/home/guilherme` | `/bin/bash` |
| `matheus` | `1004` | Matheus Henrique Ferreira Pimentel | `/home/matheus` | `/bin/bash` |

```bash
sudo adduser lucas
sudo adduser jean
sudo adduser guilherme
sudo adduser matheus
