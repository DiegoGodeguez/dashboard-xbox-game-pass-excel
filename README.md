# 🎮 Dashboard de Vendas — Xbox Game Pass

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)
![DIO](https://img.shields.io/badge/Projeto-DIO-blue?style=for-the-badge)

Dashboard interativo desenvolvido em **Microsoft Excel** como projeto prático da **Digital Innovation One (DIO)**, focado na análise de vendas, faturamento e distribuição de planos e add-ons do **Xbox Game Pass**.

---

## 🖼️ Preview

![Preview do Dashboard](preview-dashboard.png)

---

## 🎯 Perguntas de Negócio Respondidas

1. **Qual o faturamento total de vendas dos planos?**
2. **Qual a divisão do faturamento por auto renovação (*Yes* / *No*)?**
3. **Qual o total de vendas do *EA Play Season Pass*?**
4. **Qual o total de vendas do *Minecraft Season Pass*?**
5. **Qual a representatividade de cada plano (*Core*, *Standard* e *Ultimate*)?**

---

## 📊 Principais Indicadores (Recorte Atual da Planilha)

| Indicador | Resultado | Filtro / Contexto |
| :--- | :---: | :--- |
| **Faturamento Total** | `R$ 3.571,00` | Mensal (*No*: `R$ 2.824,00` \| *Yes*: `R$ 747,00`) |
| **EA Play Season Pass** | `R$ 1.350,00` | Mensal (concentrado no plano Ultimate) |
| **Minecraft Season Pass** | `R$ 1.800,00` | Mensal (Standard: `R$ 900,00` \| Ultimate: `R$ 900,00`) |
| **Plano Ultimate** | `38,82%` | Trimestral (33 assinaturas) |
| **Plano Core** | `32,94%` | Trimestral (28 assinaturas) |
| **Plano Standard** | `28,24%` | Trimestral (24 assinaturas) |

---

## 🗂️ Arquitetura da Planilha

O arquivo `Dashboard Xbox Game Pass- DIO.xlsx` está organizado em 4 abas:

* **`Bases`** — Base de dados estruturada com **296 registros** e **13 colunas**.
* **`Cálculos`** — Camada analítica com **4 Tabelas Dinâmicas** e **5 fórmulas `GETPIVOTDATA`** para consolidação automática dos KPIs.
* **`Dashboard`** — Painel executivo com visualização consolidada e filtros interativos.
* **`Assets`** — Paleta de cores e elementos de apoio visual do projeto.

---

## 🛠️ Recursos e Técnicas Utilizadas

* **Tabelas Dinâmicas** para agregação e segmentação dos dados
* **Função `GETPIVOTDATA`** (`INFODADOTABELADINÂMICA`) para extração segura de métricas
* **Design de Dashboard** com identidade visual inspirada no ecossistema Xbox
* **Separação em camadas** (Base → Cálculos → Visualização → Assets)

---

## 🚀 Como Executar Localmente

1. Faça o download do arquivo **`Dashboard Xbox Game Pass- DIO.xlsx`** neste repositório.
2. Abra no **Microsoft Excel** (recomendado para preservar interatividade e layout).
3. Navegue até a aba **`Dashboard`** e utilize os filtros para explorar os diferentes cenários e períodos.

---

## 👤 Autor

Feito por **Diego Godeguez** — conecte-se comigo pelo [LinkedIn](https://www.linkedin.com/in/diego-godeguez-78b691324/) ou explore meus outros projetos aqui no [GitHub](https://github.com/DiegoGodeguez).
