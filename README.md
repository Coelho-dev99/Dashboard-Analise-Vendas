# Dashboard-Analise-Vendas

## Medidas DAX

| Medida | Pergunta de negócio que responde |
|---|---|
| Faturamento Total | Qual foi o faturamento total no período? |
| Total de Pedidos | Quantos pedidos foram realizados? |
| Quantidade Vendida | Quantas unidades foram vendidas? |
| Ticket Médio | Qual foi o ticket médio por pedido? |
| Custo Total | Quanto custou o que foi vendido? |
| Lucro | Qual foi o lucro estimado das vendas? |
| Margem (%) | Quanto do faturamento virou lucro? |


### Faturamento Total
Receita líquida: quantidade × preço unitário, já com o desconto de cada venda.

```dax
Faturamento Total = 
SUMX(
    Vendas;
    Vendas[Quantidade] *
    Vendas[Preço Unitário] *
    (1 - Vendas[Desconto (%)])
)
```

### Total de Pedidos


```dax
Total de Pedidos = 
DISTINCTCOUNT(Vendas[Pedido]
)
```

### Custo Total


```dax
Custo Total = 
SUMX(
    Vendas;
    Vendas[Quantidade] *
    Vendas[Custo Unitário]
)
```

### Lucro total


```dax
Lucro = 
    [Faturamento Total] - [Custo Total]
```

### Margem (%)


```dax
Margem (%) = 
DIVIDE( 
    [Lucro] ; 
    [Faturamento Total] ; 
    0 
    )
```

### Quantidade Vendida


```dax
Quantidade Vendida = 
SUM(Vendas[Quantidade]
)
```

### Ticket Médio


```dax
Ticket Médio = 
DIVIDE(
    [Faturamento Total];
    [Total de Pedidos];
    0
)
```
