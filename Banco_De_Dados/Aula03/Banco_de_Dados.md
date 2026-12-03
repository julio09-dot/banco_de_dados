## 
Para apagar um banco de dados utilizamos o comando:

```sql
DROP DATABASE cidades;
```

>Não esquecer do ; 

---

**Modelagem do banco de dados**

```mermaid
erDiagram
PRODUTOS{
    int id PK "Gerado automaticamente"
    varchar nome "Nome do Produto"
    numeric valor "Preço do produto em R$"
    int estoque "Irá amazenar a quantidade de produtos no estoque"
}  
```

Após modelar, iremos executar as etapas de criação e inserção de dados.
---
Para criar a primeira tabela, usamos os comandos:
```sql
CREATE TABLE produtos(
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome varchar(100) NOT NULL,
    valor NUMERIC(10,0) NOT NULL, 
    estoque INT NOT NULL DEFAULT 0 
);
```
Para consultar a tabala, usamos o comando:
```sql
SELECT * FROM MaioresCidades;
```
Para inserir dados na tabela:
```sql
INSERT INTO produtos(nome,valor,estoque)
VALUES('Caneta',1.50,100);
```