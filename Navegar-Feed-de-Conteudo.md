# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 02/04/2018 | 1.0 | Adicionando estrutura do documento e preenchendo por completo | Guilherme Lacerda e Guilherme Augusto |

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

&emsp;&emsp; Permitir com que o usuário e/ou o [usuário cadastrado](https://github.com/Desenho-1-2018-G-6/docs/wiki/Realizar-Cadastro) navegue pelo _feed_ de conteúdo, visualizando produtos em destaque.

# 2. Atores

| Tipo | Nome |
|:----:|:----:|
| Ator Principal  | Usuário e/ou usuário cadastrado |
| Ator Secundário | Sistema |

# 3. Pré-Condições

&emsp;&emsp; Necessita-se que acesse o site antes de navegar pelo _feed_ de conteúdo.

# 4. Fluxo Básico

## FB01

| Passo | Descrição |
|:----:|:----:|
| P01 | O usuário e/ou usuário cadastrado acessa a página inicial do site |
| P02 | O sistema disponibilizará conteúdos em destaque na página inicial |
| P03 | O usuário e/ou usuário cadastrado tem acesso ao conteúdo disponibilizados |
| P04 | O usuário e/ou usuário cadastrado navega e interage com o conteúdo |
| P05 | O sistema encerra o fluxo básico |

# 5. Fluxo Alternativo

&emsp;&emsp; Não se aplica.

# 6. Fluxo de Exceção

&emsp;&emsp; Não se aplica.


# 7. Pós-Condição

&emsp;&emsp; O usuário conseguirá visualizar todos os conteúdos em destaque na página inicial do site.

# 8. Regras de negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:----:|:----------------:|
| RN01 | Serão carregados no máximo 20 itens por página | FB01 - P02 |
