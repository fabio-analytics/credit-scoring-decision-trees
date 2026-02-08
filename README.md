# credit-scoring-decision-trees
# Modelagem de Crédito com Árvores

Este projeto explora o uso de algoritmos de classificação para prever a inadimplência em concessão de cartões de crédito. O foco principal foi demonstrar como o ajuste de hiperparâmetros (poda) pode melhorar a capacidade de generalização de uma árvore de decisão.

## 📌 Objetivos do Projeto
- Implementar um modelo de classificação utilizando a biblioteca Scikit-Learn.
- Comparar o desempenho entre uma árvore completa (overfitted) e uma árvore otimizada (podada).
- Analisar a matriz de confusão para entender os erros de tipo I e tipo II no contexto bancário.

## 🛠️ Tecnologias e Técnicas
- **Python** (Pandas, Matplotlib, Seaborn).
- **Machine Learning**: DecisionTreeClassifier.
- **Validação**: Separação de base em Treino e Teste (70/30).
- **Otimização**: Ajuste de `max_depth` e `min_samples_leaf` para controle de complexidade.

## 📊 Principais Resultados
- O modelo foi comparado com um "Baseline" (onde todos seriam aprovados), provando sua eficácia na identificação de perfis de risco.
- Através da poda da árvore, conseguimos um modelo mais interpretável e robusto para dados de validação.

---
*Desenvolvido por Fabio para portfólio de Data Science.*
