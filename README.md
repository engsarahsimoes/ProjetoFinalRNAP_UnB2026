# ProjetoFinalRNAP_UnB2026
Avaliação da generalização espacial da arquitetura SEqSI no reconhecimento de sinais de trânsito utilizando o GTSRB.
# Projeto Final RNAP — UnB 2026

## Avaliação da Generalização Espacial da Arquitetura SEqSI no Reconhecimento de Sinais de Trânsito com Aumento de Dados por Escala

**Autora:** Sarah Simões  
**Instituição:** Universidade de Brasília (UnB)  
**Disciplina:** Redes Neurais e Aprendizado Profundo — 2026/2  
**Professor:** Díbio Borges  

## 1. Objetivo

Avaliar o efeito do aumento de dados por escala espacial no desempenho da arquitetura *Scale-Equivariant Shift-Invariant* (SEqSI) na classificação de sinais de trânsito do conjunto GTSRB.

O projeto compara duas configurações da mesma arquitetura:

- **SEqSI de referência:** treinada com escala espacial fixa.
- **SEqSI com aumento de escala:** treinada com fatores aleatórios entre 50% e 100%.

## 2. Fundamentação científica

A arquitetura utilizada é baseada no artigo:

Messaoudi et al. (2026). *Designing Affine-Invariant Neural Networks for Photometric Corruption Robustness and Generalization*. ICLR 2026.

Artigo: https://openreview.net/forum?id=fhEwTOLYNZ

Implementação oficial: https://github.com/MounirMessaoudi/SEqSi

O SEqSI foi originalmente proposto para transformações fotométricas. Este projeto investiga experimentalmente seu desempenho diante de alterações de escala espacial, sem modificar a arquitetura original.

## 3. Conjunto de dados

Foi utilizado o *German Traffic Sign Recognition Benchmark* (GTSRB), com 43 classes de sinais de trânsito.

| Conjunto | Quantidade de imagens |
|---|---:|
| Treinamento | 23.976 |
| Validação | 2.664 |
| Teste oficial | 12.630 |

## 4. Configuração experimental

- Arquitetura: SEqSI, configuração ResNet-20.
- Entrada: 64 × 64 pixels, RGB.
- Épocas: 60.
- Otimizador: SGD.
- Taxa inicial de aprendizagem: 0,05.
- Momentum: 0,9.
- Weight decay: 0,0005.
- Batch size: 64.
- Função de perda: Cross-Entropy.
- Agendador: CosineAnnealingLR.
- Critério de seleção do checkpoint: maior acurácia de validação.

## 5. Escalas avaliadas

Os dois modelos foram avaliados nas escalas espaciais de:

**100%, 75%, 50%, 40% e 30%.**

As imagens foram redimensionadas proporcionalmente e centralizadas em uma entrada de 64 × 64 pixels, com preenchimento cinza RGB (128, 128, 128).

## 6. Resultados experimentais

| Escala | SEqSI referência | SEqSI com aumento de escala |
|---|---:|---:|
| 100% | 90,82% | 92,92% |
| 75% | 91,82% | 94,24% |
| 50% | 81,73% | 92,64% |
| 40% | 55,84% | 80,17% |
| 30% | 14,54% | 31,08% |

O modelo treinado com aumento de escala apresentou maior acurácia em todas as escalas avaliadas. Entretanto, ambos apresentaram degradação significativa em 30%.

Os resultados correspondem às condições experimentais implementadas e não constituem demonstração de invariância matemática à escala espacial.

## 7. Código e resultados

O notebook disponibilizado neste repositório contém os procedimentos de preparação dos dados, treinamento, recuperação de checkpoints, avaliação dos modelos, cálculo de métricas e geração de gráficos.

Os checkpoints, históricos de treinamento, resultados em CSV e figuras estão armazenados no Google Drive:

https://drive.google.com/drive/folders/1ARKS8c0vbP2emnSY89mgtKu2C557rYmt

**Nota:** a reprodução das avaliações requer acesso aos arquivos de dados, às dependências computacionais e aos checkpoints correspondentes.

## 8. Limitações

Os experimentos utilizaram uma execução de treinamento por configuração. A divisão de validação foi realizada por imagem e as transformações espaciais foram aplicadas aos recortes completos do GTSRB, com preenchimento artificial.

Essas condições devem ser consideradas na interpretação dos resultados.

## 9. Referências principais

MESSAOUDI, M. et al. *Designing Affine-Invariant Neural Networks for Photometric Corruption Robustness and Generalization*. ICLR, 2026.

STALLKAMP, J. et al. *The German Traffic Sign Recognition Benchmark: A Multi-Class Classification Competition*. IJCNN, 2011.

SHORTEN, C.; KHOSHGOFTAAR, T. M. *A Survey on Image Data Augmentation for Deep Learning*. Journal of Big Data, 2019.
