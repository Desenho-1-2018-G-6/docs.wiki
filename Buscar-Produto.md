# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 28/03/2018 | 1.0 | Adicionando estrutura do documento e preenchendo por completo | Guilherme Lacerda e Guilherme Augusto |

***

# Sumário

>[1. Descrição](#1-descrição)

>[2. Atores](#2-atores)

>[3. Pré-Condições](#3-pré-condições)

>[4. Fluxo Básico](#4-fluxo-básico)

>[5. Fluxo Alternativo](#5-fluxo-alternativo)

>[6. Fluxo de Exceção](#6-fluxo-de-exceção)

>[7. Pós-Condições](#7-pós-condição)

>[8. Regras de Negócio](#8-regras-de-negócio)

***

# 1. Descrição
 <p align="justify"> &emsp;&emsp; Este caso de uso permite com que o usuário e/ou cliente busque por determinados produtos com a ferramenta de busca disponibilizada.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
|  Ator(es) Principal(ais)  |   Usuário e/ou Usuário cadastrado   |
| Ator Secundário | Sistema |

# 3. Pré-Condições

 <p align="justify"> &emsp;&emsp; O usuário e/ou Usuário cadastrado deve acessar a plataforma <i>online</i>.</p>

# 4. Fluxo Básico

## FB01

| Passo | Descrição |
|:----:|:----:|
| P01 | O usuário e/ou usuário cadastrado localiza a ferramenta de busca no site |
| P02 | O usuário e/ou usuário cadastrado clica na ferramenta e digita a(s) palavra(s) chave(s) que se relaciona com o produto desejado |
| P03 | O sistema encontra o produto com um algoritmo de busca |
| P04 | O sistema exibe para o usuário e/ou usuário cadastrado o produto encontrado |

# 5. Fluxo Alternativo

<p align="justify"> &emsp;&emsp;Não se aplica.</p>

# 6. Fluxo de Exceção

| Passo | Descrição | Referência |
|:----:|:----:|:----------------:|
|   P01   | O usuário procura por um produto   | FB01-P02 |
|   P02   | O sistema não encontra o produto desejado | FB01-P03/P04 |
|   P03   | O sistema exibe mensagem de produto não encontrado | - |

# 7. Pós-Condição

 <p align="justify"> &emsp;&emsp; Após o usuário e/ou usuário cadastrado clicar no produto a sua escolha que foi exibido pelo sistema, é redirecionado para a página de descrição do produto.</p>

# 8. Regras de negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:----:|:----------------:|
| RN01 | O usuário deverá usar palavras chaves de até 50 caracteres | FB01 - P02 |
