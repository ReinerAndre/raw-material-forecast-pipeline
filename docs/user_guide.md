# Guia de Execução e Uso: Motor de Forecast MRP

Este documento detalha os requisitos técnicos, a forma de execução e o dicionário de dados da extração desenvolvida para o cálculo de forecast de matérias-primas importadas.

## 1. Pré-Requisitos e Ambiente
- **Banco de Dados:** Oracle Database 12c ou superior (necessário devido ao uso de funções regulares como `REGEXP_SUBSTR` e `LATERAL` joins).
- **Permissões:** Acesso de leitura (`SELECT`) às tabelas do ERP referentes a produção, almoxarifado, pedidos de compra e atributos de itens (`dim_item_accessory`, `fact_inventory_balances`, `fact_production_orders`, etc.).

## 2. Como Executar
A lógica foi encapsulada em um único fluxo de `CTEs (Common Table Expressions)`. Para colocar em operação, basta:
1. Acionar a query SQL diretamente na ferramenta de ETL/ELT; **ou**
2. Criar uma `VIEW` ou `MATERIALIZED VIEW` no banco de dados para consumo direto nos relatórios gerenciais e dashboards de BI (Power BI, Metabase, UpQuery, etc.).

> **Dica de Performance:** Em ambientes com grande volume histórico, avalie materializar temporariamente as CTEs intermediárias `saldo_op_aberta` e `saldo_op_prog` para reduzir o tempo de processamento da consulta.

## 3. Dicionário de Dados (Output)
A query retorna uma visão consolidada no grão de **Acessório Matriz × Mês de Referência**:

| Coluna | Tipo | Descrição da Métrica |
| :--- | :--- | :--- |
| `empresa_id` | `NUMBER` | Identificador único da unidade/empresa. |
| `acessorio_matriz` | `VARCHAR2` | Código agrupador do material importado (incluindo seus equivalentes). |
| `mes_referencia` | `DATE` | Data truncada no primeiro dia do mês (`TRUNC(..., 'MM')`), usada como eixo temporal. |
| `op_aberta` | `NUMBER` | Volume (kg) de matéria-prima já comprometida em Ordens de Produção abertas. |
| `op_prog` | `NUMBER` | Volume (kg) de matéria-prima programada em fila na etapa produtiva alvo. |
| `mil_mes` | `NUMBER` | Projeção financeira/faturamento estimado de vendas (quando mapeado no histórico). |
| `saldo_inicial` | `NUMBER` | Posição física atual no primeiro mês; nos meses seguintes, herda o `saldo_final` do mês anterior. |
| `forecast_mes` | `NUMBER` | Consumo previsto (kg) de matéria-prima para o mês de referência. |
| `compra_mes` | `NUMBER` | Entradas planejadas via Pedidos de Compra em trânsito/carteira. |
| `refile` | `NUMBER` | Resíduo ou sobra de produção contabilizada como retorno ao estoque. |
| `saldo_final` | `NUMBER` | Cálculo de saldo projetado: `saldo_inicial + compra_mes + refile - forecast_mes`. Indicador principal para antecipar riscos de ruptura. |
