# Preparação do Dataset
## 🧹 Remoção de linhas com `tp_categoria_conservacao` igual a 'NÃO ESPECIFICADO'

```python
df_cleaned = df[df['tp_categoria_conservacao'] != 'NÃO ESPECIFICADO']
df_cleaned.head()
```