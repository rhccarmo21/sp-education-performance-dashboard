# São Paulo Education Performance Dashboard

## Project overview

Public school performance monitoring in São Paulo.

## Research or development question

How do educational indicators vary across schools and districts?

## Objectives and proposed methodology

Harmonize school identifiers and outcome definitions; validate dashboard aggregates.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# SP Education Performance Dashboard  

**Painel interativo para análise de desempenho escolar na rede pública de São Paulo**  

---

## 📊 Visão Geral  

Este projeto visa criar um painel interativo para monitoramento e análise do desempenho escolar na rede pública de São Paulo, incluindo:  

- **Indicadores de aprendizagem** (SARESP, SAEB, IDEB)  
- **Taxas de aprovação, reprovação e abandono**  
- **Desempenho por região, escola e disciplina**  
- **Correlação com fatores socioeconômicos**  
- **Comparativo temporal e entre escolas**  

O dashboard permite que gestores educacionais, pesquisadores e o público em geral explorem os dados de forma intuitiva e tomem decisões baseadas em evidências.  

---

## 📂 Fontes de Dados  

- **[INEP (IDEB, SAEB)](https://www.gov.br/inep/pt-br)**  
- **[Secretaria da Educação de SP (SARESP)](https://www.educacao.sp.gov.br/)**  
- **[QEDU (Dados Escolares)](https://www.qedu.org.br/)**  
- **[IBGE (Dados Socioeconômicos)](https://www.ibge.gov.br/)**  

---

## 🛠️ Tecnologias Utilizadas  

- **Python** (Pandas, NumPy)  
- **Dash/Plotly** (Dashboard interativo)  
- **SQL/PostgreSQL** (Armazenamento e consulta)  
- **Scikit-learn** (Análises preditivas)  
- **GeoPandas** (Visualização georreferenciada)  

---

## 📂 Estrutura do Projeto  

```
sp-education-performance-dashboard/  
├── data/  
│   ├── raw/                 # Dados brutos (CSV, XLSX)  
│   ├── processed/           # Dados limpos e normalizados  
│   └── outputs/             # Dados consolidados para análise  
├── notebooks/               # Análises exploratórias (Jupyter)  
├── scripts/  
│   ├── etl/                 # Scripts de extração e transformação  
│   ├── modeling/            # Modelos estatísticos  
│   └── visualization/       # Geração de gráficos e mapas  
├── app/                     # Código do dashboard (Dash/Flask)  
│   ├── assets/              # CSS, imagens  
│   ├── layouts/             # Componentes do dashboard  
│   └── callbacks/           # Lógica de interatividade  
├── docs/                    # Documentação adicional  
└── README.md                # Este arquivo  
```

---

## 🚀 Como Executar  

### Pré-requisitos  
- Python 3.8+  
- PostgreSQL (opcional para armazenamento)  

### Instalação  

1. Clone o repositório:  
   ```bash  
   git clone https://github.com/seu-usuario/sp-education-performance-dashboard.git  
   cd sp-education-performance-dashboard  
   ```  

2. Crie e ative o ambiente virtual:  
   ```bash  
   python -m venv venv  
   source venv/bin/activate  # Linux/Mac  
   .\venv\Scripts\activate   # Windows  
   ```  

3. Instale as dependências:  
   ```bash  
   pip install -r requirements.txt  
   ```  

4. Execute o ETL para processar os dados:  
   ```bash  
   python scripts/etl/main_pipeline.py  
   ```  

5. Inicie o dashboard:  
   ```bash  
   python app/app.py  
   ```  
   Acesse **http://localhost:8050** no navegador.  

---

## 📌 Funcionalidades do Dashboard  

✅ **Filtros interativos** (por ano, região, escola)  
✅ **Gráficos de desempenho** (histórico, comparações)  
✅ **Mapas de calor** (desempenho por distrito)  
✅ **Ranking de escolas** (com base em métricas personalizadas)  
✅ **Exportação de relatórios** (PDF, Excel)  

---

## 🤝 Como Contribuir  

1. **Reporte bugs ou sugira melhorias** (abrir uma *issue*)  
2. **Faça um fork** e envie um *Pull Request* (PR)  
3. Siga o padrão de código e documentação  

---

## 📄 Licença  

MIT License - Consulte [LICENSE](LICENSE) para detalhes.  

---

## ✉️ Contato  

Equipe de Análise Educacional - **educacao.sp@exemplo.com**  

🔗 **Link do Projeto**: [github.com/seu-usuario/sp-education-performance-dashboard](https://github.com/seu-usuario/sp-education-performance-dashboard)  

--- 

**Desenvolvido para tornar a educação em SP mais transparente e baseada em dados!** 📚📈
