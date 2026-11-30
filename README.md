Dashboard de Análise de Vendas

Dashboard em Power BI com as vendas de 2025 de uma empresa fictícia, feito para a gestão acompanhar faturamento, lucro e margem por mês, produto, categoria, região, canal de venda e vendedor. 

Objetivo.

Reunir em um só painel o que a gestão precisa acompanhar. O dashboard responde a 10 perguntas de negócio:

Qual foi o faturamento total no período?
Quantos pedidos foram realizados?
Quantas unidades foram vendidas?
Qual foi o ticket médio por pedido?
Quais produtos geraram maior faturamento?
Qual categoria vendeu mais?
Qual região teve melhor desempenho?
Como o faturamento evoluiu mês a mês?
Qual canal de venda teve maior participação?
Qual foi o lucro estimado das vendas?

## Ferramentas
Power BI Desktop · DAX · Excel

## Dados
Base fictícia, de jan a dez/2025: 600 pedidos, 13 colunas, 15 produtos,
4 categorias, 5 regiões, 3 canais de venda e 6 vendedores.

Modelo de dados

O modelo tem três tabelas:

Vendas: tabela fato, com uma linha por pedido.
Calendário: tabela de datas (Ano, Date, Mês Nome e Nº Mês). Permite filtrar e ordenar os meses corretamente.
_Medidas: tabela só com as medidas DAX, para mantê-las organizadas.

Relação Vendas × Calendário: é de muitos para um (* → 1). A coluna Data de Vendas se liga à coluna Date de Calendário, e o filtro vai do Calendário para as Vendas. Assim, ao escolher um mês, todas as medidas passam a considerar só os pedidos daquele mês.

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

### Tabela Calendário
Tabela de datas usada na relação com Vendas.

```dax
Calendário =
ADDCOLUMNS(
    CALENDAR(DATE(2025; 1; 1); DATE(2025; 12; 31));
    "Ano"; YEAR([Date]);
    "Nº Mês"; MONTH([Date]);
    "Mês Nome"; FORMAT([Date]; "mmmm")
)

```

O dashboard

São três páginas, todas com os filtros de Região, Mês, Categoria e Canal de Venda.

Visão geral — KPIs (faturamento, lucro, custo, margem, pedidos, ticket médio e unidades), evolução mensal de faturamento, margem e pedidos, e a divisão por canal, categoria e região.

Visão geral

Produtos — faturamento por produto e por vendedor, mais uma tabela com faturamento, quantidade, lucro e margem de cada um dos 15 produtos.

Produtos

Principais insights — página de texto com as conclusões da análise e os pontos de atenção.

Principais insights

Filtros aplicados — exemplo com Região = Centro-Oeste e Categoria = Informática: todos os KPIs e gráficos se recalculam (R$ 123,25 mil de faturamento, margem de 25,86% e 36 pedidos).

Filtros aplicados

Principais insights
Informática e Eletrônicos concentram 82% do faturamento (R$ 777 mil), mas têm as menores margens, em torno de 27%.
Acessórios vendem pouco, mas rendem muito: são só 6,7% do faturamento, com margem de 48,6%, cerca de 1,8 vez a das categorias líderes.
O Notebook Pro 14 sozinho responde por 26% do faturamento, com a menor margem entre os produtos (23,3%). Junto com o Smartphone X, soma 44% das vendas.
As vendas variam muito ao longo do ano. Dezembro (R$ 132,7 mil) e junho (R$ 124,7 mil) são os melhores meses. Fevereiro, março e setembro ficam em torno de R$ 50 mil ou menos, e dezembro vende quase 3 vezes mais que setembro.
O Sudeste concentra 43% do faturamento. O e-commerce lidera entre os canais (41%), seguido da loja física (37%) e das vendas corporativas (22%), com margens parecidas, entre 29,0% e 29,5%.
Diego Alves lidera as vendas (R$ 186,2 mil, 19,6% do total). Fernanda Costa tem o menor volume (R$ 115,9 mil), mas margem acima da média.

Como abrir o projeto
Baixe o arquivo base de vendas.pbix e a planilha base_venda.xlsx.
Abra o .pbix no Power BI Desktop.
Se o Power BI pedir, atualize o caminho da planilha em Transformar dados.

Para ver o dashboard sem instalar o Power BI, abra a versão em PDF: base de vendas.pdf.

Autor

Marcio Eduardo LinkedIn: https://github.com/Coelho-dev99 · GitHub: Coelho-dev99 · https://coelho-dev99.github.io/Curriculo/
