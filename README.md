#  Desafio Nave Espacial Titanic (Spaceship Titanic)

Este repositório contém a solução desenvolvida para a competição **Spaceship Titanic**, um desafio de Machine Learning onde o objetivo é prever quais passageiros foram transportados para uma dimensão alternativa após a colisão da nave com uma anomalia no espaço-tempo.

##  Sobre o Projeto

O projeto apresenta um fluxo completo de Ciência de Dados, desde a análise exploratória até a modelagem preditiva, utilizando **Python** e suas principais bibliotecas de análise de dados.

### Principais Etapas do Notebook:

1.  **Carregamento de Dados**: Importação dos conjuntos de treino (`train.csv`) e teste (`test.csv`).
2.  **Tratamento de Dados**:
    * Identificação e limpeza de valores nulos (Inputação pela mediana para variáveis numéricas e pela moda para categóricas).
    * Conversão de variáveis booleanas (`CryoSleep`, `VIP`, `Transported`) para valores inteiros (0 e 1).
3.  **Engenharia de Atributos (Feature Engineering)**:
    * Criação da feature `CabinSide` (Lado da Cabine: P/S) derivada da coluna `Cabin` para capturar padrões de localização na nave.
4.  **Análise Exploratória (EDA)**:
    * Visualização de distribuições e estatísticas descritivas.
    * Análise de correlação entre o status do passageiro (VIP) e a probabilidade de transporte.
5.  **Modelagem**:
    * Treinamento de um modelo de classificação **Random Forest**.
    * Geração de previsões para o conjunto de teste.

##  Tecnologias Utilizadas

* **Python 3**
* **Pandas**: Manipulação e tratamento de dados.
* **Matplotlib & Seaborn**: Visualização de dados.
* **Scikit-Learn**: Criação, treinamento e validação do modelo de Machine Learning.

##  Estrutura de Arquivos

* `Desafio_Nave_espacial_Titanic.ipynb`: O Jupyter Notebook contendo todo o código do projeto.
* `train.csv`: Conjunto de dados utilizado para treinar o modelo.
* `test.csv`: Conjunto de dados utilizado para gerar as previsões finais.

##  Como Executar

1.  Certifique-se de ter o Python instalado.
2.  Clone este repositório:
    ```bash
    git clone [https://github.com/Augu5t0/Desafio-Nave-Espacial-Spaceship-Titanic](https://github.com/Augu5t0/Desafio-Nave-Espacial-Spaceship-Titanic)
    ```
3.  Instale as dependências necessárias:
    ```bash
    pip install pandas matplotlib seaborn scikit-learn
    ```
4.  Execute o notebook em um ambiente como Jupyter Notebook, VS Code ou Google Colab.

---
**Autor:** Augusto Braga Silva