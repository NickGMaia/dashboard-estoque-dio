# 📊 Dashboard de Movimentação de Estoque

![Dashboard Preview](assets/dashboard_preview.png)

Projeto desenvolvido como parte do desafio da plataforma [DIO](https://www.dio.me/), com foco na organização e visualização de dados de vendas utilizando Microsoft Excel.

---

## 🎯 Objetivo

Transformar dados brutos de movimentação de estoque em informações visuais claras e úteis, permitindo análise do desempenho de vendas por filial, categoria e período, com foco na tomada de decisões baseadas em dados.

---

## 📁 Estrutura do Repositório

```
📦 dashboard-estoque-dio
 ┣ 📊 Dashboard_DIO.xlsx   # Arquivo Excel com os dados e dashboard
 ┗ 📄 README.md            # Documentação do projeto
```

---

## 🗂️ Sobre os Dados

O arquivo contém dados de movimentação de estoque do mês de **abril de 2026**, com **150 registros** distribuídos entre 3 filiais.

| Campo | Descrição |
|---|---|
| Filial | Unidade responsável pela movimentação (SP, RJ, MG) |
| Data | Data da movimentação |
| Hora | Horário da movimentação |
| Categoria | Categoria do produto (Eletrônicos, Mobiliário, Escritório) |
| Produto | Nome do produto movimentado |
| Tipo | Entrada ou Saída de estoque |
| Quantidade | Quantidade de itens movimentados |
| Valor Unitário (R$) | Preço unitário do produto |
| Valor Total (R$) | Valor total da transação (Quantidade × Valor Unitário) |

---

## 📋 Abas do Arquivo

- **Movimentações** — base de dados completa e organizada, com filtros automáticos e formatação condicional por tipo (Entrada/Saída)
- **Resumo por Filial** — visão consolidada de entradas e saídas por filial
- **Resumo por Categoria** — saldo de estoque e valor movimentado por produto e categoria
- **Dashboard** — painel visual com os principais gráficos e indicadores

---

## 📈 Indicadores e Gráficos do Dashboard

- **Faturamento por filial** — quanto cada filial gerou em saídas
- **Pico de vendas por horário** — horários com maior volume de saídas por filial
- **Quantidade vendida por categoria** — comparativo entre filiais por categoria de produto
- **Ticket médio por categoria** — valor médio por transação de saída (Eletrônicos, Mobiliário, Escritório)

---

## 🔄 Como Reproduzir

1. Faça o download do arquivo `Dashboard_DIO.xlsx`
2. Abra no **Microsoft Excel** (recomendado: versão 2016 ou superior)
3. Navegue pelas abas para explorar os dados e resumos
4. Na aba **Dashboard**, utilize os filtros e segmentações para interagir com os gráficos

> ⚠️ Algumas funcionalidades como Tabelas Dinâmicas e Gráficos Dinâmicos podem não funcionar corretamente no Google Sheets ou LibreOffice.

---

## 🚀 Como Publicar no GitHub

1. Crie um repositório novo em [github.com/new](https://github.com/new) com o nome `dashboard-estoque-dio`
2. Faça o upload dos arquivos diretamente pela interface do GitHub:
   - Clique em **"Add file" → "Upload files"**
   - Arraste o `Dashboard_DIO.xlsx` e o `README.md`
   - Clique em **"Commit changes"**
3. Copie o link do repositório e entregue na plataforma da DIO

---

## 🛠️ Tecnologias Utilizadas

- Microsoft Excel
  - Tabelas Dinâmicas
  - Gráficos Dinâmicos
  - Formatação Condicional
  - Segmentação de Dados (Slicers)

---

## 👤 Nicolas

Feito com 💙 como entrega do desafio de Excel da [DIO](https://www.dio.me/).
