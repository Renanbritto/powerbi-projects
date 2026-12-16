# 🎨 Identidade Visual para Power BI — Renan Nocelli

Guia oficial extraído do ecossistema **renannocelli.com.br** (*Liquid Glass · Tech Executivo*) e adaptado para dashboards em **Power BI** publicados na web.

---

## 1. Assinatura da Marca
- **Nome:** `Renan Nocelli` (destaque gradiente `Blue → Cyan → Teal` em *Nocelli*)
- **Tagline:** `Dados, Business Intelligence & Automação`
- **Símbolo:** Gráfico de 3 barras ascendentes + linha de tendência luminosa em ciano sobre quadrado arredondado escuro
- **URL:** `renannocelli.com.br`

---

## 2. Paleta de Cores

### Modo Dark Tech *(padrão do site — recomendado para portfólio)*
| Token | Hex | Uso no Power BI |
|---|---|---|
| **Outspace** | `#04070F` | Área externa do canvas |
| **Canvas (Fundo)** | `#060A16` | Fundo principal das páginas |
| **Sidebar** | `#090F20` | Menu lateral de navegação (`180 px`) |
| **Card / Visual** | `#0D1528` | Fundo de cartões KPI, gráficos e tabelas |
| **Card Hover / Destaque** | `#13203B` | Cabeçalho de tabela, hover de botões |
| **Borda Sutil** | `#1E2E4A` | Contorno dos visuais (`radius: 12 px`) |
| **Texto Principal** | `#F8FAFC` | Títulos, valores de KPI, rótulos principais |
| **Texto Secundário** | `#94A3B8` | Eixos, subtítulos, legendas, rodapé |
| **Grade / Divisórias** | `#1E293B` | Linhas de grade sutis dos gráficos |

### Modo Light Executivo *(alternativa clean para ambientes corporativos)*
| Token | Hex | Uso no Power BI |
|---|---|---|
| **Outspace** | `#E2E8F0` | Área externa do canvas |
| **Canvas (Fundo)** | `#F1F5F9` | Fundo principal das páginas |
| **Sidebar** | `#060A16` | Menu lateral escuro (mantém contraste com o logo) |
| **Card / Visual** | `#FFFFFF` | Fundo de cartões KPI e gráficos |
| **Borda Sutil** | `#CBD5E1` | Contorno dos visuais (`radius: 12 px`) |
| **Texto Principal** | `#0F172A` | Títulos e KPIs |
| **Texto Secundário** | `#475569` | Eixos, subtítulos e legendas |

### Cores de Dados (Data Colors — ordem oficial)
| # | Cor | Hex | Papel analítico |
|---|---|---|---|
| 1 | **Sky / Cyan Principal** | `#0EA5E9` | Série principal / métrica foco (assinatura da marca) |
| 2 | **Teal** | `#2DD4BF` | Segunda série / comparativo |
| 3 | **Royal Blue** | `#3B82F6` | Terceira série |
| 4 | **Indigo** | `#818CF8` | Quarta categoria |
| 5 | **Amber** | `#F59E0B` | Atenção / alerta intermediário |
| 6 | **Emerald** | `#10B981` | Positivo / crescimento / meta atingida (`good`) |
| 7 | **Rose** | `#F43F5E` | Negativo / atraso / queda (`bad`) |
| 8 | **Slate** | `#64748B` | Baseline / ano anterior / "Outros" |

---

## 3. Tipografia (Web-safe para Publicar na Web)
No site usamos **Comfortaa**, mas no *Power BI Publicar na Web* fontes não instaladas no computador do visitante sofrem fallback. Por isso padronizamos fontes nativas do Power BI que renderizam de forma idêntica em qualquer dispositivo:

| Elemento | Fonte | Tamanho |
|---|---|---|
| **Valor do KPI (Callout)** | `DIN` | `24–28 pt` |
| **Título da Página** | `Segoe UI Bold` | `18 pt` |
| **Título de Visual** | `Segoe UI Semibold` | `11–12 pt` |
| **Subtítulo / Cabeçalho de Tabela** | `Segoe UI Semibold` | `10 pt` |
| **Eixos, Rótulos e Legendas** | `Segoe UI` | `9–10 pt` |

---

## 4. Grid Padrão 16:9 (`1280 × 720 px`)

```
+----------+--------------------------------------------------------+
|          |  [ Título da Página ]       [ Ano ] [ UF ] [ Status ]  |  Header (y: 14..78)
|   LOGO   +--------------------------------------------------------+
|  Renan   |  [ KPI 1 ]   [ KPI 2 ]   [ KPI 3 ]   [ KPI 4 ]         |  KPIs   (y: 92..188)
|  Nocelli +--------------------------------------------------------+
|          |                           |                            |
|  [Pág 1] |     Gráfico Principal     |     Gráfico Lateral        |  Linha 1 (y: 202..445)
|  [Pág 2] |        (Linha/Área)       |      (Mapa / Barras)       |
|  [Pág 3] +---------------------------+----------------------------+
|  [Pág 4] |                           |                            |
|  [Pág 5] |     Gráfico Inferior 1    |     Gráfico Inferior 2     |  Linha 2 (y: 461..704)
|          |                           |                            |
|  rodapé  |                           |                            |
+----------+--------------------------------------------------------+
  0..180px                     196..1264px (largura útil: 1068px)
```

### Regras de ouro de espaçamento
- **Sidebar fixa:** `180 px` à esquerda (já desenhada no background `bg_shell_*.png`)
- **Margem externa direita / inferior:** `16 px`
- **Gap entre cards (respiro):** `16 px` horizontal e `14–16 px` vertical
- **Raio dos cantos (border-radius):** `12 px` (já vem configurado no tema `.json`)
- **Regra dos 5 segundos:** máximo de 4–5 KPIs no topo + 3–4 visuais por página. Sem poluição visual.

---

## 5. Como aplicar em qualquer novo projeto
1. **Aplicar tema JSON:** *View → Themes → Browse for themes* → selecione `tema_renan_nocelli_dark.json` (ou `light`).
2. **Aplicar background da página:** *Format page → Canvas background → Image → Browse* → selecione `bg_shell_dark.png` (ou `light`), ajuste **Image fit: Fit** e **Transparency: 0%**.
3. **Navegação na sidebar:** *Insert → Buttons → Navigator → Page navigator*, posicione em `X: 12, Y: 112, Width: 156, Height: 300`, layout **Vertical** e estilo **Fill** com destaque ciano (`#0EA5E9`) no estado *Selected*.
