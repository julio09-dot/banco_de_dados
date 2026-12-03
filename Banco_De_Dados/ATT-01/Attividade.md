**Modelagem do banco de dados**

```mermaid
erDiagram
MAIORES_CIDADES{
    int id PK "Gerado automaticamente"
    varchar nome "Nome da Cidade"
    varchar nome "Nome do País"
    int estoque "Irá amazenar a quantidade da população nas cidades"
}  
```
Após modelar, iremos executar as etapas de criação e inserção de dados.
---
Para criar a primeira tabela, usamos os comandos:
```sql
CREATE TABLE MaioresCidades(
     id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     nome_da_cidade VARCHAR(100) NOT NULL,
     pais VARCHAR(100) NOT NULL,
     populacao INT NOT NULL
);
```
Para consultar a tabala, usamos o comando:
```sql
SELECT * FROM produtos;
```
Para inserir dados na tabela:
```sql
INSERT INTO MaioresCidades(nome_da_cidade, pais, populacao)
VALUES
('Tóquio', 'Japão', 37194000),
```
![alt text](image.png)
