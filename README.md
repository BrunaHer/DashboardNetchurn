# NETCHURN - Dashboard de Análise de Cancelamento (Churn)

![Badge Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Badge Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

> **Uma solução de Business Intelligence para identificar padrões de cancelamento, inviabilidade técnica e perfil de clientes perdidos.**

![Capa do Dashboard](caminho-para-sua-imagem-dashboard.png)
*(Substitua "caminho-para-sua-imagem..." pelo nome do arquivo da imagem que você salvou no repositório, ex: overview.png)*

---

Este projeto foi desenvolvido com base em dados reais de uma empresa de telecomunicações/serviços. O objetivo principal não era apenas olhar para as vendas, mas entender a **"saúde" da base de clientes** através da análise de **Churn (Cancelamento)**.

O desafio consistia em responder perguntas estratégicas utilizando uma base de dados focada em contratos cancelados e inviabilidades técnicas:
* **Onde** estão concentrados os cancelamentos geográficos?
* **Quem** vendeu esses contratos? Existe algum canal de venda com baixa qualidade técnica (vendas que não instalam)?
* **Qual** o impacto financeiro (MRR Perdido) desses cancelamentos?
* **Quando** ocorrem os picos de cancelamento (Sazonalidade)?

---

## 🛠️ Solução e Metodologia

O projeto seguiu um pipeline completo de B.I.:

### 1. Tratamento de Dados (ETL)
Utilizando o **Power Query**, foi realizada a limpeza da base bruta:
* Tratamento de erros de tipagem em colunas de datas.
* Padronização de nomes de municípios e UFs para geolocalização correta.
* **Engenharia de Atributos:** Criação de colunas condicionais para identificar `Status da Instalação` (Efetivada vs. Não Efetivada/Inviabilidade).
* Substituição de valores nulos e tratamento de inconsistências.

### 2. Modelagem de Dados
* Criação de uma **Tabela Dimensão Calendário (`dCalendario`)** via DAX para análises temporais precisas.
* Relacionamentos múltiplos (Ativos e Inativos) entre a Tabela Fato e a dCalendario para analisar tanto a `Data de Adesão` quanto a `Data de Cancelamento` no mesmo eixo temporal.


### 3. Visualização de Dados (UI/UX)
* Desenvolvimento de um layout **Dark Mode** moderno e de alto contraste, utilizando o Figma.
* Uso de **Mapas** para análise geoespacial de inviabilidade.
* **Treemap** para categorização de produtos.
* Gráficos de **Sazonalidade** comparando Ativações vs. Cancelamentos.

---

## Autora

Desenvolvido por **Bruna Hergenraeder**.

* **E-mail:** [Seu e-mail]

---
