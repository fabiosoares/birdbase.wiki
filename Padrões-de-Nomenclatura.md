# 📐 Padrões de Nomenclatura

Este documento define os **padrões obrigatórios de nomenclatura** para tabelas, colunas, modelos dbt, métricas e artefatos analíticos do projeto.

O objetivo é garantir **clareza semântica, consistência técnica e escalabilidade** do ecossistema de dados.

---

## 🎯 Princípios Gerais

* Nomes devem ser **autoexplicativos**
* Evitar abreviações ambíguas
* Padronização é **obrigatória**, não opcional
* Preferir clareza a economia de caracteres

---

## 1. Convenções Globais

### 1.1 Formato

| Regra                | Padrão        |
| -------------------- | ------------- |
| Idioma               | **Português** |
| Case                 | `snake_case`  |
| Letras               | Minúsculas    |
| Acentuação           | ❌ Não usar    |
| Caracteres especiais | ❌ Não usar    |

✅ Correto:

```text
id_especie
dt_observacao
qt_individuos
```

❌ Incorreto:

```text
ID-Especie
dataObservação
qtdIndiv
```

---

## 2. Prefixos Padronizados

### 2.1 Tipos de colunas

| Prefixo | Significado        | Exemplo                  |
| ------- | ------------------ | ------------------------ |
| `id_`   | Identificador      | `id_especie`             |
| `cd_`   | Código             | `cd_iucn`                |
| `nm_`   | Nome               | `nm_especie`             |
| `ds_`   | Descrição          | `ds_habitat`             |
| `dt_`   | Data               | `dt_observacao`          |
| `hr_`   | Hora               | `hr_observacao`          |
| `qt_`   | Quantidade         | `qt_individuos`          |
| `vl_`   | Valor numérico     | `vl_area_km2`            |
| `pc_`   | Percentual         | `pc_cobertura_florestal` |
| `is_`   | Booleano           | `is_ameacada`            |
| `tp_`   | Tipo/Classificação | `tp_habitat`             |
| `sg_`   | Sigla              | `sg_pais`                |

---

## 3. Tabelas e Modelos Analíticos

### 3.1 Prefixos por camada (dbt)

| Camada        | Prefixo | Exemplo                     |
| ------------- | ------- | --------------------------- |
| Staging       | `stg_`  | `stg_especies`              |
| Intermediária | `int_`  | `int_especies_enriquecidas` |
| Dimensão      | `dim_`  | `dim_especies`              |
| Fato          | `fat_`  | `fat_observacoes`           |
| Agregada      | `agg_`  | `agg_observacoes_mensais`   |

---

### 3.2 Regras para nomes de tabelas

* Substantivo no **plural**
* Representar claramente o conteúdo
* Evitar termos genéricos

✅ Correto:

```text
dim_especies
fat_observacoes
agg_conservacao_por_pais
```

❌ Incorreto:

```text
dados_especie
tabela1
info_aves
```

---

## 4. Colunas de Identificação

### 4.1 Chaves primárias

* Sempre no formato: `id_<entidade>`

```text
id_especie
id_localidade
```

---

### 4.2 Chaves estrangeiras

* Mesmo nome da chave primária referenciada

```text
id_especie
id_localidade
```

---

## 5. Datas e Períodos

### 5.1 Datas simples

* Usar `dt_`

```text
dt_observacao
dt_extincao
```

---

### 5.2 Datas derivadas

| Campo   | Exemplo      |
| ------- | ------------ |
| Ano     | `nr_ano`     |
| Mês     | `nr_mes`     |
| Dia     | `nr_dia`     |
| Ano-Mês | `nr_ano_mes` |

---

## 6. Métricas e Indicadores

### 6.1 Quantitativos

```text
qt_individuos
qt_especies_ameacadas
```

---

### 6.2 Valores e índices

```text
vl_area_habitat
vl_indice_risco
```

---

## 7. Flags e Booleanos

### 7.1 Padrão obrigatório

* Sempre começar com `is_`
* Sem negação no nome

✅ Correto:

```text
is_ameacada
is_endemica
```

❌ Incorreto:

```text
flag_ameaca
nao_ameacada
```

---

## 8. Campos de Classificação (Tipos)

### 8.1 Tipos enumerados

* Usar `tp_` + descrição

```text
tp_habitat
tp_dieta
tp_status_conservacao
```

---

### 8.2 Campos descritivos associados

* Usar `ds_` para descrição textual

```text
tp_habitat = 'F'
ds_habitat = 'Floresta'
```

---

## 9. Siglas e Domínios Controlados

### 9.1 Uso de siglas

* Apenas quando amplamente conhecidas
* Sempre documentadas no Dicionário de Dados

```text
sg_iucn
sg_pais
```

---

## 10. dbt – Arquivos e Pastas

### 10.1 Arquivos SQL

* Mesmo nome do modelo
* Sem sufixos técnicos desnecessários

```text
dim_especies.sql
fat_observacoes.sql
```

---

### 10.2 YAML

* Nome igual ao modelo ou domínio

```text
dim_especies.yml
fat_observacoes.yml
```

---

## 11. Anti-padrões (NÃO FAZER)

❌ Misturar idiomas
❌ Abreviações não documentadas
❌ Colunas genéricas (`valor1`, `campo_x`)
❌ Prefixos inconsistentes
❌ Booleanos sem `is_`

---

## 12. Checklist de Validação

Antes de criar ou alterar um campo, valide:

* [ ] Nome em português e snake_case
* [ ] Prefixo correto
* [ ] Sem ambiguidade semântica
* [ ] Consistente com o Dicionário de Dados
* [ ] Documentado no YAML/dbt docs

---

## 📌 Referências

* Analytics Engineering Best Practices
* dbt Documentation Guidelines
* ISO 11179 (Metadata)

---

Se desejar, posso:

* Ajustar o padrão para **outro idioma**
* Criar um **validador automático (SQLFluff/dbt tests)**
* Adaptar exemplos especificamente ao **BirdBase**
