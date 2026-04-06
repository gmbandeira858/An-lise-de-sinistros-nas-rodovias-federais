# 🛣️ Análise de Sinistros nas Rodovias do Brasil

Dashboard interativo desenvolvido para analisar o perfil dos acidentes registrados nas rodovias federais brasileiras, com foco na distribuição geográfica, causas e impacto humano.
 
---
 
## 📊 Visão Geral

O projeto consolida dados de sinistros rodoviários e os apresenta em um painel visual que permite identificar padrões por estado, região e causa do acidente.
 
---
 
## 🔍 Métricas Apresentadas
 
| Indicador | Valor |
|---|---|
| Total de Acidentes | 500 |
| Número de Mortes | 773 |
| Total de Feridos | 1.279 |
| Estado mais letal | AL |
| Estado menos letal | DF |
 
---
 
## 🗺️ Funcionalidades do Dashboard
 
- **Mapa coroplético** — distribuição de acidentes por estado brasileiro com gradiente de intensidade
- **Gráfico de barras horizontal** — ranking das 10 principais causas de acidentes
- **Filtros interativos** — por Estado e por Região do Brasil
- **KPIs dinâmicos** — atualizam conforme os filtros aplicados
 
---
 
## 🚨 Principais Causas de Acidentes
 
1. Falta de atenção — 59 ocorrências
2. Excesso de velocidade — 56
3. Defeito mecânico — 55
4. Ultrapassagem indevida — 51
5. Ingestão de álcool — 50
 
---
 
## 🧹 Pipeline de Dados
 
```
Dados brutos (.csv)
       ↓
Limpeza e tratamento (Python / Pandas)
       ↓
Dashboard interativo
```
 
### Etapas da limpeza
- Remoção de valores nulos e duplicados
- Padronização de nomes de estados e regiões
- Conversão de tipos de dados
- Normalização das categorias de causas de acidente
 
---
 
## 🛠️ Tecnologias Utilizadas
 
- **Python** — limpeza e tratamento dos dados
- **Pandas** — manipulação do DataFrame
- **Power BI** — construção do dashboard interativo
 
---
 
## 📁 Estrutura do Repositório
 
```
📦 sinistros-rodovias-brasil
 ┣ 📂 data
 ┃ ┣ 📄 dados_brutos.csv
 ┃ ┗ 📄 dados_tratados.csv
 ┣ 📂 notebooks
 ┃ ┗ 📄 limpeza_dados.ipynb
 ┣ 📂 dashboard
 ┃ ┗ 📄 sinistros.pbix
 ┣ 📄 dashboard.png
 ┗ 📄 README.md
```
 
---
 
## ▶️ Como Reproduzir
 
1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/sinistros-rodovias-brasil.git
```
 
2. Instale as dependências:
```bash
pip install pandas
```
 
3. Execute o notebook de limpeza:
```bash
jupyter notebook notebooks/limpeza_dados.ipynb
```
 
4. Abra o arquivo `.pbix` no Power BI Desktop para visualizar o dashboard.
 
---
 
## 📌 Observações
 
- Os dados utilizados são de domínio público
- O recorte analisado corresponde a uma amostra do dataset completo
- O dashboard foi desenvolvido com a identidade visual oficial das rodovias federais brasileiras
 
---
 
## 🤝 Contato
 
Feito por **Gabriel Scheidegger**  
LinkedIn:(https://www.linkedin.com/in/gabriel-scheidegger-07403b142/) • Github: (https://github.com/gmbandeira858)
