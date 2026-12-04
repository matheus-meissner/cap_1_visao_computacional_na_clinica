---
title: "CardioIA – Resumo da Entrega"
subtitle: "Fase 4 – Cap 1: Visão Computacional na Clínica"
lang: pt-BR
---

## Identificação

| | |
|-------------------|------------------------------------------------------------------------------|
| **Aluno** | Matheus Meissner |
| **RA** | 567080 |
| **Grupo** | Grupo 30 |
| **Atividade** | Fase 4 – Cap 1: Visão Computacional na Clínica |
| **Data de entrega** | 04/12/2026 |
| **GitHub** | [github.com/matheus-meissner/cap_1_visao_computacional_na_clinica](https://github.com/matheus-meissner/cap_1_visao_computacional_na_clinica) |

## Sobre o trabalho

Protótipo de **Assistente Cardiológico Virtual** que classifica **imagens de ECG de 12 derivações** em quatro classes: Normal, Infarto do Miocárdio, Batimento Anormal e Histórico de IM. Dataset público: *ECG Images dataset of Cardiac Patients* (Mendeley Data, 928 imagens).

- **Parte 1 – Pré-processamento:** recorte do traçado, conversão para escala de cinza, redimensionamento para 224×224, normalização para [0, 1] e divisão estratificada em treino, validação e teste (70/15/15).
- **Parte 2 – Classificação com CNN:** uma CNN simples treinada do zero e Transfer Learning com VGG16 pré-treinada no ImageNet, avaliadas com acurácia, precisão, recall, F1-score e matriz de confusão.
- **Protótipo:** notebook interativo que mostra as probabilidades de cada classe para um ECG do conjunto de teste ou enviado pelo usuário.

## Resultados (conjunto de teste, 140 imagens)

| Modelo | Acurácia | Precisão | Recall | F1-score |
|------------------------------|-------------|-------------|-------------|-------------|
| CNN do zero | **0,950** | **0,952** | **0,949** | **0,950** |
| VGG16 (Transfer Learning) | 0,921 | 0,921 | 0,918 | 0,919 |

Precisão, recall e F1 são médias macro. Os dois modelos acertaram todos os casos de Infarto do Miocárdio do teste.

## Conteúdo da entrega (arquivo .zip e repositório)

| Arquivo | Conteúdo |
|------------------------------------------|----------------------------------------------------------|
| cardioia_visao_computacional.ipynb | notebook Colab executado: Partes 1 e 2 e protótipo |
| relatorio.pdf | relatório do pré-processamento e justificativas |
| prints/ | prints das métricas, curvas de treino e protótipo |
| README.md | documentação completa e instruções de execução |
| requirements.txt | dependências para execução local |

**Como executar:** abra o notebook no Google Colab e use *Ambiente de execução → Executar tudo*. O próprio notebook baixa o dataset. *Protótipo acadêmico treinado com dados públicos de pesquisa; não substitui avaliação médica.*
