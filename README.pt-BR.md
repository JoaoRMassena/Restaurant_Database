# Restaurant Database

[Read in English](README.md)

Um pequeno schema PostgreSQL para avaliações de restaurantes: duas tabelas no schema `avas`, dados de exemplo e um trigger que renumera os IDs das avaliações após cada exclusão. Foi meu primeiro projeto com banco relacional, feito no pgAdmin 4.

## Diagrama entidade-relacionamento

O diagrama segue `restaurant_database.sql` coluna por coluna. Todas as colunas aceitam NULL, exceto as chaves primárias, porque o script não declara `NOT NULL`.

```mermaid
erDiagram
    RESTAURANTES {
        bigint id_r PK
        varchar nome "VARCHAR(50)"
        varchar local_ "VARCHAR(50), cidade"
        integer preco "nivel de preco"
    }
    AVALIACOES {
        bigint id_a PK
        bigint id_r FK "REFERENCES avas.RESTAURANTES(id_r)"
        varchar nome "VARCHAR(50), nome de quem avaliou"
        text avaliacao "texto da avaliacao"
        integer estrelas "estrelas"
    }
    RESTAURANTES |o--o{ AVALIACOES : "recebe avaliacoes"
```

As duas tabelas ficam no schema `avas` (`avas.restaurantes`, `avas.avaliacoes`).

## O que existe no repositório

- `restaurant_database.sql`: cria o schema `avas`, as duas tabelas com chaves primária e estrangeira, 5 restaurantes e 5 avaliações como dados de exemplo, e a função de trigger `atualizar_id_avaliacoes`, com um trigger `AFTER DELETE ... FOR EACH STATEMENT` em `avas.AVALIACOES`. Após uma exclusão, a função reescreve cada `id_a` para que voltem a ser `1..n`.
- `test_restaurant.sql`: um script manual com dois `SELECT`, dois `UPDATE` e um `DELETE`. Não tem asserções, então é uma demonstração, não um teste.
- `restaurant_logic.pgerd`: um modelo ER exportado de uma ferramenta estilo pgAdmin (JSON). Ele **não** bate com o SQL. Veja "Limites".

## Consultas de exemplo

Executadas sobre os dados de exemplo, logo após `restaurant_database.sql` e antes de `test_restaurant.sql` alterar os dados. Os resultados vêm da execução no PostgreSQL 16.4 (veja "Como foi verificado").

Média de estrelas e quantidade de avaliações por restaurante:

```sql
SELECT r.nome, r.local_ AS cidade, r.preco, ROUND(AVG(a.estrelas), 1) AS media, COUNT(a.id_a) AS avaliacoes
FROM avas.RESTAURANTES r
LEFT JOIN avas.AVALIACOES a ON a.id_r = r.id_r
GROUP BY r.id_r, r.nome, r.local_, r.preco
ORDER BY media DESC NULLS LAST, r.id_r;
```

| nome        | cidade   | preco | media | avaliacoes |
|-------------|----------|-------|-------|------------|
| Outback     | Salvador | 5     | 5.0   | 1          |
| McDonalds   | Ilhéus   | 3     | 4.0   | 1          |
| LosPampas   | Ilhéus   | 4     | 4.0   | 2          |
| McDonalds   | Salvador | 3     | 3.0   | 1          |
| BurguerKing | Salvador | 3     | NULL  | 0          |

Avaliações e média de estrelas por cidade:

```sql
SELECT r.local_ AS cidade, COUNT(a.id_a) AS avaliacoes, ROUND(AVG(a.estrelas), 2) AS media
FROM avas.AVALIACOES a
JOIN avas.RESTAURANTES r ON r.id_r = a.id_r
GROUP BY r.local_
ORDER BY avaliacoes DESC, cidade;
```

| cidade   | avaliacoes | media |
|----------|------------|-------|
| Ilhéus   | 3          | 4.00  |
| Salvador | 2          | 4.00  |

Restaurantes sem nenhuma avaliação:

```sql
SELECT r.id_r, r.nome, r.local_
FROM avas.RESTAURANTES r
WHERE NOT EXISTS (SELECT 1 FROM avas.AVALIACOES a WHERE a.id_r = r.id_r)
ORDER BY r.id_r;
```

| id_r | nome        | local_   |
|------|-------------|----------|
| 5    | BurguerKing | Salvador |

## Como rodar

Com PostgreSQL 16 (ou o Query Tool do pgAdmin 4), em um banco que você possa recriar:

1. Execute `restaurant_database.sql`.
2. Opcionalmente execute `test_restaurant.sql`. Ele altera dados: atualiza duas linhas e exclui a avaliação 3, depois do que o trigger renumera as avaliações restantes.

## Como foi verificado

- Executado no PGlite 0.2.17 (PostgreSQL 16.4 compilado para WebAssembly, em memória, em uma pasta temporária fora deste repositório). Nada foi instalado no sistema.
- `restaurant_database.sql` roda sem erros.
- `test_restaurant.sql` falhou como estava escrito: `syntax error at or near "UPDATE"`. As duas linhas `UPDATE` não tinham `;` final. Isso está corrigido neste branch, em um commit separado.
- Depois da correção, cada comando de `test_restaurant.sql` roda. O `DELETE` de `id_a = 3` renumera as avaliações; o trigger também foi checado à parte excluindo `id_a = 1`, que deixou os `id_a` em `1..4`.
- Não verificado: um servidor PostgreSQL local real e o pgAdmin 4.

## Limites

- O trigger reescreve chaves primárias a cada exclusão (um `UPDATE` por avaliação restante). Qualquer referência externa a `id_a` quebra. Uma sequence ou coluna identity não reaproveita IDs e é a escolha usual.
- Não há `CHECK` em `estrelas` (sem faixa de 1 a 5), nem `NOT NULL` nas colunas de dados, nem chave única em restaurantes, nem regra `ON DELETE`: excluir um restaurante que tem avaliações falha.
- `test_restaurant.sql` é um script de demonstração, não uma suíte de testes.
- `restaurant_logic.pgerd` diverge do SQL:
  - as tabelas estão no schema `public`, com nomes `Restaurantes` e `Avaliacoes`, e não em `avas`;
  - a coluna se chama `local`, e não `local_`;
  - `id_r(FK)` aparece marcada como chave primária em `Avaliacoes`, mas a lista de restrições do próprio arquivo só tem `id_a`;
  - marca todas as colunas como `NOT NULL` e com identity, o que o SQL não faz.
  O diagrama acima segue o SQL. O arquivo `.pgerd` foi mantido sem alterações.
- Os dados de exemplo incluem primeiros nomes de quem avaliou.
- Licença: **pendente** (não escolhida pelo dono).

## Metadados propostos para o repositório (não aplicados)

- Descrição: `PL/pgSQL restaurant review schema with sample data and a renumbering trigger`
- Topics: `postgresql`, `plpgsql`, `sql`, `database-schema`, `triggers`
