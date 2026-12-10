# Classificação de caracteres Braille

Trabalho final (M3) da disciplina de **Processamento de Imagens** da Universidade do Vale do Itajaí (UNIVALI). O projeto compara duas formas de reconhecer as 26 letras do alfabeto Braille em imagens: um pipeline clássico de processamento de imagens, sem aprendizado de máquina, e uma rede neural convolucional (CNN).

## O que o trabalho investiga

Cada letra Braille é representada por uma cela de **3 linhas por 2 colunas**. A partir de imagens em tons de cinza, o sistema precisa localizar essa grade e decidir quais das seis posições contêm pontos. O conjunto usado tem 1.560 imagens de 28 × 28 pixels, com três tipos de distorção: deslocamento (`whs`), rotação (`rot`) e alteração de brilho (`dim`).

O notebook `M3_PDI_codigo_final.ipynb` contém o experimento completo. Ele começa com a preparação e análise dos dados, implementa e compara os dois métodos, avalia os resultados e inclui funções para testar imagens próprias e usar a câmera no Google Colab.

## Métodos

### Etapa 1 — processamento de imagens sem aprendizado de máquina

O primeiro método transforma cada imagem em uma máscara binária e lê a cela usando regras geométricas:

1. Aplica o limiar de **Otsu** para separar pontos e fundo conforme o brilho de cada imagem.
2. Usa uma abertura morfológica 2 × 2 para remover manchas pequenas.
3. Calcula projeções por linha e coluna e seus histogramas acumulativos para localizar a grade, mesmo quando ela está deslocada.
4. Corrige a inclinação estimada da cela usando a concentração das projeções.
5. Divide a imagem em uma grade 3 × 2 e classifica cada posição pela densidade de pixels.

As funções centrais — como o cálculo de Otsu, os acumulados e a localização da grade — são implementadas no notebook. As comparações mostram por que cada decisão ajuda: Otsu lida melhor com mudanças de brilho, a âncora acompanha deslocamentos e a abertura 2 × 2 preserva pontos que podem ser cortados na borda. Neste conjunto, remover o filtro Gaussiano melhorou o resultado.

### Etapa 2 — rede neural convolucional

A CNN usa a mesma divisão de dados. Sua arquitetura foi pensada para reconhecer padrões em diferentes escalas: as primeiras camadas observam partes dos pontos, e as seguintes cobrem mais da cela. As variações de treino (*augmentation*) simulam deslocamento, rotação e brilho, com faixas medidas nas imagens de treino.

O notebook compara oito configurações, cada uma treinada com três sementes. A configuração é escolhida com os resultados da validação; o conjunto de teste é reservado para a avaliação final. A melhor configuração usa a imagem endireitada pelo método da Etapa 1 como entrada e dispensa augmentation de rotação.

## Resultados reportados

| Método | Resultado no teste | Observação |
| --- | ---: | --- |
| Processamento de imagens (Etapa 1) | **97,4%** (304/312) | 100% em brilho, 98,1% em rotação e 94,2% em deslocamento |
| CNN (Etapa 2) | **99,7%** (311/312) | 100% em brilho e deslocamento; 99,0% em rotação |

Os números acima são os registrados no relatório e na apresentação do trabalho. A análise dos erros relaciona as falhas a pontos que saem do enquadramento e à ambiguidade de celas giradas em 180°.

## Dados e avaliação

Na primeira célula de preparação, o notebook clona o repositório da disciplina [VielF/ColabProjects](https://github.com/VielF/ColabProjects) e procura as imagens em `dataset/DatasetBraile/Option1/Braille Dataset/Braille Dataset`.

O particionamento é estratificado por letra e distorção, com semente 42:

- **Treino:** 1.092 imagens (14 por letra e distorção), para calibrar medidas e treinar os modelos.
- **Validação:** 156 imagens (2 por letra e distorção), para comparar configurações e escolher a final.
- **Teste:** 312 imagens (4 por letra e distorção), para medir o resultado final.

**Limite da avaliação:** as variações de uma mesma letra derivam de uma única foto original. Assim, o teste mede a robustez às três distorções desse conjunto, mas não comprova generalização para novas fotos, celas ou condições de iluminação. O notebook também oferece um fluxo de inferência com imagens próprias e câmera, que pode ser usado como avaliação complementar.

## Como executar no Google Colab

1. Abra [`M3_PDI_codigo_final.ipynb`](M3_PDI_codigo_final.ipynb) no GitHub e escolha **Open in Colab** — ou acesse [abrir diretamente no Colab](https://colab.research.google.com/github/Durustick/M3-PDI/blob/main/M3_PDI_codigo_final.ipynb).
2. No Colab, selecione um ambiente Python. Para treinar as configurações da CNN em tempo razoável, recomenda-se ativar uma GPU nas configurações de ambiente de execução.
3. Execute as células em ordem. O notebook baixa o conjunto de dados da disciplina e gera arquivos auxiliares, como `split.csv`, gráficos e evidências.
4. Para classificar uma imagem, use a seção de inferência do notebook. A seção de câmera usa recursos do Colab quando executada nesse ambiente.

Não é necessário montar o Google Drive para executar o fluxo principal. As imagens do conjunto são baixadas pelo próprio notebook. A etapa completa de treinamento compara 24 execuções de CNN e pode levar dezenas de minutos, dependendo do ambiente.

## Arquivos deste repositório

- [`M3_PDI_codigo_final.ipynb`](M3_PDI_codigo_final.ipynb) — notebook com dados, implementação, experimentos, avaliação e inferência.
- [`m3 pdi/M3 PDI.pptx`](m3%20pdi/M3%20PDI.pptx) — apresentação do trabalho.
- [`m3 pdi/Relatório M3 PDI (2).docx`](m3%20pdi/Relat%C3%B3rio%20M3%20PDI%20(2).docx) — relatório técnico com metodologia, resultados e limitações.

## Créditos

Trabalho desenvolvido por **Eduardo Rustick**, **João Paulo Tomazoni dos Santos** e **Nickolas Campestrini Roeder**, para a disciplina de Processamento de Imagens, ministrada pelo Prof. Felipe Viel — UNIVALI, 2026.
