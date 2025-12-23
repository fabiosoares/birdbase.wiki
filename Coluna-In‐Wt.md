## 🪱 Campo `in_wt` — Peso da dieta de invertebrados

O campo **`in_wt`** representa a **proporção ou peso relativo** de **invertebrados** (como insetos, moluscos, crustáceos etc.) na **dieta total da espécie**.  
Os valores normalmente indicam **percentuais ou valores padronizados** (de 0 a 10) que expressam **a importância relativa desse tipo de alimento** na dieta.

---

### 🔢 Significado geral dos valores

| Valor | Interpretação | Descrição |
|-----|---------------|-----------|
| 0 | Nenhum consumo | A espécie não consome invertebrados. |
| 1–9 | Consumo variável | A espécie consome invertebrados em diferentes proporções, de menor (1) a maior (9) importância relativa. |
| 10 | Dieta quase exclusiva | A dieta é predominantemente invertebrada (insetívora). |
| 0,01; 0,05; etc. | Traço mínimo | Indica ocorrência ocasional ou residual de invertebrados na dieta. |
| T | Traço (“Trace”) | Representa um valor muito pequeno, mas presente, menor do que o mínimo registrado numericamente — ou seja, um consumo traço, não quantificável, mas existente. |

---

### 📊 Dica para análises

Em análises numéricas, o valor **`T`** costuma ser **convertido para um valor muito baixo**, como:

```python
# Exemplo em Python
df['in_wt'] = df['in_wt'].replace('T', 0.001).astype(float)
````

Isso evita perda de informação ao converter a coluna para valores numéricos.