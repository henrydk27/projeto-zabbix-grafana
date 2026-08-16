# Zabbix + Grafana Lab

Laboratório de estudos de infraestrutura, Linux, monitoramento e observabilidade.

## Arquitetura

- **Host:** Windows Server 2025
- **Virtualização:** Hyper-V
- **VM:** Ubuntu Server 24.04 LTS
- **IP da VM:** `192.168.0.78`
- **Banco:** MariaDB
- **Monitoramento:** Zabbix Server + Zabbix Agent 2
- **Web:** Apache2 + PHP
- **Dashboards:** Grafana

```text
Windows Server 2025
        │
      Hyper-V
        │
        ▼
Ubuntu Server 24.04
192.168.0.78
        │
 ┌──────┼────────┐
 ▼      ▼        ▼
Zabbix MariaDB  Grafana
Server
 │
Agent 2
```

## 1. Preparação do Ubuntu

Atualização do sistema:

```bash
sudo apt update
sudo apt upgrade -y
```

Ferramentas básicas:

```bash
sudo apt install wget curl gnupg -y
```

Verificação da rede:

```bash
ip addr
```

IP utilizado:

```text
192.168.0.78/24
```

## 2. MariaDB

Instalação:

```bash
sudo apt install mariadb-server mariadb-client -y
```

Ativação:

```bash
sudo systemctl enable --now mariadb
```

Verificação:

```bash
sudo systemctl status mariadb
```

Acesso:

```bash
sudo mysql
```

Banco utilizado pelo Zabbix:

```text
zabbix
```

Usuário:

```text
zabbix
```

Verificação:

```sql
SHOW DATABASES;
```

Em MariaDB 10.11, a consulta utilizada para verificar usuários foi:

```sql
SELECT User, Host FROM mysql.global_priv;
```

## 3. Repositório Zabbix

O laboratório utiliza o repositório oficial do Zabbix 7.4 para Ubuntu 24.04.

```bash
wget https://repo.zabbix.com/zabbix/7.4/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest+ubuntu24.04_all.deb
sudo apt update
```

## 4. Zabbix Server

Componentes utilizados:

```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent2 -y
```

Componentes:

| Componente | Função |
|---|---|
| Zabbix Server | Monitoramento e processamento |
| Zabbix Agent 2 | Coleta de métricas |
| Zabbix Frontend | Interface web |
| Apache2 | Servidor web |
| PHP | Backend do frontend |
| MariaDB | Banco de dados |

Configuração principal:

```text
/etc/zabbix/zabbix_server.conf
```

Parâmetros:

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=SENHA_DO_BANCO
```

> Nunca publicar senhas reais no GitHub.

## 5. Zabbix Agent 2

Arquivo:

```text
/etc/zabbix/zabbix_agent2.conf
```

Ativação:

```bash
sudo systemctl enable --now zabbix-agent2
```

Verificação:

```bash
sudo systemctl status zabbix-agent2
```

Teste:

```bash
sudo zabbix_agent2 -t agent.ping
```

Resultado esperado:

```text
agent.ping [t|1]
```

## 6. Apache2 e PHP

Apache:

```bash
sudo apt install apache2 -y
```

Verificação:

```bash
sudo systemctl status apache2
```

PHP e extensões verificadas:

```bash
php -m | grep -E 'mysqli|mysqlnd|pdo_mysql'
```

Extensões utilizadas:

```text
mysqli
mysqlnd
pdo_mysql
```

A interface web do laboratório foi validada através de:

```text
http://192.168.0.78
```

O frontend do Zabbix foi configurado para utilizar:

```text
Database: zabbix
User: zabbix
Host: localhost
```

## 7. Grafana

O Grafana utiliza o repositório APT oficial.

Chave GPG:

```bash
sudo mkdir -p /etc/apt/keyrings

wget -q -O - https://apt.grafana.com/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/grafana.gpg
```

Repositório:

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
```

Atualização:

```bash
sudo apt update
```

Instalação:

```bash
sudo apt install grafana -y
```

Ativação:

```bash
sudo systemctl enable --now grafana-server
```

Verificação:

```bash
sudo systemctl status grafana-server
```

Acesso:

```text
http://192.168.0.78:3000
```

## 8. Status do laboratório

### Infraestrutura

- [x] Windows Server 2025
- [x] Hyper-V
- [x] Ubuntu Server 24.04
- [x] IP `192.168.0.78`
- [x] Rede funcionando

### Banco

- [x] MariaDB
- [x] Banco `zabbix`
- [x] Usuário `zabbix`
- [x] Conexão validada

### Zabbix

- [x] Repositório oficial
- [x] Zabbix Server
- [x] Zabbix Agent 2
- [x] Apache2
- [x] PHP
- [x] Frontend web
- [x] Conexão com MariaDB

### Grafana

- [x] Repositório oficial
- [x] Chave GPG
- [x] Grafana instalado
- [x] Serviço configurado
- [ ] Integração com Zabbix
- [ ] Dashboards
- [ ] Alertas

## 9. Próximas etapas

### Zabbix

- Configurar hosts
- Validar coleta do Agent 2
- Aplicar templates
- Monitorar CPU
- Monitorar memória
- Monitorar disco
- Monitorar rede
- Criar triggers
- Criar alertas

### Grafana

- Acessar a interface
- Configurar datasource do Zabbix
- Criar dashboards
- Criar painéis de CPU, memória, disco e rede
- Configurar alertas
- Criar dashboard executivo

## 10. Objetivo profissional

Este laboratório demonstra conhecimentos práticos em:

- Linux
- Ubuntu Server
- Hyper-V
- Virtualização
- Administração de servidores
- MariaDB
- Apache
- PHP
- Zabbix
- Zabbix Agent 2
- Grafana
- Monitoramento
- Observabilidade
- Troubleshooting
- Administração de serviços Linux
- APT e repositórios
- GPG
- Infraestrutura

O projeto faz parte da preparação prática para atuação em **Cloud, DevOps, infraestrutura e monitoramento**.

## 11. Segurança

Não publicar no GitHub:

- Senhas
- Tokens
- Chaves privadas
- Credenciais
- Arquivos `.env` com dados reais
- Strings de conexão contendo senhas

Use placeholders:

```text
DBPassword=SUA_SENHA_AQUI
```

## Referências

- [Documentação oficial do Zabbix](https://www.zabbix.com/documentation/)
- [Documentação oficial do Grafana](https://grafana.com/docs/)
- [Repositório APT oficial do Grafana](https://apt.grafana.com/)

## Licença

Projeto criado para fins de estudo, laboratório e portfólio técnico.
