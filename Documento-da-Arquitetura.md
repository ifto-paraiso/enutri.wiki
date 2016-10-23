# Enutri: Documento da Arquitetura

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Objetivos e restrições arquiteturais](#3-objetivos-e-restrições-arquiteturais)
* 4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
* 5. [Visão lógica](#5-visão-lógica)

## 1. Introdução

Este documento tem por objetivo apresentar uma visão acerca da [[arquitetura|Arquitetura de Software]] a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e favorecer a [[manutenibilidade|Manutenibilidade]] do sistema Enutri.

## 2. Representação da Arquitetura

A arquitetura do Enutri está baseada no framework PHP CakePHP, o qual divide a aplicação em três camadas lógicas: modelo, visão e controle.

## 2.1. Pacotes do _framework_ `Cake`

O pacote-raiz do framework contém todas as classes-base para o funcionamento da aplicação.

### 2.1.1. Camada de Controle `Cake\Controller`

Pacote contendo classes-base da camada de controle. 

| Classe       | Descrição                                           |
|--------------|-----------------------------------------------------|
| `Controller` | Classe-base de todos os controladores da aplicação. |

#### 2.1.1.1. _Components_ `Cake\Controller\Component`

Pacote contendo classes auxiliares dos controladores, fornecendo funcionalidades que são compartilhadas entre eles.

| Classe      | Descrição                                        |
|-------------|--------------------------------------------------|
| `Component` | Classe-base de todos os components da aplicação. |
| `Auth`      | Componente de autenticação.                      |

### 2.1.2. Mapeamento objeto-relacional `Cake\ORM`

Pacote contendo as classes do mapeamento objeto-relacional.

#### 2.1.2.1. Tabelas `Cake\ORM\Table`

| Classe      | Descrição                                                                        |
|-------------|----------------------------------------------------------------------------------|
| `Table`     | Classe para mapear uma entidade em um registro no banco de dados, e vice-versa.  |

#### 2.1.2.2. Entidades `Cake\ORM\Entity`

| Classe      | Descrição                                                          |
|-------------|--------------------------------------------------------------------|
| `Entity`    | Representação de um registro do banco de dados na forma de objeto. |

### 2.1.3. Camada de visão `Cake\View`

Pacote contendo as classes-base da camada de visão.

| Classe      | Descrição|
|-------------|---------|
| `View`      |  |
| `Helper`    ||

#### 2.1.3.

## 2.2. Pacotes da aplicação `Enutri`

Pacote contendo as classes específicas do sistema Enutri.

### 2.2.1 Camada de Controle `Enutri\Controller`

| Classe                 | Descrição|
|------------------------|-----------------------------------------------------------------------------------------|
| `AppController`        | Classe-base de todos os demais controllers da aplicação.                                |
| `UexsController`       | Controlador da gestão de [[Unidades Executoras|Unidade Executora]].                     |
| `ExerciciosController` | Controlador da gestão de [[Exercícios|Exercício]].                                      |
| `NutrientesController` | Controlador da gestão de [[Nutrientes|Nutriente]].                                      |
| `ReferenciasController`| Controlador da gestão de [[Referências Nutricionais|Referência Nutricional]].           |
| `AlimentosController`  | Controlador da gestão de [[Alimentos|Alimento]].                     |

> **TODO**: Concluir a relação de controllers

#### 2.2.1.1. _Components_ `Enutri\Controller\Component`

| Classe      | Descrição|
|-------------|---------|
| `AppComponent` |  |
| `AclComponent` |  |

### 2.2.2. Camada de Modelo `Enutri\Model`

#### 2.2.2.1. Tabelas `Enutri\Model\Table`

| Classe      | Descrição|
|-------------|---------|
| `AppTable` |  |
| `Uexs`      |  |

#### 2.2.2.2. Entidades `Enutri\Model\Entity`

| Classe      | Descrição|
|-------------|---------|
| `Uex` |  |

### 2.2.3. Camada de visão `Enutri\View`

| Classe      | Descrição|
|-------------|---------|
| `AppView` |  |

#### 2.2.3.1. Helpers `Enutri\View\Helper`

| Classe      | Descrição|
|-------------|---------|
| `ButtonHelper` |  |
| `ButtonGroupHelper`      |  |
| `ToolbarHelper`      |  |

## 3. Objetivos e restrições arquiteturais

## 4. Visão de Casos de Uso

## 5. Visão lógica