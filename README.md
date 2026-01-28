modelagem-dados-star-schema
📁 star-schema-vendas
 ├── README.md
 ├── modelo-star-schema.png (ou pdf)
 ├── script.sql (se houver)
 ├── base_dados.sql (se houver)
 └── link-figma.txt (se usar Figma)
# Star Schema – Cenário de Vendas

## 📌 Descrição
Projeto desenvolvido como parte do desafio da DIO, com foco em modelagem de dados utilizando o modelo Star Schema para análise de vendas.

## 🧱 Estrutura do Modelo
- Tabela Fato: Fato_Vendas
- Dimensões:
  - Dim_Cliente
  - Dim_Produto
  - Dim_Tempo
  - Dim_Loja

## 🛠 Ferramentas Utilizadas
- SQL / Power BI / Figma / Draw.io (ajuste ao que você usar)

## 📊 Objetivo do Modelo
Facilitar análises de desempenho de vendas, faturamento, produtos mais vendidos e comportamento do cliente.

        Dim_Cliente
              |
Dim_Produto — Fato_Vendas — Dim_Tempo
              |
          Dim_Loja
# Desafio-de-modelagem-dimensional
Criar o diagrama dimensional – star schema – com base no diagrama relacional disponibilizado.
Script SQL (.sql) criando:

Tabela fato

Tabelas dimensão

Chaves primárias e estrangeiras
