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

## Principais insights
_em construção_

## Habilidades demonstradas
Modelagem dimensional · PySpark · DAX (inteligência de tempo, RFM, Pareto) · Storytelling com dados
