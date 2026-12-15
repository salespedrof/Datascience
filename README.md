# Datascience — Estudos de Python e Estatística

> Repositório de estudos de Pedro Sales Ferreira, estudante de Engenharia de Software na FIAP.

## Problema

Aprender ciência de dados exige praticar os conceitos em código: gerar e amostrar dados, calcular medidas estatísticas e interpretar os resultados. Sem um registro organizado, os exercícios de cada aula se perdem entre notebooks e arquivos soltos.

## Solução

Este repositório reúne os arquivos de aula e exercícios de estudos em Python/Jupyter, servindo como registro do aprendizado e material de revisão.

## Conteúdo

| Arquivo | O que é |
| --- | --- |
| `aula1.py` | Script Python (gerado a partir de notebook do Google Colab) que cria um DataFrame fictício de 10.000 clientes (idade, renda e região, com semente fixa) e pratica técnicas de amostragem: aleatória simples, sistemática, estratificada e por conglomerados. |
| `aula2.ipynb` | Notebook Jupyter de estatística descritiva: média, média ponderada, mediana, mediana ponderada, média aparada, intervalo interquartil (IQR), detecção de outliers, variância, desvio padrão amostral e populacional, amplitude e moda. |

São arquivos de estudo em evolução, escritos durante as aulas — o foco é o registro do aprendizado, não uma biblioteca pronta para produção.

## Stack

- Python
- Jupyter Notebook / Google Colab
- pandas e NumPy (manipulação e geração de dados)
- scikit-learn (`train_test_split`, na amostragem estratificada)
- SciPy (`scipy.stats`, nas medidas estatísticas)

## Como rodar

Requisitos: Python 3 e Jupyter.

```bash
pip install pandas numpy scikit-learn scipy notebook
```

Para o script:

```bash
python aula1.py
```

Para o notebook:

```bash
jupyter notebook aula2.ipynb
```

Os notebooks também podem ser abertos no Google Colab.

## Contexto

Estudos de Pedro Sales Ferreira (RM566910) no curso de Engenharia de Software da FIAP.
