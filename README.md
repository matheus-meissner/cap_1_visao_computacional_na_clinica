# CardioIA – Fase 4: Assistente Cardiológico Virtual com Visão Computacional

Entrega da atividade **Cap 1 – Visão Computacional na Clínica** (FIAP, Fase 4). O protótipo classifica **imagens de ECG de 12 derivações** em quatro classes com duas abordagens de CNN e apresenta o resultado num notebook interativo.

**Integrante:** Matheus Iembo Meissner (Grupo 30)  
**Repositório:** https://github.com/matheus-meissner/cap_1_visao_computacional_na_clinica

## Estrutura do repositório

| Arquivo / pasta | Conteúdo | Requisito atendido |
|---|---|---|
| `cardioia_visao_computacional.ipynb` | notebook Google Colab completo, já executado e com todas as saídas | Parte 1 (código de pré-processamento), Parte 2 (CNN e resultados) e protótipo |
| `relatorio.pdf` (fonte: `relatorio.md`) | relatório de 2 páginas com as etapas do pipeline e a justificativa de cada escolha | Parte 1 – relatório curto |
| `prints/` | prints das métricas de avaliação e do protótipo, gerados automaticamente pelo notebook | Parte 2 – prints das métricas |
| `requirements.txt` | dependências para execução fora do Colab | Reprodutibilidade |

## Dataset

**ECG Images dataset of Cardiac Patients**, de Khan & Hussain, publicado no Mendeley Data (v2, [DOI 10.17632/gwbz3fsgp8.2](https://doi.org/10.17632/gwbz3fsgp8.2), licença CC BY 4.0). São 928 imagens JPEG de 2213×1572 px:

| Classe | Imagens |
|---|---|
| Normal | 284 |
| Infarto do Miocárdio | 239 |
| Batimento Anormal | 233 |
| Histórico de IM | 172 |

O próprio notebook baixa o dataset (cerca de 200 MB), sem precisar de login nem de credenciais do Kaggle.

## Como executar

**No Google Colab (recomendado)**
1. Abra o `cardioia_visao_computacional.ipynb` no Colab (*Arquivo → Fazer upload de notebook*).
2. Vá em *Ambiente de execução → Executar tudo*. A GPU é opcional.
3. Na seção **3.2**, use o protótipo interativo: escolha um ECG do conjunto de teste ou envie uma imagem própria. Se o botão de upload não responder no Colab, use a célula da seção **3.3**.

**Localmente**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook cardioia_visao_computacional.ipynb
```
Em CPU (8 núcleos) a execução completa levou cerca de 1h50; as partes mais demoradas são o treino da CNN do zero e a extração de características da VGG16. Com GPU no Colab o tempo cai bastante.

## Pipeline

### Parte 1 – Pré-processamento
1. **Download e organização:** cada pasta do dataset vira uma classe, com rótulos de 0 a 3.
2. **Recorte do traçado:** remove cabeçalho e rodapé com texto (ID, data, dados do aparelho).
3. **Conversão de formato:** JPEG RGB passa a escala de cinza (1 canal).
4. **Redimensionamento:** 224×224 com filtro Lanczos.
5. **Normalização:** pixels de `[0, 255]` para `float32 [0, 1]`.
6. **Divisão:** treino, validação e teste estratificados em **70/15/15** (649 / 139 / 140 imagens), com semente fixa.
7. **Persistência:** os arrays prontos são salvos em `data/ecg_preprocessado.npz`.

A justificativa de cada etapa está em `relatorio.pdf`.

### Parte 2 – Classificação com CNN
- **CNN do zero:** 4 blocos `Conv2D + MaxPooling` (32→64→128→128 filtros), `Dropout(0.5)`, `Dense(128)` e saída `softmax` com 4 classes. Treino com Adam e *early stopping*.
- **Transfer Learning (VGG16):** VGG16 pré-treinada no ImageNet com os pesos congelados, funcionando como extratora de características. Por cima, uma nova cabeça `GlobalAveragePooling + Dropout + Dense softmax`. A imagem em cinza é replicada para 3 canais e passa pelo `preprocess_input` da VGG16.
- **Avaliação:** os dois modelos são avaliados no mesmo conjunto de teste, que não foi visto no treino, com acurácia, precisão, recall, F1-score e matriz de confusão.

### Protótipo
A função `classificar_ecg()` aplica o mesmo pipeline da Parte 1 a qualquer imagem e retorna as probabilidades de cada classe segundo os dois modelos. O notebook traz:
- **3.1:** uma demonstração estática com um ECG de cada classe;
- **3.2:** uma interface interativa (ipywidgets) com seleção de ECG de teste e **upload de imagem**;
- **3.3:** uma alternativa de upload pelo seletor nativo do Colab (`google.colab.files.upload()`), para o caso de o botão de upload do ipywidgets não responder.

## Resultados (conjunto de teste, 140 imagens)

| Modelo | Acurácia | Precisão (macro) | Recall (macro) | F1 (macro) |
|---|---|---|---|---|
| CNN do zero | 0.950 | 0.952 | 0.949 | 0.950 |
| VGG16 (Transfer Learning) | 0.921 | 0.921 | 0.918 | 0.919 |

O relatório completo por classe e as matrizes de confusão estão no notebook e em `prints/`:

| Print | Conteúdo |
|---|---|
| `cnn_do_zero_metricas.png`, `vgg16_metricas.png` | matriz de confusão e relatório de classificação (precisão, recall e F1 por classe) |
| `cnn_do_zero_curvas.png`, `vgg16_curvas.png` | curvas de acurácia e perda (treino × validação) |
| `comparacao_modelos.png` | tabela comparativa dos dois modelos |
| `prototipo_exemplo_*.png` | saída do protótipo para um ECG de cada classe |

**Leitura dos resultados:** a CNN treinada do zero se saiu melhor que a VGG16 congelada. As características da VGG16 vêm de fotos naturais do ImageNet, e um ECG é um gráfico de linhas finas sobre papel quadriculado, muito diferente desse domínio. Já a CNN do zero aprende filtros específicos para a morfologia das ondas. A classe **Infarto do Miocárdio** teve recall de 1,000 nos dois modelos (36 de 36 casos no teste). As confusões se concentram entre Normal, Batimento Anormal e Histórico de IM. Com 140 imagens de teste, a diferença de 2,9 pontos entre os modelos corresponde a 4 imagens. A análise completa está na seção 2.4 do notebook.

> ⚠️ Protótipo acadêmico treinado com um dataset público de pesquisa. Não substitui avaliação médica.
