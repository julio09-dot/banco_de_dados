```sql
-- Cria a tabela "livros"
CREATE TABLE livros(
    -- Identificador único de cada livro
    id SERIAL PRIMARY KEY,

    -- Nome do livro
    nome VARCHAR(100) NOT NULL,

    -- Nome do autor
    autor VARCHAR(100) NOT NULL,

    -- Preço do livro com até 2 casas decimais
    preco DECIMAL(10,2) NOT NULL,

    -- Gênero literário do livro
    genero VARCHAR(100) NOT NULL,

    -- Quantidade de livros disponíveis no estoque
    estoque INTEGER NOT NULL,

    -- Ano em que o livro foi publicado
    ano_publicacao INT NOT NULL
);


-- Insere um livro na tabela
INSERT INTO livros (nome, autor, preco, genero, estoque, ano_publicacao)
VALUES
    -- Livro de romance brasileiro
    ('Dom Casmurro', 'Machado de Assis', 29.90, 'Romance Brasileiro', 45, 1899);


-- Mostra todos os dados dos 10 primeiros livros
SELECT * FROM livros
LIMIT 10;


-- Mostra apenas o nome, autor e preço dos livros
SELECT nome, autor, preco
FROM livros;


-- Mostra os gêneros existentes sem repetir
-- ORDER BY organiza os gêneros em ordem alfabética
SELECT DISTINCT genero
FROM livros
ORDER BY genero;


-- Mostra somente os nomes dos livros
SELECT nome
FROM livros;


-- Mostra os autores sem repetir
-- ORDER BY organiza os autores em ordem alfabética
SELECT DISTINCT autor
FROM livros
ORDER BY autor;


-- Mostra os 5 livros mais caros
-- DESC coloca os preços do maior para o menor
SELECT nome, preco
FROM livros
ORDER BY preco DESC
LIMIT 5;


-- Mostra os 5 livros com menor estoque
-- ASC coloca os valores do menor para o maior
SELECT nome, estoque
FROM livros
ORDER BY estoque ASC
LIMIT 5;


-- Mostra nome e estoque dos livros do gênero Técnico
SELECT nome, estoque
FROM livros
WHERE genero = 'Técnico';


-- Mostra os livros que custam mais de 200 reais
SELECT nome, preco
FROM livros
WHERE preco > 200;


-- Mostra os livros com preço entre 40 e 70 reais
-- BETWEEN inclui os valores 40 e 70
SELECT nome, preco
FROM livros
WHERE preco BETWEEN 40 AND 70;


-- Mostra todos os livros que possuem menos de 5 unidades no estoque
SELECT *
FROM livros
WHERE estoque < 5;


-- Mostra livros publicados antes de 1900
-- A ordenação é do mais antigo para o mais recente
SELECT *
FROM livros
WHERE ano_publicacao < 1900
ORDER BY ano_publicacao ASC;


-- Mostra livros publicados entre 2010 e 2020
-- Exibe somente nome, ano de publicação e gênero
-- A ordenação é do ano mais antigo para o mais recente
SELECT nome, ano_publicacao, genero
FROM livros
WHERE ano_publicacao BETWEEN 2010 AND 2020
ORDER BY ano_publicacao ASC;
```


![alt text](<Captura de tela 2026-08-25 101745.png>)

![alt text](<Captura de tela 2026-08-25 102334.png>)

![alt text](<Captura de tela 2026-08-25 102554.png>)

![alt text](<Captura de tela 2026-08-25 103004.png>)

![alt text](<Captura de tela 2026-08-25 104119.png>)

![alt text](<Captura de tela 2026-08-25 104418.png>)

![alt text](<Captura de tela 2026-08-25 104549.png>)

![alt text](<Captura de tela 2026-08-25 104633.png>)

![alt text](<Captura de tela 2026-08-25 104706.png>)

![alt text](<Captura de tela 2026-08-25 104826.png>)

![alt text](<Captura de tela 2026-08-25 104908.png>)

![alt text](<Captura de tela 2026-08-25 110409.png>)