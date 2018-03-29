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
<p align="justify"> &emsp;&emsp;Permite com que o usuário realize o login. Nesse processo é solicitado o e-mail e a senha correspondente com o cadastro realizado, no UC01. A questão da realização do login dá-se apenas pela verificação das informações no banco de dados.</p>

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
|   Ator(es) Principal(ais)  | Usuário e Cliente     |

# 3. Pré-Condições
 <p align="justify"> &emsp;&emsp;O usuário e/ou cliente deve acessar a plataforma <i>online</i> (<i>website</i>) e já ter realizado o cadastro ([UC01](https://github.com/Desenho-1-2018-G-6/docs/wiki/Realizar-Cadastro)).</p>

# 4. Fluxo Básico
## FB01 - Realizar <i>login</i> diretamente

| Passo (P) | Descrição |
|:----:|:----:|
| P01 |   O usuário acessa a plataforma <i>online</i>  |
| P02 |   O usuário clica na opção de <i>login</i>     |
| P03 |   O usuário preenche os dados nos campos indicados   |
| P04 |   O usuário seleciona o botão de confirmação   |
| P05 |   O sistema valida os campos digitados   |

## FB02 - Realizar <i>login</i> passivamente

| Passo | Descrição |
|:----:|:----:|
| P01 | O cliente acessa a plataforma |
| P02 | O cliente insere os produtos que deseja comprar no carrinho |
| P03 | O cliente acessa o carrinho |
| P04 | O cliente conclui a compra |
| P05 | O sistema exige o login para a conclusão da compra |
| P06 | O cliente clica na opção de login |
| P07 | O cliente preenche os dados nos campos indicados |
| P08 | O cliente seleciona o botão de confirmação |
| P09 | O sistema valida os campos digitados |

# 5. Fluxo Alternativo

 <p align="justify"> &emsp;&emsp;Não se aplica.</p>


# 6. Fluxo de Exceção

| Passo | Descrição | Referência |
|:----:|:----:|:----------------:|
| P01 | O usuário ou cliente clica no botão de login |  FB01 - P02 ou FB02 - P06|
| P02 | O usuário ou cliente preenche um campo incorretamente | FB01 - P03 ou FB02 - P07 |
| P03 | O sistema apresenta uma mensagem de erro ao usuário | - |

# 7. Pós-Condição
<p align="justify"> &emsp;&emsp;O cliente e/ou usuário está permitido para concluir a compra e navegar por completo no <i>site</i>.</p>

# 8. Regras de negócio


| ID | Descrição | Passo do Fluxo Associado |
|:----:|:----:|:----------------:|
| RN01 | Utilizar o modelo básico de email : example@domínio . | - |
| RN02 | O sistema certifica-se que o email e a senha são inválidos ou se o email já consta na base de dados | FB01 - P05 ou FB02 - P09 |
