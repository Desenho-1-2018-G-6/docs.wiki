# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 30/03/2018 | 1.0 | Adicionando estrutura do documento e preenchendo por completo | Guilherme Lacerda e Guilherme Augusto |

***

# Sumário

>[1. Descrição](#1-descrição)

>[2. Atores](#2-atores)

>[3. Pré-Condições](#3-pré-condições)

>[4. Fluxo Básico](#4-fluxo-básico)

>[5. Fluxo Alternativo](#5-fluxo-alternativo)

>[6. Fluxo de Exceção](#6-fluxo-de-exceção)
> * [6.1. FE01 - Nome inválido](#61-fe01---nome-inválido)

>[7. Pós-Condições](#7-pós-condição)

>[8. Regras de Negócio](#8-regras-de-negócio)

***

# 1. Descrição
 <p align="justify"> &emsp;&emsp; Este caso de uso representa a ação do administrador alterar as informações das categorias disponíveis na loja. </p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
|   Ator principal   |   Administrador   |
|   Ator secundário  |      Sistema      |

# 3. Pré-Condições
<p align="justify"> &emsp;&emsp; O usuário deve acessar a plataforma <i>online</i> (<i>website</i>) como administrador, para conseguir alterar as informações das categorias já existentes. </p>

# 4. Fluxo Básico

| Passo | Descrição |
|:----:|:----:|
|   P01   |   O administrador clica na opção para alterar dados das categorias   |
|   P02   |   O administrador seleciona a categoria para ser alterada   |
|   P03   |   O administrador altera as informações solicitadas para edição   |
|   P04   |   O administrador confirma as alterações feitas   |
|   P05   |   O administrador recebe uma mensagem validando a alteração das informaçõse da categoria   |

# 5. Fluxo Alternativo

Não se aplica.

# 6. Fluxo de Exceção

## FE01 - Nome inválido

| Passo | Descrição | Referência |
|:----:|:----:|:----------------:|
|   P01   |   O administrador clica na opção para alterar dados das categorias   |       FB - P01           |
|   P02   |   O administrador seleciona a categoria para ser alterada   |        FB - P02          |
|   P03   |   O administrador altera as informações solicitadas para edição, de forma incorreta   |         FB - P03         |
|   P04   |   O administrador confirma as alterações feitas   |        FB - P04          |
|   P05   |   O administrador recebe uma mensagem invalidando a ação que fere a regra de negócio associada   |        RN01         |

# 7. Pós-Condição
 <p align="justify"> &emsp;&emsp; A categoria será atualizada de acordo com as informações alteradas pelo administrador. </p>

# 8. Regras de negócio


| ID | Descrição | Passo do Fluxo Associado |
|:----:|:----:|:----------------:|
|   RN01   |   O nome da categoria deverá conter caracteres especiais, sendo válidos apenas as letras alfabéticas e o hífen   |        FB - P03 ou FE - P03         |
