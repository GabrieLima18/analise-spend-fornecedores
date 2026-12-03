# Spend analysis: performance de fornecedores

Análise de 714 pedidos de compra de 5 fornecedores (jan/2022 a jan/2024), feita em Python (pandas) e apresentada em um dashboard de duas páginas no Power BI.

**Pergunta de negócio:** onde a empresa gasta mais, com quais fornecedores, e quais fornecedores entregam pior em qualidade e aderência à política de compras?

**Ferramentas:** Python (pandas), Power BI, Kaggle e GitHub.

> **Aviso:** a base é simulada. Por isso, o valor do projeto está no método e na forma de ler os números, não nos fornecedores em si.

## Prévia do dashboard

![Página 1: performance de fornecedores](pagina1_performance.png)

![Página 2: evolução e detalhes](pagina2_evolucao.png)

Versão em PDF: [dashboard_compras.pdf](dashboard_compras.pdf)

## Principais resultados

| Indicador | Valor |
|---|---|
| Spend total (pedidos válidos) | 41,78 mi |
| Saving negociado | 8,0% |
| Lead time médio | 10,71 dias |
| Índice de defeitos (média por pedido) | 6,94% |
| Pedidos fora da política | 17,6% |

- **Spend pulverizado:** cada fornecedor responde por entre 16,9% e 22,0% do spend. Nenhum tem dependência crítica.
- **Lead time sem diferença relevante:** a média por fornecedor fica entre 10 e 11.3 dias.
- **Delta_Logistics é o ponto de atenção:** 14,5% de defeitos (o melhor fornecedor, Alpha_Inc, tem 2,4%) e 38,7% dos pedidos fora da política (o melhor, Epsilon_Group, tem 2,0%). Também tem o menor saving (7,7%). Ele aparece como o pior nos dois indicadores em todas as cinco categorias.
- **Beta_Supplies tem o maior saving (8,4%)**, mas o segundo pior índice de defeitos (9,8%) e de pedidos fora da política (24,6%). Olhar só o preço esconderia este problema.
- **Nenhum fornecedor compensa a qualidade pior com preço melhor.**

## Recomendação

Convidar o Delta para uma reunião, apresentando os números do scorecard e fechando um plano de ação com meta e prazo para melhoria de desempenho (por exemplo, índice de defeitos abaixo de um valor acordado em um período definido). Se não houver melhora e a categoria não for crítica para a operação, abrir um BID para substituição. Como as quatro alternativas já fornecem volume em todas as categorias, a troca é viável. Em Raw Materials, onde o Delta tem 1,78 mi de spend, o plano de ação deve vir antes de qualquer troca. Antes de mover volume para os fornecedores de melhor qualidade, é preciso validar capacidade de atendimento, informação que a base simulada não nos traz.

## Sobre os dados

- **Fonte:** [Procurement KPI Analysis Dataset](https://www.kaggle.com/datasets/shahriarkabir/procurement-kpi-analysis-dataset), no Kaggle. 
- **Tamanho:** 777 pedidos e 11 colunas (PO_ID, Supplier, Order_Date, Delivery_Date, Item_Category, Order_Status, Quantity, Unit_Price, Negotiated_Price, Defective_Units, Compliance).
- **Período:** jan/2022 a jan/2024. Moeda não informada.
- Dados originais não incluídos neste repositório

## Método

1. **Conhecer os dados:** formato, tipos de coluna e valores vazios (87 pedidos sem data de entrega e 136 sem registro de defeitos).
2. **Limpar:**
   - Converti datas de texto para data e criei o lead time (entrega menos pedido).
   - Um pedido com prazo negativo foi ignorado só no cálculo de prazo, sem apagar a linha.
   - Valores vazios **não** foram tratados como zero: ficam fora dos cálculos que dependem deles.
   - Retirei os 63 pedidos cancelados, que não geram gasto, restando 714 pedidos válidos.
3. **Analisar:** spend, saving, lead time, índice de defeitos e aderência à política, por fornecedor, categoria e mês.
4. **Validar:** conferi os números do Power BI contra os do Python em cada etapa.
5. **Apresentar:** dashboard em duas páginas. A página 1 traz o resumo e a conclusão. A página 2 traz a evolução mensal, o status dos pedidos e o scorecard de fornecedores.

## Limitações

- Base simulada e pequena (777 pedidos, cerca de 29 por mês), projeto para praticar conhecimentos técnicos e lógicos.
- Cruzar mês com fornecedor deixa poucos pedidos em cada combinação, então taxas por mês não sustentam conclusões.
- Jan/2024 é um mês parcial e foi excluído dos gráficos mensais.
- A base não informa capacidade dos fornecedores, nem qual regra da política foi descumprida.
- Os cortes usados para destacar em vermelho (índice de defeitos a partir de 10 e pedidos fora da política a partir de 30%) são escolha do autor.
- A comparação mostra que os mesmos fornecedores vão mal em defeitos e em política. Não prova que um problema causa o outro.

## Glossário

| Termo | O que significa neste projeto |
|---|---|
| **Spend** | Valor pago nos pedidos: quantidade × preço negociado. Considera só pedidos válidos. |
| **Saving negociado (%)** | Economia obtida na negociação: (preço de tabela − preço negociado) × quantidade, dividida pelo spend a preço de tabela. |
| **Lead time** | Dias entre a data do pedido e a data de entrega. Só entram pedidos com as duas datas e prazo coerente (sem valor negativo). |
| **Índice de defeitos (%)** | Unidades defeituosas ÷ quantidade do pedido, em média por pedido. Só entram pedidos com inspeção registrada. |
| **Pedidos fora da política (%)** | Percentual de pedidos marcados como não conformes (Compliance = "No"). |
| **Pedidos válidos** | Todos os pedidos, exceto os cancelados (714 de 777). |
| **Pedidos entregues / Entrega parcial / Aguardando entrega** | Status do pedido: entregue por completo (560), entregue em parte (73) e ainda sem nenhuma entrega (81). |
| **Scorecard de fornecedores** | Tabela que reúne os indicadores de cada fornecedor lado a lado. |
| **Spend pulverizado** | Gasto distribuído entre vários fornecedores, sem dependência crítica de nenhum. |
| **MRO** | Manutenção, reparo e operação: itens de apoio à produção e à estrutura. |
| **BID** | Concorrência entre fornecedores (cotação formal) para renegociar ou substituir um fornecedor. |

## Estrutura do repositório

```
analise-spend-fornecedores/
├── README.md
├── data-analytics-compras.ipynb   (notebook da análise em Python)
├── dashboard_compras.pbix         (dashboard no Power BI)
├── dashboard_compras.pdf          (dashboard em PDF)
├── pagina1_performance.png        (print da página 1)
├── pagina2_evolucao.png           (print da página 2)
├── compras_limpo.csv              (base limpa usada no Power BI)
└── resumo_fornecedores.csv        (scorecard por fornecedor)
```

## Como reproduzir

1. Abra `data-analytics-compras.ipynb` no Kaggle ou no Jupyter. O dataset original não está neste repositório: baixe pelo link da seção "Sobre os dados".
2. Abra `dashboard_compras.pbix` com o Power BI Desktop (gratuito, para Windows)
3. Se for importar o `compras_limpo.csv` de novo no Power BI, ele usa `;` como separador de colunas e `,` como decimal. Deixe a localidade de importação em Português (Brasil).

## Próximos passos

- Refazer as consultas de agregação em SQL, para comparar com o resultado em pandas.
- Repetir a análise com uma base real ou maior.
- Incluir custo total (defeitos e retrabalho) além do preço negociado.

## Autor

**Gabriel Lima Correia da Silva**, graduado em Administração, com mais de 7 anos em Compras (negociação, homologação de fornecedores e contratos), em transição para Análise de Dados.

[LinkedIn](https://www.linkedin.com/in/gabriel-correia-656a74180) · [E-mail](mailto:gabrielcorreia1806@gmail.com)

Este projeto foi desenvolvido como exercício de aprendizado, com apoio do Claude (Anthropic) como assistente de estudo. Executei, conferi e publiquei cada etapa.
