A seguir está um **Guia de Estilo SQL** completo, em **Markdown**, adequado para Wiki do GitHub e alinhado a práticas de **analytics engineering / dbt**.

Você pode salvar diretamente como `Guia-Estilo-SQL.md`.

---

# 📐 Guia de Estilo SQL

Este guia define os **padrões obrigatórios e recomendados** para escrita de SQL no projeto, com foco em **legibilidade, consistência, manutenibilidade e performance**.

Ele se aplica a:

* Modelos dbt (`models/`)
* Views e tabelas analíticas
* Queries de apoio documentadas na Wiki

---

## 🎯 Objetivos

* Garantir SQL **fácil de ler e revisar**
* Reduzir ambiguidade e erros lógicos
* Facilitar manutenção e onboarding
* Padronizar contribuições do time

---

## 1. Convenções Gerais

### 1.1 Keywords SQL

* **Sempre em MAIÚSCULAS**
* Inclui: `SELECT`, `FROM`, `WHERE`, `JOIN`, `CASE`, `WHEN`, `END`, etc.

```sql
SELECT
    id_especie
FROM dim_especies
```

❌ Incorreto:

```sql
select id_especie from dim_especies
```

---

### 1.2 Identificadores (tabelas e colunas)

* Sempre em **snake_case**
* Sempre em **minúsculas**
* Evitar abreviações ambíguas

✅ Correto:

```sql
id_especie
dt_observacao
qtd_individuos
```

❌ Incorreto:

```sql
IdEspecie
dataObs
qtd
```

---

## 2. Estrutura da Query

### 2.1 Ordem obrigatória das cláusulas

```sql
SELECT
FROM
JOIN
WHERE
GROUP BY
HAVING
QUALIFY
ORDER BY
```

---

### 2.2 Quebra de linhas

* **Uma coluna por linha**
* **Uma cláusula por bloco**
* Vírgula **no final da linha**, não no início

```sql
SELECT
    id_especie,
    nm_especie,
    categoria_iucn
FROM dim_especies
```

---

## 3. CTEs (Common Table Expressions)

### 3.1 Uso obrigatório de CTEs

* Proibido SQL monolítico complexo
* Cada CTE deve ter **responsabilidade única**
* Nome da CTE deve descrever o que ela representa

```sql
WITH especies_validas AS (
    SELECT
        id_especie,
        nm_especie
    FROM raw_especies
    WHERE is_ativa = true
)
SELECT *
FROM especies_validas
```

---

### 3.2 Nomeação de CTEs

| Tipo           | Prefixo |
| -------------- | ------- |
| Staging        | `stg_`  |
| Intermediária  | `int_`  |
| Agregação      | `agg_`  |
| Enriquecimento | `enr_`  |

```sql
WITH stg_especies AS (...),
     enr_especies AS (...)
```

---

## 4. JOINs

### 4.1 Tipos de JOIN

* Sempre explicitar o tipo: `INNER JOIN`, `LEFT JOIN`
* `LEFT JOIN` é o padrão analítico

```sql
LEFT JOIN dim_especies e
    ON f.id_especie = e.id_especie
```

---

### 4.2 Condições de JOIN

* Cada condição em nova linha
* `ON` alinhado ao `JOIN`

```sql
LEFT JOIN dim_localidades l
    ON f.id_localidade = l.id_localidade
   AND l.is_ativa = true
```

---

## 5. Alias

### 5.1 Alias de tabelas

* Sempre usar alias
* Usar o próprio nome da tabela

```sql
FROM birdbase_gold.fat_observacoes fat_observacoes
LEFT JOIN birdbase_gold.dim_especies fat_observacoes
```

---

### 5.2 Alias de colunas

* Obrigatório quando:

  * Usar funções
  * Criar métricas
  * Padronizar nomes

```sql
COUNT(*) AS qtd_observacoes
```

---

## 6. CASE WHEN

### 6.1 Estrutura padrão

```sql
CASE
    WHEN categoria_iucn = 'CR' THEN 'Criticamente Ameaçada'
    WHEN categoria_iucn = 'EN' THEN 'Em Perigo'
    ELSE 'Outros'
END AS ds_status_conservacao
```

* `CASE` sempre em bloco
* `ELSE` obrigatório (mesmo que seja `ELSE null`)

---

## 7. Filtros (WHERE)

### 7.1 Regras

* Um filtro por linha
* Usar parênteses para lógica composta
* Evitar `WHERE 1=1`

```sql
WHERE
    dt_observacao >= '2020-01-01'
    AND categoria_iucn IN ('CR', 'EN')
```

---

## 8. Agregações

### 8.1 GROUP BY

* Preferir nomes explícitos (não `GROUP BY 1, 2`)
* Ordem igual ao `SELECT`

```sql
GROUP BY
    id_especie,
    categoria_iucn
```

---

## 9. Nulls e Booleanos

### 9.1 Nulls

* Sempre usar `IS NULL` / `IS NOT NULL`

```sql
WHERE dt_extincao IS NULL
```

---

### 9.2 Booleanos

* Nunca comparar com string
* Preferir `= true` apenas se necessário

```sql
WHERE is_ativa = true
```

---

## 10. Comentários

### 10.1 Comentários obrigatórios

* Em regras de negócio
* Em cálculos não triviais
* Em exceções

```sql
-- Considera apenas observações validadas por especialistas
WHERE is_validada = true
```

---

## 11. dbt – Regras Específicas

### 11.1 Uso de `ref()` e `source()`

* Nunca referenciar tabelas diretamente

```sql
FROM {{ ref('dim_especies') }}
LEFT JOIN {{ source('raw', 'observacoes') }}
```

---

### 11.2 Configuração no topo do arquivo

```sql
{{ config(
    materialized = 'table',
    tags = ['fat', 'conservacao']
) }}
```

---

## 12. Anti-padrões (NÃO FAZER)

❌ `SELECT *` em modelos finais
❌ SQL excessivamente aninhado
❌ JOIN sem critério claro
❌ Lógica de negócio sem comentário
❌ Abreviações obscuras

---

## 13. Checklist de Revisão (PR)

Antes de aprovar uma query, verifique:

* [ ] Keywords em MAIÚSCULAS
* [ ] Uma coluna por linha
* [ ] CTEs bem nomeadas
* [ ] JOINs explícitos
* [ ] Comentários em regras de negócio
* [ ] Compatível com dbt (`ref`, `source`)

---

## 📌 Referências

* dbt Style Guide
* SQLFluff
* Analytics Engineering Playbook
