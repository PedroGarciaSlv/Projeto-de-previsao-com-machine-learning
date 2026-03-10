Previsão de Score de Crédito com Machine Learning

Este projeto tem como objetivo analisar dados de clientes de um banco e prever o score de crédito (Poor, Standard ou Good) utilizando algoritmos de classificação em Python.

Etapas do Projeto:

Importação da base de dados (100.000 clientes, 25 colunas).

Tratamento dos dados: verificação de valores nulos e transformação de colunas de texto em números com LabelEncoder.

Separação em treino e teste: uso do train_test_split para avaliar a performance dos modelos.

Treinamento de modelos:

Random Forest Classifier

K-Nearest Neighbors (KNN)

Avaliação da acurácia:

Random Forest → 82%

KNN → 73%

Análise de importância das variáveis: identificação das características mais relevantes para definir o score, como divida_total, mix_credito e juros_emprestimo.

Tecnologias Utilizadas: 

Python

Pandas

Scikit-learn

Resultados: 

O modelo Random Forest apresentou melhor desempenho, com acurácia de 82%.

Foi possível identificar variáveis críticas para a previsão do score de crédito, auxiliando na tomada de decisão do banco.

Conclusão: 

Este projeto demonstra como aplicar técnicas de machine learning em problemas reais de classificação, reforçando a importância do tratamento de dados e da escolha adequada de modelos para obter resultados confiáveis.
