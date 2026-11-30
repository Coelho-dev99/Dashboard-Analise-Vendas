# Dashboard de Análise de Vendas

Projeto de vendas anual de uma empresa fictícia.( Não são dados reais), intuito de mostrar a evolução de uma empresa com base em suas vendas durante o período de 2025, levando em consideração o faturamento total da empresa, utilizando comparação de cada mês do ano, aonde pode ser filtrado por categorias, meses e localidade, sendo assim possível verificar margem de lucro e de gasto para cada produto ou categoria.  

![Visão geral](Prints/01-Visão-Geral.png)


## Ferramentas
Power BI Desktop · DAX · Excel

## Dados
Base fictícia, de jan a dez/2025: 600 pedidos, 13 colunas, 15 produtos,
4 categorias, 5 regiões, 3 canais de venda e 6 vendedores.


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
Valor das vendas: quantidade × preço unitário, já com desconto aplicado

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
Conta os pedidos diferentes, sem repetir o mesmo código. 

```dax
Total de Pedidos = 
DISTINCTCOUNT(Vendas[Pedido])
```

### Custo Total
Quantidade x Custo Unitário, ele reduz o que o cliente paga, não o que a empresa gastou. 

```dax
Custo Total = 
SUMX(
    Vendas;
    Vendas[Quantidade] *
    Vendas[Custo Unitário]
)
```

### Lucro
Faturamento Total - Custo Total, Valor gerado é o lucro total. 

```dax
Lucro = 
    [Faturamento Total] - [Custo Total]
```

### Margem(%)
De cada 100% vendidos, quanto sobra como lucro. O DIVIDE evita erro quando o denominador é igual a zero. 

```dax
Margem (%) = 
DIVIDE( 
    [Lucro] ; 
    [Faturamento Total] ; 
    0 
    )
```

### Quantidade Vendida
Soma das unidade vendidas.

```dax
Quantidade Vendida = 
SUM(Vendas[Quantidade])
```

### Ticket Médio
Faturamento médio por cada pedido. 

```dax
Ticket Médio = 
DIVIDE(
    [Faturamento Total];
    [Total de Pedidos];
    0
)
```
