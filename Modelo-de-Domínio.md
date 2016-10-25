# Enutri: Modelo de Domínio

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Entidades](#2-entidades)
* 3. [Diagrama de Classes de Domínio](#3-diagrama-de-classes-de-domínio)

## 1. Introdução

## 2. Entidades

### 2.1. Alimento

Gênero alimentício utilizado nas preparações e cardápios. Por exemplo: arroz, feijão, farinha de trigo, maçã, etc. 

#### Atributos

| Atributo | Descrição                                                            |
|----------|----------------------------------------------------------------------|
| nome     | Nome que descreve o alimento.                                        |
| fator    | Fator de conversão entre a unidade de consumo e a unidade de compra. |

#### Relacionamentos

| Entidade          | Relação            | Descrição |
|-------------------|--------------------|-----------|
| Unidade de Medida | unidade de consumo | Unidade de medida utilizada para medir o alimento nos cardápios e preparações. |
| Unidade de Medida | unidade de compra  | Unidade de medida utilizada nas compras do alimento. |

### 2.2. Unidade de Medida

Unidade de medida utilizada para medir os alimentos. Por exemplo: quilograma, miligrama, grama, litro, etc. 

#### Atributos

| Atributo | Descrição                                                            |
|----------|----------------------------------------------------------------------|
| nome     | Nome que descreve a Unidade de Medida (p. ex. _Quilograma_).         |
| sigla    | Sigla da Unidade de Medida (p. ex. _kg_).                            |

#### Relacionamentos

> Nenhum relacionamento da perspectiva da Unidade de Medida.

## 3. Diagrama de Classes de Domínio

![](https://github.com/renatouchoa/enutri/blob/artefatos/analise/Diagrama%20de%20Classes%20do%20Dom%C3%ADnio.png)