---
title: "CardioIA – Fase 4: Relatório do Pipeline de Pré-processamento de Imagens"
subtitle: "Cap 1 – Visão Computacional na Clínica (Parte 1)"
author: "Matheus Iembo Meissner – Grupo 30"
lang: pt-BR
---

## 1. Dataset escolhido

**ECG Images dataset of Cardiac Patients** (Khan & Hussain, Mendeley Data v2, DOI 10.17632/gwbz3fsgp8.2, licença CC BY 4.0): 928 imagens de eletrocardiograma de 12 derivações, obtidas no Ch. Pervaiz Elahi Institute of Cardiology (Paquistão), em 4 classes: **Normal** (284), **Infarto do Miocárdio** (239), **Batimento Anormal** (233) e **Histórico de IM** (172).

**Por que este dataset:** é público e baixável sem login (o notebook baixa direto do Mendeley), pertence ao domínio cardiológico do projeto CardioIA e usa ECG, exemplo citado no enunciado. Tem tamanho viável (~200 MB) para o Google Colab. O NIH Chest X-rays, também citado, tem ~42 GB e rótulos múltiplos, o que é inviável no Colab gratuito.

## 2. Etapas do pipeline e justificativas

A inspeção mostrou que todas as imagens são **JPEG RGB de 2213×1572 px** com layout idêntico: cabeçalho com dados do paciente, traçado das 12 derivações e rodapé com dados do aparelho. A mesma função `preprocessar_imagem()` é aplicada ao dataset inteiro e, depois, às imagens enviadas no protótipo, o que garante consistência entre treino e uso.

| # | Etapa | O que é feito | Justificativa |
|:-:|-----------------------|--------------------------|--------------------------------------------|
| 1 | Organização e rotulagem | cada pasta vira uma classe, com rótulo numérico de 0 a 3 | rótulos numéricos exigidos pela função de perda; rastreabilidade de cada arquivo |
| 2 | Recorte | mantém só a área do traçado (x 75–2175, y 290–1520) | remove texto (ID, data, dados do aparelho) que não é informação clínica e que a CNN poderia "decorar"; também retira dados identificáveis do paciente |
| 3 | Conversão de formato | RGB (3 canais) → escala de cinza (1 canal) | a informação diagnóstica está na forma da onda, não na cor; reduz memória e parâmetros em 3× |
| 4 | Redimensionamento | 2100×1230 → **224×224** (filtro Lanczos) | entrada padrão da VGG16 e custo viável no Colab; o Lanczos preserva traços finos, e QRS e segmento ST seguem visíveis |
| 5 | Normalização | pixels inteiros de 0 a 255 → reais de 0 a 1 (float32) | escala uniforme, que estabiliza o gradiente no treino |
| 6 | Tensor e arquivo | array 224×224×1 por imagem, salvo em ecg_preprocessado.npz | formato de entrada do Keras; o arquivo permite reutilizar os dados sem reprocessar os JPEGs |
| 7 | Adaptação para Transfer Learning | cinza replicado em 3 canais + pré-processamento próprio da VGG16 | a VGG16 foi treinada no ImageNet com imagens RGB e subtração da média por canal |

## 3. Conjuntos de treino, validação e teste

Divisão **estratificada 70 / 15 / 15**, com semente fixa (`SEED = 42`) para ser reprodutível:

| Classe | Treino | Validação | Teste |
|------------------------------|-------------------|-------------------|-------------------|
| Normal | 199 | 42 | 43 |
| Infarto do Miocárdio | 167 | 36 | 36 |
| Batimento Anormal | 163 | 35 | 35 |
| Histórico de IM | 120 | 26 | 26 |
| **Total** | **649** | **139** | **140** |

- A **estratificação** mantém a proporção das classes nos três conjuntos, já que o dataset é levemente desbalanceado (284 × 172).
- A **validação** guia o *early stopping*.
- O **teste** só é usado na avaliação final, o que evita uma estimativa otimista do desempenho.

## 4. Resultado do pipeline

Fluxo completo: `JPEG RGB 2213×1572` → recorte do traçado → escala de cinza → 224×224 → `float32 [0,1]` → split estratificado 70/15/15 → `ecg_preprocessado.npz`.

Os dados preparados alimentam a Parte 2. No conjunto de teste, a **CNN do zero** atingiu acurácia de **0,950** (F1 macro 0,950) e a **VGG16 com Transfer Learning** atingiu **0,921** (F1 macro 0,919). Os dois modelos reconheceram todos os 36 casos de Infarto do Miocárdio do teste (detalhes no notebook e na pasta `prints/`). Isso indica que o pipeline preservou a informação diagnóstica das imagens.
