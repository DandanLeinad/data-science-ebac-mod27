# Módulo 27 — Previsão de Doenças Cardiovasculares

Projeto de classificação binária usando Regressão Logística para prever risco de doença cardiovascular em pacientes.

## Objetivo

Construir um modelo capaz de indicar se novos pacientes estão propensos a desenvolver doenças cardiovasculares com base em dados históricos clínicos.

## Dataset

Base com dados reais de pacientes contendo as seguintes variáveis:

| Variável | Descrição |
|---|---|
| `age` | Idade (anos) |
| `gender` | Gênero (1 = homem, 2 = mulher) |
| `height` | Altura (cm) |
| `weight` | Peso (kg) |
| `cholesterol` | Colesterol (1 = normal, 2 = acima, 3 = muito acima) |
| `gluc` | Glicose (1 = normal, 2 = acima, 3 = muito acima) |
| `smoke` | Fumante |
| `alco` | Consome álcool |
| `active` | Pratica atividade física |
| `cardio_disease` | **Target** — tem doença cardiovascular |

## Etapas do Projeto

1. **Pré-processamento** — tratamento de tipos, valores ausentes e outliers
2. **Análise bivariada** — comportamento das variáveis em relação ao target
3. **Matriz de correlação** — correlações e análise de multicolinearidade (VIF)
4. **Preparação para modelagem** — split treino/teste, escalonamento e balanceamento
5. **Treinamento** — Regressão Logística com regularização L2
6. **Avaliação** — métricas, matriz de confusão e curva AUC-ROC

## Feature Engineering

Criação do **BMI** (Índice de Massa Corporal) a partir de `weight` e `height`, indicador clínico estabelecido para risco cardiovascular. As variáveis originais `weight` e `height` foram removidas do modelo por multicolinearidade (VIF > 100).

## Tecnologias

- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- statsmodels

---

## Resultados

O modelo de Regressão Logística apresentou:

- Acurácia ~71% em treino e teste (sem overfitting)
- AUC-ROC indicando boa capacidade de discriminação
- Principais preditores: **colesterol**, **idade** e **BMI**

---

Projeto desenvolvido para o curso de Ciência de Dados — EBAC, Módulo 27.