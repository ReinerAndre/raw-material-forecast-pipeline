# Otimização de Forecast de Matéria-Prima Importada

## 📌 O Desafio de Negócio
O time de Planejamento de Necessidades de Materiais (MRP) lidava com um processo moroso e manual para gerenciar o forecast de matérias-primas importadas. Diariamente, a equipe extraía múltiplos relatórios sistêmicos para consolidar dados em planilhas de Excel. Além do alto custo em horas operacionais e da falta de rastreabilidade rápida das demandas comerciais, essa arquitetura descentralizada abria margem para rupturas de estoque ou superávit de insumos de alto *lead time*, impactando diretamente o fluxo de caixa e o planejamento fabril.

## 🎯 O Objetivo
- Eliminar a dependência de planilhas paralelas para projeção de consumo e compra.
- Centralizar variáveis de cálculo: posição de estoque, ordens de produção (abertas e programadas), pedidos de compra e histórico de consumo.
- Contemplar regras de substituição e materiais equivalentes na apuração de saldo.
- Viabilizar uma visão de *Rolling Forecast* mensal de maneira automatizada e 100% sistêmica.

## 📐 Arquitetura do Fluxo de Dados
```mermaid
graph LR
    A["ERP (Módulo MRP/PCP)"] -->|Extração Bruta| B["SQL Pipeline Engine"]
    B -->|Limpeza & Split| C["Modelagem de Insumos & Equivalentes"]
    B -->|Lateral Joins| D["Expansão Temporal"]
    C --> E["Motor de Cálculo"]
    D --> E
    E -->|Running Totals| F["Visão Consolidada"]
    F -->|Consumo| G["Relatórios Gerenciais / BI"]
```
## 🛠️ A Solução Técnica

* **Modularização Avançada com CTEs:** O fluxo foi dividido logicamente (base de matrizes, histórico de consumo, cálculo de demandas e unificação temporal) para facilitar a manutenção e legibilidade.

* **Manipulação de Arrays (Cross Join & Multiset):** Utilização de REGEXP_SUBSTR combinada com geração dinâmica de linhas via CONNECT BY LEVEL para normalizar parâmetros armazenados em listas delimitadas no banco de origem.

* **Mapeamento de Materiais Equivalentes:** Cruzamento de códigos alternativos para garantir que o saldo físico e o histórico de consumo reflitam a disponibilidade real do insumo na fábrica.

* **Expansão Temporal (LATERAL JOIN):** Abordagem otimizada para projetar meses futuros gerando o calendário dinamicamente, sem depender de uma tabela de dimensão de tempo estática.
* **Window Functions (SUM OVER, LAG):** Empregadas para calcular o saldo acumulado (Running Total) e transportar saldos projetados mês a mês, com performance superior a subqueries correlacionadas. 

## 🚀 Impacto Esperado (ou Real)

* **Eficiência Operacional:** Eliminação do trabalho manual de consolidação em Excel, liberando o time de MRP para análises estratégicas.

* **Acuracidade e Rastreabilidade:** Projeção confiável do estoque futuro considerando compras em trânsito, produção em fila e histórico real, com documentação comercial vinculada diretamente no ERP.

* **Governança de Dados:** Centralização da regra de negócio na camada de banco de dados, garantindo uma fonte única da verdade para relatórios operacionais e dashboards de BI.
