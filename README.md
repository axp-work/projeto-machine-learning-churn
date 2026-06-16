# Machine Learning - Previsão de Cancelamento de Clientes

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Scikit-Learn](https://img.shields.io/badge/ScikitLearn-1.4-orange)
![Acurácia](https://img.shields.io/badge/Acurácia-79%25-brightgreen)

## Problema de Negócio
Empresa de telecomunicações com **26,5% de cancelamento**. Construímos um modelo de Machine Learning para **prever quais clientes vão cancelar** antes que aconteça.

## Resultados do Modelo
- **Acurácia:** ~79% (acerta 8 a cada 10 clientes)
- **Fatores mais importantes:**
  1. Tempo como cliente (tenure)
  2. Tipo de contrato (mensal = maior risco)
  3. Valor da mensalidade

## Gráfico: Fatores que Influenciam Cancelamento
![Importância das Características](importancia_caracteristicas.png)

## Recomendação
**Clientes no primeiro mês têm maior risco.** Criar programa de boas-vindas e oferecer desconto para migrar para contrato anual.

## Tecnologias
- Python (Pandas, Scikit-Learn, Matplotlib)
- Árvore de Decisão (Decision Tree)
- Jupyter Notebook
