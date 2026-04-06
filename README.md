# CNN Image Classifier with PyTorch - CIFAR-10

Projeto de classificação de imagens com **PyTorch** utilizando o dataset **CIFAR-10**.  
O repositório implementa uma **Rede Neural Convolucional (CNN)** simples, treinada para classificar imagens em **10 classes**:

- plane
- car
- bird
- cat
- deer
- dog
- frog
- horse
- ship
- truck

  <img width="480" height="367" alt="image" src="https://github.com/user-attachments/assets/21aa32e7-51f3-426e-9d97-36b4db555ca9" />

Além do treinamento e da avaliação no conjunto de teste do CIFAR-10, o projeto também realiza **inferência em imagens externas** usando um modelo previamente treinado.

---

## Objetivo

Este projeto tem como finalidade demonstrar, de forma prática, um pipeline clássico de visão computacional com PyTorch, cobrindo:

1. **Importação das bibliotecas**
2. **Pré-processamento das imagens**
3. **Download e carregamento do dataset CIFAR-10**
4. **Construção da arquitetura da CNN**
5. **Definição da função de perda e do otimizador**
6. **Treinamento da rede**
7. **Salvamento e carregamento dos pesos**
8. **Avaliação no conjunto de teste**
9. **Predição em imagens personalizadas**

---

## Estrutura do repositório

```bash
CNN-Image-Classifier-with-Pytorch-CIFAR10/
├── main.ipynb
├── trained_net.pth
├── example1.jpg
├── example2.jpg
├── example3.jpg
├── example4.jpg
└── example5.jpg
