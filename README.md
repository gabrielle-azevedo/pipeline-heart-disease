# Pipeline de Machine Learning: Previsão de Doença Cardíaca

Pipeline de ponta a ponta para prever doença cardíaca com o dataset público Heart Disease, do tratamento dos dados à comparação de modelos.

## O problema

Classificar se um paciente tem ou não doença cardíaca a partir de dados clínicos, comparando dois modelos de árvore.

## Etapas

1. **Exploração e qualidade dos dados:** a base tinha cerca de **70% de registros duplicados**. Identifiquei e removi as duplicatas antes de treinar, para o modelo não "decorar" exemplos repetidos e as métricas não ficarem infladas.
2. **Tratamento:** limpeza, tratamento das variáveis e divisão em treino e teste.
3. **Modelagem:** Decision Tree e Random Forest.
4. **Avaliação:** comparação por **precisão e recall**, e não só acurácia. Em um problema de saúde, um falso negativo (dizer que a pessoa não tem a doença quando tem) custa muito mais caro.

## O que aprendi

- Duplicatas em massa distorcem completamente a avaliação: limpar os dados antes vale mais do que ajustar o modelo.
- Acurácia sozinha engana. A escolha da métrica depende do custo de cada tipo de erro.

## Como rodar

Abra o notebook no Google Colab e execute as células em ordem. O dataset é público.

## Tecnologias

Python · pandas · scikit-learn · matplotlib · Google Colab
