

-----

# ⚔️ WAR Digital: Cadastro de Territórios (Nível Novato)

Este projeto marca o início do desenvolvimento de uma versão digital do jogo de estratégia **War** em C. A fase atual, Nível Novato, concentra-se na **estrutura de dados básica** para representar e gerenciar os territórios do mapa.

## 🎯 Objetivo

Implementar a base de dados do jogo, utilizando um **vetor de `structs`** para cadastrar e listar as informações essenciais de 5 territórios: **Nome**, **Cor do Exército** e **Quantidade de Tropas**.

## ✨ Funcionalidades

  * **Estrutura de Dados Composta:** Definição da `struct Territorio` usando `typedef` para melhorar a legibilidade.
  * **Cadastro:** Permite o cadastro interativo de 5 territórios.
  * **Controle de Buffer:** Uso de uma função auxiliar (`limparBuffer()`) para garantir a correta leitura dos dados após o uso do `scanf`.
  * **Listagem:** Exibe de forma clara e organizada os dados de todos os territórios cadastrados.

## 🛠️ Requisitos Técnicos

  * **Linguagem de Programação:** C
  * **Compilador:** GCC (Recomendado)
  * **Bibliotecas:** `<stdio.h>` e `<string.h>`

## 📂 Estrutura Central de Dados

O código utiliza a seguinte estrutura para representar cada território:

```c
typedef struct {
    char nome[30];      // Nome do território
    char cor[10];       // Cor do exército que o domina
    int tropas;         // Número de exércitos no território
} Territorio;
```

O mapa é armazenado como um array estático (`Territorio mapa[5]`).

## 🚀 Como Compilar e Executar

Siga estas instruções para rodar o projeto no seu terminal (CMD, PowerShell, Bash, etc.):

1.  **Salve o Código:** Salve o código-fonte C em um arquivo (ex: `war_cadastro.c`).

2.  **Navegue:** Abra seu terminal e vá para o diretório onde o arquivo está salvo.

3.  **Compile:** Use o compilador GCC para gerar o arquivo executável:

    ```bash
    gcc war_cadastro.c -o war_cadastro
    ```

4.  **Execute:** Rode o programa e siga as instruções na tela para cadastrar os 5 territórios:

    ```bash
    ./war_cadastro
    # ou, no Windows:
    war_cadastro.exe
    ```

## ⏭️ Próximos Passos (Nível Aventureiro)

Esta base simples de dados será expandida para o próximo nível do desafio, onde serão introduzidos:

  * **Lógica de Ataque/Batalha** entre territórios.
  * **Alocação Dinâmica de Memória** (`malloc`/`calloc`/`free`) e **Ponteiros** para um sistema mais flexível e eficiente.
  * **Modularização do Código** (`.h` e `.c`) para melhor manutenibilidade.