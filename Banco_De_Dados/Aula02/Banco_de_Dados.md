## Aula 02
para verificar as informações do banco de dados, utilizamos o comando:

```bash
pg_lsclusters
```
---
![alt text](image.png)




para acesso, via root, sem senha (SOCKET LOCAL),utilizamos o comando:

```bash
sudo -u postgres psql
```

>Com esse comando, não preciso mostrar quem meu usuario é, o linux já faz a autentificação.

>`\q` retorna ao usuario anterior `\quit`.

Para alteração de senha do usuário Postgres, utilizamos o comando:

```sql
ALTER USER postgres PASSWORD 'nick2509';
```

após alteração da senha, o acesso, via localhost(SOCKET EXTERNO),é feito através do comando:
```bash
sudo psql -h 127.0.0.1 -U postgres
```

Configuração inicias do POSTGRES:
- Para habulitar conexões externas, de outros IPs, foi necessário as seguintes estapas:
1. Navegar até a pasta do POSTGRESQL (`/etc/postgres/18/main/`). 
2. Editar o arquivo `postgresql.conf` através do comando:

```bash
sudo nano postgresql.conf
```
3. Editar a linha listen_adresses = '*';

4.Editar o arquivo pg_hba.conf.

5.Nas últimas, linhas adicionamos as seguintes configuração:

`host all all 0.0.0.0/24 scram-sha-256`
`host all all 10.87.47.0/24 scram-sha-256` 

![alt text](image-1.png)

**Criação de banco de dados**

```mermaid
graph TD
A[(Banco de Dados)]
```

Para criar um Banco de dados, utilizamos o comando:
```sql
CREATE DATABASE Cidades;
```

Para verificar os bancos existentes:
```sql
\l
```