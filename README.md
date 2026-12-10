# Dashboard de Análise de Vendas

Dashboard em Power BI com as vendas de 2025 de uma empresa fictícia, feito para a gestão acompanhar faturamento, lucro e margem por mês, produto, categoria, região, canal de venda e vendedor.

![Visão geral](Prints%20Dashboard/01-Vis%C3%A3o-Geral.png)

## Objetivo

Reunir em um só painel o que a gestão precisa acompanhar. O dashboard responde a 10 perguntas de negócio:

| # | Pergunta de negócio | Onde o dashboard responde |
|---|---|---|
| 1 | Qual foi o faturamento total no período? | Cartão **Faturamento Total** |
| 2 | Quantos pedidos foram realizados? | Cartão **Total de Pedidos** |
| 3 | Quantas unidades foram vendidas? | Cartão **Quantidade Vendida** |
| 4 | Qual foi o ticket médio por pedido? | Cartão **Ticket Médio** |
| 5 | Quais produtos geraram maior faturamento? | Página **Produtos**: ranking dos 10 maiores e tabela com os 15 produtos |
| 6 | Qual categoria vendeu mais? | Visão geral: faturamento e margem por categoria |
| 7 | Qual região teve melhor desempenho? | Visão geral: faturamento por região |
| 8 | Como o faturamento evoluiu mês a mês? | Visão geral: faturamento mensal, margem mensal e pedidos mensais |
| 9 | Qual canal de venda teve maior participação? | Visão geral: gráfico de pizza por canal |
| 10 | Qual foi o lucro estimado das vendas? | Cartões **Lucro** e **Margem (%)** |

## Ferramentas

Power BI Desktop · DAX · Excel

## Dados

Base fictícia, de jan a dez/2025: 600 pedidos, 13 colunas, 15 produtos, 4 categorias, 5 regiões, 3 canais de venda e 6 vendedores.

A planilha `base_venda.xlsx` tem três abas (Vendas, Dicionário de Dados e Perguntas de Negócio). O dashboard usa a aba **Vendas**.

> Os dados são fictícios e foram criados apenas para fins de estudo e portfólio.

## Modelo de dados

![Modelo de dados](Prints%20Dashboard/05-Modelo-de-dados.png)

O modelo tem três tabelas:

- **Vendas:** tabela fato, com uma linha por pedido.
- **Calendário:** tabela de datas (Ano, Date, Mês Nome e Nº Mês). Permite filtrar por período e ordenar os meses de janeiro a dezembro, e não em ordem alfabética.
- **_Medidas:** tabela só com as medidas DAX, para mantê-las organizadas.

**Relação Vendas × Calendário:** é de muitos para um (`*` → `1`). A coluna **Data** da tabela Vendas se liga à coluna **Date** da tabela Calendário, e o filtro vai do Calendário para as Vendas. Assim, ao escolher um mês, todas as medidas passam a considerar só os pedidos daquele mês.

A coluna **Mês Nome** é classificada pela coluna **Nº Mês**. Sem isso, o Power BI ordena os nomes em ordem alfabética (abril, agosto, dezembro...).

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

> As fórmulas usam `;` como separador (padrão do Power BI em português). No Power BI em inglês, troque por `,`.

### Faturamento Total

Valor das vendas: quantidade × preço unitário, já com o desconto de cada venda aplicado.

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

### Quantidade Vendida

Soma das unidades vendidas.

```dax
Quantidade Vendida =
SUM(Vendas[Quantidade])
```

### Ticket Médio

Faturamento médio por pedido.

```dax
Ticket Médio =
DIVIDE(
    [Faturamento Total];
    [Total de Pedidos];
    0
)
```

### Custo Total

Quantidade × custo unitário. O desconto **não** entra nesse cálculo: ele reduz o que o cliente paga, mas não o que a empresa gastou para comprar o produto.

```dax
Custo Total =
SUMX(
    Vendas;
    Vendas[Quantidade] *
    Vendas[Custo Unitário]
)
```

### Lucro

Faturamento Total menos Custo Total. É um lucro estimado: considera só o custo dos produtos vendidos, sem impostos, frete ou outras despesas.

```dax
Lucro =
[Faturamento Total] - [Custo Total]
```

### Margem (%)

De cada R$ 100 vendidos, quanto sobra como lucro. O `DIVIDE` evita erro quando o denominador é zero.

```dax
Margem (%) =
DIVIDE(
    [Lucro];
    [Faturamento Total];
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

## O dashboard

São três páginas. As páginas **Visão geral** e **Produtos** têm os filtros de Região, Mês, Categoria e Canal de Venda.

### Visão geral

KPIs (faturamento, lucro, custo, margem, pedidos, ticket médio e unidades), evolução mensal de faturamento, margem e pedidos, e a divisão por canal, categoria e região.

Faturamento por produto e por vendedor, mais uma tabela com faturamento, quantidade, lucro e margem de cada um dos 15 produtos.

### Produtos

Faturamento por produto e por vendedor, mais uma tabela com faturamento, quantidade, lucro e margem de cada um dos 15 produtos.

![Produtos](Prints%20Dashboard/02-Produtos.png)

### Principais insights

Página de texto com as conclusões da análise e os pontos de atenção.

![Principais insights](Prints%20Dashboard/03-Insights.png)

### Filtros aplicados

Exemplo com Região = Centro-Oeste e Categoria = Informática: todos os KPIs e gráficos se recalculam (R$ 123,25 mil de faturamento, margem de 25,86% e 36 pedidos).

![Dashboard com filtros aplicados](Prints%20Dashboard/04-Filtro-Aplicado.png)

## Principais insights

1. Informática e Eletrônicos concentram 82% do faturamento (R$ 777 mil), mas têm as menores margens, em torno de 27%.
2. Acessórios vendem pouco, mas rendem muito: são só 6,7% do faturamento, com margem de 48,6%, cerca de 1,8 vez a das categorias líderes.
3. O Notebook Pro 14 sozinho responde por 26% do faturamento, com a menor margem entre os produtos (23,3%). Junto com o Smartphone X, soma 44% das vendas.
4. As vendas variam muito ao longo do ano. Dezembro (R$ 132,7 mil) e junho (R$ 124,7 mil) são os melhores meses. Fevereiro, março e setembro ficam em torno de R$ 50 mil ou menos, e dezembro vende quase 3 vezes mais que setembro.
5. O Sudeste concentra 43% do faturamento. O e-commerce lidera entre os canais (41%), seguido da loja física (37%) e das vendas corporativas (22%), com margens parecidas, entre 29,0% e 29,5%.
6. Diego Alves lidera as vendas (R$ 186,2 mil, 19,6% do total). Fernanda Costa tem o menor volume (R$ 115,9 mil), mas margem acima da média.

### Pontos de atenção

Hipóteses a investigar, que os dados sozinhos não confirmam:

- Avaliar se vender mais acessórios junto aos produtos principais aumentaria a margem geral.
- Entender por que setembro cai tanto e planejar ações para os meses fracos.

## O que este projeto demonstra

- Modelagem de dados com tabela fato, tabela Calendário e relação de um para muitos.
- Medidas em DAX (`SUMX`, `DISTINCTCOUNT`, `DIVIDE`) que reaproveitam outras medidas.
- Visualização de dados: KPIs, gráficos de colunas, barras, linha e pizza, tabela e segmentações.
- Análise de negócio: transformar números em conclusões e perguntas para a gestão.

## Como abrir o projeto

1. Baixe o arquivo `base_de_vendas.pbix` e a planilha `base_venda.xlsx`.
2. Abra o `.pbix` no Power BI Desktop.
3. Se o Power BI pedir, atualize o caminho da planilha: **Transformar dados** → **Configurações da fonte de dados** → **Alterar origem**, e selecione o `base_venda.xlsx` salvo no seu computador.

Para ver o dashboard sem instalar o Power BI, abra a versão em PDF: [base_de_vendas.pdf](base_de_vendas.pdf).

## Autor

**Marcio Eduardo**

- LinkedIn: https://www.linkedin.com/in/SEU-PERFIL
- GitHub: [Coelho-dev99](https://github.com/Coelho-dev99)
- Currículo: https://coelho-dev99.github.io/Curriculo/
