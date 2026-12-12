<h1 align="center">Painel de Desmatamento na Amazônia Legal<br>Legal Amazon Deforestation Dashboard</h1>

<p align="center">
  <a href="https://desmatamento-amazonia.streamlit.app/"><img alt="Painel online / Live dashboard" src="https://img.shields.io/badge/Painel%20online%20%2F%20Live%20dashboard-FF4B4B?style=flat&logo=streamlit&logoColor=white"></a>
  <a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white"></a>
  <a href="https://streamlit.io/"><img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white"></a>
  <a href="https://pandas.pydata.org/"><img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white"></a>
  <a href="https://plotly.com/python/"><img alt="Plotly" src="https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white"></a>
  <img alt="PRODES/INPE" src="https://img.shields.io/badge/Dados-PRODES%2FINPE-2E7D32?style=flat">
  <img alt="CGU" src="https://img.shields.io/badge/Concurso-CGU%20Dados%20Abertos-005C9E?style=flat">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white">
</p>

<p align="center"><a href="#português-pt-br">Português</a> | <a href="#english">English</a></p>

---

## Português (PT-BR)

Painel interativo em **Streamlit** com dados abertos do **PRODES/INPE** sobre desmatamento na Amazônia Legal (2008 a 2025). Mostra a evolução anual, o ranking por estado e os tipos de desmatamento, com marcações nos principais pontos de inflexão da série.

Desenvolvido para o **2º Concurso de Reúso de Dados Abertos da Controladoria-Geral da União (CGU)**.

🔗 **Acesse o painel online:** https://desmatamento-amazonia.streamlit.app/

### O que o painel mostra

- **Indicadores de topo:** área total desmatada no período filtrado, área do ano mais recente e variação percentual em relação ao ano anterior.
- **Série temporal anotada:** evolução ano a ano, com marcações em 2012 (menor valor da série), 2019 (forte alta) e 2023 (início de queda).
- **Ranking por estado (UF):** quais estados da Amazônia Legal concentram a maior parte do desmatamento.
- **Composição anual por UF:** barras empilhadas com a contribuição de cada estado ano a ano.
- **Tipo de desmatamento:** quebra por subtipo (corte raso, degradação progressiva, mineração e outros) nos anos em que o PRODES detalha essa informação.
- **Filtros interativos:** seleção de estados e intervalo de anos na barra lateral.

### Principais números da base agregada

| Indicador | Valor |
|---|---|
| Período | 2008 a 2025 |
| Estados (UFs) | 9 |
| Registros de origem (polígonos) | 835.275 |
| Área total desmatada | 139.868 km² |
| Menor valor anual | 4.427 km² (2012) |
| Maior valor anual desde 2009 | 12.684 km² (2022) |
| Último ano da série | 5.255 km² (2025) |
| Estados com maior área | PA (56.569 km²), MT (27.199 km²), AM (18.711 km²) e RO (16.917 km²) |

Pará, Mato Grosso, Amazonas e Rondônia somam cerca de 85% da área total. As marcações do gráfico descrevem a série. O painel **não** analisa causas e não atribui as variações a políticas públicas específicas.

### Fonte dos dados

Os dados vêm do **PRODES** (Programa de Monitoramento do Desmatamento da Floresta Amazônica Brasileira por Satélite), do **INPE** (Instituto Nacional de Pesquisas Espaciais), em formato aberto.

O conjunto original é um shapefile com um registro por polígono de desmatamento detectado (mais de 835 mil registros), com estado, ano, área em km², tipo de desmatamento e satélite ou sensor de detecção, entre outros atributos. Os dados foram agregados para uso no painel, e os arquivos processados estão na pasta `data/`.

> INSTITUTO NACIONAL DE PESQUISAS ESPACIAIS (INPE). **PRODES: Monitoramento do Desmatamento da Floresta Amazônica Brasileira por Satélite**. São José dos Campos: INPE.

**Nota de qualidade dos dados:** o detalhamento por subtipo (`sub_class`) só está disponível a partir de 2022. Até 2021, os registros aparecem como "sem subtipo detalhado (legado)", e há também registros "não informado".

### Tecnologias

| Tecnologia | Uso |
|---|---|
| [Streamlit](https://streamlit.io/) | Interface e servidor do painel |
| [Pandas](https://pandas.pydata.org/) | Manipulação dos dados agregados |
| [Plotly](https://plotly.com/python/) | Visualizações interativas |
| [Streamlit Community Cloud](https://share.streamlit.io/) | Hospedagem do painel online |
| Dev Container (Python 3.11) | Ambiente de desenvolvimento e GitHub Codespaces |

### Como executar localmente

```bash
git clone https://github.com/MarcoCostaSilva/desmatamento-amazonia-legal-streamlit.git
cd desmatamento-amazonia-legal-streamlit
pip install -r requirements.txt
streamlit run app.py
```

O app abre automaticamente em `http://localhost:8501`.

### Deploy

O projeto está hospedado gratuitamente no [Streamlit Community Cloud](https://share.streamlit.io/). Para publicar sua própria versão:

1. Faça um fork do repositório na sua conta do GitHub.
2. Acesse [share.streamlit.io](https://share.streamlit.io/) e conecte sua conta GitHub.
3. Selecione o repositório e aponte `app.py` como arquivo principal.
4. Clique em **Deploy**.

### Estrutura do repositório

```
desmatamento-amazonia-legal-streamlit/
├── app.py                       aplicação Streamlit
├── requirements.txt             dependências Python
├── data/
│   ├── agg_ano_uf.csv          área desmatada agregada por ano e UF
│   ├── agg_ano_uf_tipo.csv     área desmatada agregada por ano, UF e tipo
│   └── ranking_uf.csv          ranking total de área desmatada por UF
├── .devcontainer/
│   └── devcontainer.json        ambiente Python 3.11 para Codespaces
└── README.md
```

### Limitações

- O painel usa os arquivos agregados de `data/`. O script que gera essas agregações a partir do shapefile original não está neste repositório.
- Os valores são somas de áreas de polígonos do PRODES por estado e ano. O "ano" segue o ano de referência do PRODES, que não coincide com o ano civil.
- Os subtipos de desmatamento só existem a partir de 2022, então a comparação por tipo cobre um período curto.
- O painel é descritivo: mostra tendências e comparações, sem análise de causalidade.

### Replicabilidade

O código é aberto e pode ser adaptado para:

- outras regiões ou biomas monitorados pelo INPE;
- outras séries do PRODES, quando disponíveis;
- cruzamento com outras bases públicas, como unidades de conservação, terras indígenas e dados de fiscalização do IBAMA.

### Licença

O projeto usa dados públicos e é disponibilizado para fins de reúso e reprodução, em linha com os objetivos do Concurso de Reúso de Dados Abertos da CGU. O repositório ainda não possui um arquivo `LICENSE`.

### Contato

Contato do autor deste repositório, Marco Aurélio Costa da Silva:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#português-pt-br">↑ Voltar ao topo</a></p>

---

## English

Interactive **Streamlit** dashboard built on **PRODES/INPE** open data about deforestation in the Brazilian Legal Amazon (2008 to 2025). It shows the yearly trend, the ranking by state and the deforestation types, with markers on the main turning points of the series.

Developed for the **2nd Open Data Reuse Contest of Brazil's Office of the Comptroller General (CGU)**.

🔗 **Live dashboard:** https://desmatamento-amazonia.streamlit.app/

### What the dashboard shows

- **Top indicators:** total deforested area in the filtered period, area for the latest year and the percentage change from the previous year.
- **Annotated time series:** year-by-year trend, with markers at 2012 (lowest value of the series), 2019 (sharp rise) and 2023 (start of the decline).
- **Ranking by state (UF):** which Legal Amazon states concentrate most of the deforestation.
- **Yearly composition by state:** stacked bars with each state's contribution year by year.
- **Deforestation type:** breakdown by subtype (clear-cut, progressive degradation, mining and others) in the years for which PRODES provides this detail.
- **Interactive filters:** state selection and year range in the sidebar.

### Key figures from the aggregated data

| Indicator | Value |
|---|---|
| Period | 2008 to 2025 |
| States (UFs) | 9 |
| Source records (polygons) | 835,275 |
| Total deforested area | 139,868 km² |
| Lowest yearly value | 4,427 km² (2012) |
| Highest yearly value since 2009 | 12,684 km² (2022) |
| Last year of the series | 5,255 km² (2025) |
| States with the largest area | PA (56,569 km²), MT (27,199 km²), AM (18,711 km²) and RO (16,917 km²) |

Pará, Mato Grosso, Amazonas and Rondônia add up to about 85% of the total area. The chart markers describe the series. The dashboard does **not** analyze causes and does not attribute the changes to specific public policies.

### Data source

The data come from **PRODES** (Brazilian Amazon Deforestation Satellite Monitoring Program), run by **INPE** (Brazil's National Institute for Space Research), in open format.

The original dataset is a shapefile with one record per detected deforestation polygon (over 835 thousand records), with state, year, area in km², deforestation type and detection satellite or sensor, among other attributes. The data were aggregated for use in the dashboard, and the processed files are in the `data/` folder.

> INSTITUTO NACIONAL DE PESQUISAS ESPACIAIS (INPE). **PRODES: Monitoramento do Desmatamento da Floresta Amazônica Brasileira por Satélite**. São José dos Campos: INPE.

**Data quality note:** subtype detail (`sub_class`) is only available from 2022 onward. Up to 2021, records appear as "sem subtipo detalhado (legado)" (no detailed subtype, legacy), and there are also "não informado" (not reported) records.

### Technologies

| Technology | Use |
|---|---|
| [Streamlit](https://streamlit.io/) | Dashboard interface and server |
| [Pandas](https://pandas.pydata.org/) | Aggregated data handling |
| [Plotly](https://plotly.com/python/) | Interactive visualizations |
| [Streamlit Community Cloud](https://share.streamlit.io/) | Hosting of the live dashboard |
| Dev Container (Python 3.11) | Development environment and GitHub Codespaces |

### Running locally

```bash
git clone https://github.com/MarcoCostaSilva/desmatamento-amazonia-legal-streamlit.git
cd desmatamento-amazonia-legal-streamlit
pip install -r requirements.txt
streamlit run app.py
```

The app opens automatically at `http://localhost:8501`.

### Deploy

The project is hosted for free on [Streamlit Community Cloud](https://share.streamlit.io/). To publish your own version:

1. Fork the repository to your GitHub account.
2. Go to [share.streamlit.io](https://share.streamlit.io/) and connect your GitHub account.
3. Select the repository and point `app.py` as the main file.
4. Click **Deploy**.

### Repository structure

```
desmatamento-amazonia-legal-streamlit/
├── app.py                       Streamlit application
├── requirements.txt             Python dependencies
├── data/
│   ├── agg_ano_uf.csv          deforested area aggregated by year and state
│   ├── agg_ano_uf_tipo.csv     deforested area aggregated by year, state and type
│   └── ranking_uf.csv          total deforested area ranking by state
├── .devcontainer/
│   └── devcontainer.json        Python 3.11 environment for Codespaces
└── README.md
```

### Limitations

- The dashboard uses the aggregated files in `data/`. The script that produces these aggregations from the original shapefile is not in this repository.
- Values are sums of PRODES polygon areas by state and year. The "year" follows the PRODES reference year, which does not coincide with the calendar year.
- Deforestation subtypes only exist from 2022 onward, so the comparison by type covers a short period.
- The dashboard is descriptive: it shows trends and comparisons, with no causal analysis.

### Replicability

The code is open and can be adapted to:

- other regions or biomes monitored by INPE;
- other PRODES series, when available;
- cross-referencing with other public datasets, such as protected areas, Indigenous lands and IBAMA enforcement data.

### License

The project uses public data and is made available for reuse and reproduction, in line with the goals of the CGU Open Data Reuse Contest. The repository does not have a `LICENSE` file yet.

### Contact

Contact for the author of this repository, Marco Aurélio Costa da Silva:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfolio](https://img.shields.io/badge/Portfolio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#english">↑ Back to top</a></p>
