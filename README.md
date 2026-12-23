# Dashboard de Vendas Porsche (`dashboard-porsche-sales`)

Dashboard interativa em **arquivo único HTML** (`index.html`), construída com **JavaScript puro** (sem bibliotecas externas de gráficos ou chamadas de rede/CDN), com formatação em `pt-BR`, filtros globais em cascata e dados embutidos a partir da base tratada (`planilha-porsche-tratada.xlsx` — 100 registros). Todo o fluxo — do tratamento da base à evolução do prompt e geração da dashboard — foi conduzido exclusivamente com o **Gemini**.

- **Repositório:** [https://github.com/Vitor-Emanuell/dashboard-porsche-sales](https://github.com/Vitor-Emanuell/dashboard-porsche-sales)
- **Dashboard publicada (GitHub Pages):** `[https://vitor-emanuell.github.io/dashboard-porsche-sales/](https://vitor-emanuell.github.io/dashboard-porsche-sales/)`

---

## Perguntas de negócio e justificativas

As três perguntas foram refinadas para evitar duplicidade geográfica, eliminar ambiguidade temporal e separar **volume** de **receita real**:

1. **Qual é a linha de modelo que vendeu mais unidades em cada estado?**

- _Por quê:_ cruza praça (`Estado`) e portfólio (`Linha de modelo`), exibindo a distribuição completa (incluindo empates na liderança) para apoiar decisões de mix e estoque regional.

2. **Como o volume de vendas se distribui por ano do modelo?**

- _Por quê:_ explicita o `Model Year` (evitando confundir com ano de venda) e permite observar concentração de safras ao longo do tempo com marcadores e inspeção exata por ponto.

3. **Qual é o faturamento total e o ticket médio por cidade/estado?**

- _Por quê:_ avalia receita real (`soma de preço`, referenciada no resumo como `SalesPriceSanitized`) e ticket médio por localidade, diferenciando praças de alto giro de praças de maior valor agregado.

---

## Tratamento da base (pré-IA)

A planilha original (`planilha-base-porsche.xlsx`) foi tratada em uma conversa anterior com o Gemini seguindo as regras do **`schema.md`**, gerando `planilha-porsche-tratada.xlsx` (100 vendas). Entre os pontos consolidados no tratamento e refletidos na interface:

- Padronização e higienização de valores monetários (base de cálculo de receita e ticket médio em `R$`).
- Consolidação de `Model Year` e campos geográficos (`Estado` e `Cidade`) para permitir filtragem em cascata.
- Agrupamento/padronização de linhas de modelo (`911`, `Cayenne`, `Macan`, `Taycan`, `Panamera`, `718`) para leitura comparativa.

---

## Ferramenta utilizada

Apenas o **Gemini** foi utilizado em todo o processo (tratamento da base com `schema.md`, refinamento das perguntas, revisão do prompt, geração do HTML autocontido e iteração até o resultado final) — sem uso de ChatGPT ou agentes/skills externos.

---

## Evolução do prompt

O rascunho inicial especificava `planilha-porsche-tratada.xlsx`, `DESIGN.md`, as três perguntas, os quatro filtros e a restrição de HTML único em JavaScript puro sem biblioteca de gráficos. Na revisão com o Gemini, o prompt evoluiu para fechar ambiguidades críticas:

- **Ingestão de dados no navegador:** em vez de depender de leitura direta de `.xlsx` em JS puro, os registros tratados são embutidos como estrutura JSON no próprio `index.html`.
- **Contratos de visualização:** cada pergunta passou a ter mapeamento explícito de gráfico/tabela (incluindo destaque de empates na Q1, linha com marcadores na Q2 e barras + tabela com `R$` e ticket médio na Q3).
- **Regras de filtros e borda:** cascata `Estado → Cidade`, faixa `Ano do Modelo (De / Até)`, `Método de Pagamento`, linha de modelo, lógica `AND`, botão **Limpar filtros**, contador _"Exibindo X de 100 vendas"_ e _empty state_.
- **Validação pré-código e UI/UX:** exigência de explicitar premissas de colunas/agrupamento e aplicar os tokens visuais do `DESIGN.md`.

> Utilize o recurso do canvas para criar uma dashboard interativa em **um único arquivo HTML** (CSS e JavaScript inline, sem bibliotecas externas de gráficos ou chamadas de rede/CDN).
> **Dados e ingestão:** Como base, use os dados já tratados do arquivo `planilha-porsche-tratada.xlsx` (100 registros de vendas). Converta e embuta os registros como uma constante JSON dentro do próprio arquivo HTML (1 objeto por venda), preservando os nomes exatos das colunas. Antes de gerar o código, confirme brevemente em até 5 tópicos as premissas adotadas sobre nomes de colunas e agrupamento de modelos.
> **UI/UX:** Siga os tokens visuais, tipografia, espaçamento, paleta e hierarquia definidos em `DESIGN.md`, listando ao final as regras aplicadas.
> **KPIs e Perguntas:** Exiba KPIs (Total de Vendas, Faturamento Total em `R$` e Ticket Médio em `R$`) e contador _"Exibindo X de 100 vendas"_.
>
> 1. Linha de modelo com mais unidades por estado → barras empilhadas/agrupadas por estado, expondo empates.
> 2. Distribuição do volume por ano do modelo → gráfico de linhas com marcadores visíveis e tooltip com total exato.
> 3. Faturamento total e ticket médio por cidade/estado → barras de faturamento (`soma(preço)`) + tabela com unidades, faturamento e ticket médio em `pt-BR`.
>
> **Filtros globais (lógica `AND`):** `Estado` → `Cidade` em cascata (com reset ao trocar de estado), `Modelo da Porsche`, `Ano do Modelo (De / Até)`, `Método de Pagamento`, botão **Limpar filtros** e _empty state_.

---

## Estrutura do repositório

```text
dashboard-porsche-sales/
├── assets/
│   ├── filters.png              # Evidência: barra de filtros globais aplicada
│   ├── resume-sales.png         # Evidência: cabeçalho e resumo executivo de KPIs
│   ├── revenue.png              # Evidência: Q3 — faturamento e ticket médio
│   ├── sales-distribution.png   # Evidência: Q2 — volume por ano do modelo
│   └── units-by-state.png       # Evidência: Q1 — linhas de modelo por estado
├── index.html                   # Dashboard autocontida (HTML, CSS e JS inline + dados)
└── README.md                    # Documentação do projeto

```

---

## Evidências de execução (exemplo de filtro aplicado)

Recorte demonstrado nas capturas: **Estado = `CA`**, **Cidade = `Todas de CA (12)`**, **Ano do Modelo = `2020` a `2026`**, **Método de Pagamento = `Todos os métodos`** → **16 de 100 vendas** (16,0% da base), **R$ 1.973.350,00** de faturamento total e **R$ 123.334,38** de ticket médio.

| Seção / Evidência        | Arquivo                         | O que comprova                                                                                                                                                      |
| ------------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Filtros globais          | `assets/filters.png`            | Cascata `CA`, intervalo `2020–2026`, chips de linha (`911`, `Cayenne`, `Macan`, `Taycan`, `Panamera`, `718`), contador `16 de 100 vendas` e botão `Limpar filtros`. |
| Resumo executivo         | `assets/resume-sales.png`       | KPIs recalculados em `pt-BR`: `16` vendas, `R$ 1.973.350,00` e `R$ 123.334,38`.                                                                                     |
| Q1 — Unidades por estado | `assets/units-by-state.png`     | Barra empilhada de `CA` (`16 un. · Cayenne (4)`) com legenda interativa e modo `Todos os estados` / `Top 12 estados`.                                               |
| Q2 — Volume por ano      | `assets/sales-distribution.png` | Linha com marcadores de `2021` a `2026` (pico de `7` unidades em `2024`).                                                                                           |
| Q3 — Receita e ticket    | `assets/revenue.png`            | Alternância `Por Estado` / `Por Cidade`, ordenação, barra e tabela com `R$ 1.973.350,00` e `R$ 123.334,38`.                                                         |

---
