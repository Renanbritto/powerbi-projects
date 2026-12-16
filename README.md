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
| 01 | [Comercial / E-commerce](01-comercial-olist) | Vendas | Olist (Kaggle) | Esquema estrela, RFM, coorte, logística × satisfação | 🚧 Em andamento |
| 02 | Painel Macroeconômico | Finanças | API do Banco Central (SGS) | Pipeline via API, carga incremental, inteligência de tempo | ⏳ Planejado |
| 03 | Mercado de Trabalho | RH | Novo CAGED | PySpark, grande volume | ⏳ Planejado |
| 04 | Clima do Brasil | Meteorologia | Open-Meteo e INMET | Pipeline diário, anomalias climáticas | ⏳ Planejado |
| 05 | Retrato Geográfico (Censo 2022) | Geografia | API do IBGE | Hierarquia geográfica, mapas | ⏳ Planejado |

## 🧰 Stack

`Power BI Desktop` · `DAX` · `Power Query (M)` · `Microsoft Fabric` · `Lakehouse / Delta` · `PySpark` · `SQL` · `Git (PBIP + TMDL)`

## 📂 Estrutura do repositório

Cada projeto fica em sua própria pasta, versionada em Git:

```
├── template/            # identidade visual oficial (temas .json + backgrounds 16:9)
├── 01-comercial-olist/
│   ├── README.md        # problema de negócio, arquitetura e insights
│   ├── notebooks/       # notebooks PySpark (.ipynb) do Microsoft Fabric
│   ├── powerbi/         # projeto Power BI (.pbip) com modelo em TMDL
│   └── imagens/         # prints e diagramas do relatório
├── 02-macro-bcb/        # planejado
├── 03-caged/            # planejado
├── 04-clima-brasil/     # planejado
└── 05-geografia-ibge/   # planejado
```

> **Versionamento:** o modelo semântico e o relatório são salvos no Power BI Desktop em formato **PBIP + TMDL** (texto puro, permitindo revisar medidas DAX direto no GitHub). Os notebooks do Fabric são exportados em `.ipynb` na pasta `notebooks/`. Os dados brutos ficam apenas no Lakehouse (ignorados pelo `.gitignore`).

---

**Renan Nocelli Britto** · [renannocelli.com.br](https://renannocelli.com.br)
