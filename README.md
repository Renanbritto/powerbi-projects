# 📊 Power BI Projects

Portfólio de projetos de **Business Intelligence** desenvolvidos com **Power BI** e **Microsoft Fabric**, cobrindo o ciclo completo: ingestão de dados públicos → Lakehouse (arquitetura medalhão) → modelagem dimensional → DAX → relatórios interativos publicados na web.

🌐 **Relatórios interativos:** [renannocelli.com.br](https://renannocelli.com.br)

---

## 🏗️ Arquitetura padrão

```mermaid
flowchart LR
    A["Fontes públicas<br/>APIs e CSV"] --> B["Fabric<br/>Pipelines, Dataflows, Notebooks"]
    B --> C["Lakehouse<br/>Bronze → Silver → Gold"]
    C --> D["Modelo semântico<br/>Esquema estrela e DAX"]
    D --> E["Relatório Power BI"]
    E --> F["Publicar na Web<br/>renannocelli.com.br"]
```

## 📁 Projetos

| # | Projeto | Domínio | Fonte | Destaques | Status |
|---|---|---|---|---|---|
| 01 | [Comercial / E-commerce](docs/01-comercial-olist) | Vendas | Olist (Kaggle) | Esquema estrela, RFM, coorte, logística × satisfação | 🚧 Em andamento |
| 02 | Painel Macroeconômico | Finanças | API do Banco Central (SGS) | Pipeline via API, carga incremental, inteligência de tempo | ⏳ Planejado |
| 03 | Mercado de Trabalho | RH | Novo CAGED | PySpark, grande volume | ⏳ Planejado |
| 04 | Clima do Brasil | Meteorologia | Open-Meteo e INMET | Pipeline diário, anomalias climáticas | ⏳ Planejado |
| 05 | Retrato Geográfico (Censo 2022) | Geografia | API do IBGE | Hierarquia geográfica, mapas | ⏳ Planejado |

## 🧰 Stack

`Power BI Desktop` · `DAX` · `Power Query (M)` · `Microsoft Fabric` · `Lakehouse / Delta` · `PySpark` · `SQL` · `Git (PBIP + TMDL)`

## 📂 Estrutura do repositório

```
├── fabric/   # itens sincronizados pela integração Git do Fabric (notebooks, lakehouse, modelos, relatórios)
└── docs/     # documentação, prints e diagramas de cada projeto
```

> O código do modelo semântico está em formato **TMDL**, então as medidas DAX podem ser lidas direto no GitHub.

---

**Renan Nocelli Britto** · [renannocelli.com.br](https://renannocelli.com.br)
