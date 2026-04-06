# CNN Image Classifier with PyTorch - CIFAR-10

Projeto de classificação de imagens com **PyTorch** utilizando o dataset **CIFAR-10**.  

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-red?logo=pytorch">
  <img src="https://img.shields.io/badge/Dataset-CIFAR--10-blue">
  <img src="https://img.shields.io/badge/Task-Image%20Classification-green">
  <img src="https://img.shields.io/badge/Status-Completed-success">
</p>

O repositório implementa uma **Rede Neural Convolucional (CNN)** simples, treinada para classificar imagens em **10 classes**:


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
