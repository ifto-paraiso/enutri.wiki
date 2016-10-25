# Enutri: Modelo de Domínio

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Entidades](#2-entidades)
    * 2.1. [Alimento](#21-alimento)
    * 2.2. [Unidade de Medida](#22-unidade-de-medida)
    * 2.3. [Unidade Executora](#23-unidade-executora)
    * 2.4. [Exercício](#24-exercício)
    * 2.5. [Usuário](#25-usuário)
    * 2.6. [Grupo de Usuários](#26-grupo-de-usuários)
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

### 2.3. Unidade Executora

Unidade de ensino onde a alimentação escolar é diretamente executada. No contexto do município de Paraíso do Tocantins, as Unidades Executoras são as escolas e creches municipais. Também chamada de UEx (sigla).

#### Atributos

| Atributo         | Descrição                                                            |
|------------------|----------------------------------------------------------------------|
| nome             | Nome completo da UEx.                                                |
| nome reduzido    | Forma abreviada do nome da UEx.                                      |
| email            | Endereço de email da UEx.                                            |
| nome reduzido    | Forma abreviada do nome da UEx.                                      |
| endereço         | Endereço (logradouro e número) onde a UEx está localizada.           |
| bairro           | Bairro onde a UEx está localizada.                                   |
| município        | Município onde a UEx está localizada.                                |
| telefone 1       | Número de telefone da UEx.                                           |
| telefone 2       | Número de telefone alternativo da UEx.                               |

#### Relacionamentos

| Entidade           | Relação            | Descrição |
|--------------------|--------------------|-----------|
| Unidade Federativa | uf                 | Unidade Federativa (estado ou DF) onde a UEx está localizada. |

### 2.4. Exercício

Período anual em que ocorre a execução da alimentação escolar.

#### Atributos

| Atributo               | Descrição                                                                  |
|------------------------|----------------------------------------------------------------------------|
| ano                    | Ano correspondente ao Exercício.                                           |
| nome do responsável    | Nome do responsável pelo Exercício (geralmente o(a) prefeito(a) municipal. P. ex. _José da Silva Santos_).|
| função do responsável  | Nome da função do responsável pelo Exercício (p. ex. _prefeito(a) municipal_)|

#### Relacionamentos

| Entidade           | Relação            | Descrição |
|--------------------|--------------------|-----------|
| Unidade Executora  | Participante       | Unidade Executora que participa do Exercício. |

### 2.5. Usuário

Usuário do sistema.

#### Atributos

| Atributo         | Descrição |
|------------------|-----------|
| nome             | Nome completo do Usuário. |
| email            | Endereço de email do Usuário. |
| nome             | Nome completo do Usuário. |
| crn              | Número do registro no Conselho Regional de Nutrição (necessário para nutricionistas). |
| endereço         | Endereço (logradouro e número) do usuário. |
| bairro           | Bairro da residência do Usuário. |
| município        | Município da residência do Usuário. |
| telefone         | Telefone residencial do usuário. |
| celular          | Telefone celular do Usuário. |

#### Relacionamentos

| Entidade           | Relação            | Descrição |
|--------------------|--------------------|-----------|
| Unidade Federativa | uf                 | Unidade Federativa (estado ou DF) da residência do usuário. |
| Grupo de Usuários  | grupo              | Grupo de usuários ao qual o usuário pertence. |

### 2.6. Grupo de Usuários

Categoria de usuários do sistema. 

#### Atributos

| Atributo               | Descrição |
|------------------------|-----------|
| nome                   | Nome que descreve o grupo de usuários. |

#### Relacionamentos

> Nenhum relacionamento da perspectiva do Grupo de Usuários.

## 3. Diagrama de Classes de Domínio

![](https://github.com/renatouchoa/enutri/blob/artefatos/analise/Diagrama%20de%20Classes%20do%20Dom%C3%ADnio.png)