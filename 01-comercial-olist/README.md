# 01 · Comercial / E-commerce (Olist)

> **Pergunta de negócio:** O que impulsiona a receita do marketplace, e como a logística afeta a satisfação e a recompra dos clientes?

🔗 **Relatório interativo:** _em breve_

## Dados
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): cerca de 100 mil pedidos reais (2016–2018), em 9 tabelas.

## Arquitetura
```mermaid
flowchart LR
    K["Kaggle<br/>9 CSVs"] --> B["Bronze<br/>Files/bronze/olist"]
    B --> S["Silver<br/>tipado e limpo"]
    S --> G["Gold<br/>esquema estrela"]
    G --> M["Modelo semântico<br/>Import e DAX"]
    M --> R["Relatório"]
```

## Modelo dimensional
- **Fatos:** `fato_vendas` (granularidade: item do pedido) e `fato_pedidos` (granularidade: pedido, com entrega, avaliação e pagamento)
- **Dimensões:** `dim_cliente`, `dim_produto`, `dim_vendedor`, `dim_calendario`

> ⚠️ O cliente é identificado por `customer_unique_id`. O `customer_id` muda a cada pedido, e usá-lo como cliente distorce métricas de recompra.

## Notebooks (Microsoft Fabric · PySpark)
1. [nb_olist_01_bronze_silver.ipynb](notebooks/nb_olist_01_bronze_silver.ipynb) — leitura dos 9 CSVs da camada `Files/bronze/olist`, tipagem explícita, limpeza de strings/BOM, deduplicação e gravação em Delta na camada `silver`.
2. [nb_olist_02_silver_gold.ipynb](notebooks/nb_olist_02_silver_gold.ipynb) — construção do esquema estrela (`fato_vendas`, `fato_pedidos`, `dim_cliente`, `dim_produto`, `dim_vendedor`, `dim_calendario`) na camada `gold`.

## Como reproduzir
1. Baixe os 9 CSVs do Kaggle e faça upload em `Files/bronze/olist/` no Lakehouse `lh_portfolio`.
2. Importe os dois notebooks em `notebooks/` no workspace do Fabric, anexe o `lh_portfolio` como Lakehouse padrão e execute na ordem (`01` → `02`).
3. Abra o projeto `.pbip` em `powerbi/` no Power BI Desktop e aponte a conexão para o SQL Analytics Endpoint do seu Lakehouse.

## Principais insights
_em construção_

## Habilidades demonstradas
Modelagem dimensional · PySpark · DAX (inteligência de tempo, RFM, Pareto) · Storytelling com dados
