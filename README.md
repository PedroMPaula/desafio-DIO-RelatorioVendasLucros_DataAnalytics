# 📊 Dashboard de Detalhes de Vendas — Power BI

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte de um desafio prático de um curso/bootcamp, com o objetivo de recriar um dashboard de análise de vendas utilizando o **Power BI Desktop**.

O dashboard apresenta uma visão completa do desempenho de vendas da empresa fictícia **Financials**, com análises por semestre, trimestre, produto e unidades vendidas.

---

## 📁 Dataset

- **Fonte:** Dataset de exemplo do Power BI — `Financial Sample`
- **Tabela principal:** `Financials`
- **Principais campos utilizados:**
  - `Sales` — Valor de vendas
  - `Units Sold` — Unidades vendidas
  - `Product` — Produto
  - `Year` — Ano
  - `Semestre` — Criado via DAX
  - `Trimestre` — Trimestre
  - `Buckets` — Faixas de unidades vendidas

---

## 📐 Medidas DAX Criadas

```DAX
-- Vendas do ano de 2013
Sales 2013 = CALCULATE(SUM(Financials[Sales]), Financials[Year] = 2013)

-- Vendas do ano de 2014
Sales 2014 = CALCULATE(SUM(Financials[Sales]), Financials[Year] = 2014)

-- Total geral de vendas
Total Vendas = SUM(Financials[Sales])
```

---

## 📊 Visuais do Dashboard

| Visual | Tipo no Power BI | Descrição |
|---|---|---|
| **Vendas por Semestre** | Gráfico de barras empilhadas | Comparativo de vendas entre 1º e 2º semestre por ano |
| **Tabela de Trimestres** | Tabela | Vendas de 2013, 2014 e total por trimestre |
| **Histograma — Unid Vendidas** | Gráfico de colunas agrupadas | Distribuição de unidades vendidas por faixa (Buckets) |
| **Vendidos x Produto** | Gráfico de barras horizontal | Ranking de unidades vendidas por produto |

---

## 🛠️ Tecnologias Utilizadas

- [Power BI Desktop](https://powerbi.microsoft.com/)
- Linguagem **DAX** para medidas e colunas calculadas

---

## 🚀 Como Reproduzir

1. Baixe e instale o **Power BI Desktop**
2. Abra o Power BI e carregue o dataset **Financial Sample**
3. Crie as medidas DAX descritas acima
4. Monte os visuais conforme a tabela de visuais
5. Configure o tema da página com fundo roxo escuro (`#4A1472`)
6. Organize o layout conforme o modelo original

---
