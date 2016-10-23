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

| Classe       | Descrição |
|--------------|-----------|
| `Controller` |  |

#### 2.1.1.1. _Components_ `Cake\Controller\Component`

| Classe      | Descrição|
|-------------|---------|
| `Component` |  |
| `Auth`      |  |

### 2.1.2. Mapeamento objeto-relacional `Cake\ORM`

#### 2.1.2.1. Tabelas `Cake\ORM\Table`

#### 2.1.2.2. Entidades `Cake\ORM\Entity`

### 2.1.3. Camada de visão `Cake\View`

#### 2.1.3.

## 2.2. Pacotes da aplicação `Enutri`

### 2.2.1 Camada de Controle `Enutri\Controller`

#### 2.2.1.1. Componentes `Enutri\Controller\Component`

### 2.2.2. Camada de Modelo `Enutri\Model`

#### 2.2.2.1. Tabelas `Enutri\Model\Table`

#### 2.2.2.2. Entidades `Enutri\Model\Entity`

### 2.2.3. Camada de visão `Enutri\View`

#### 2.2.3.1. Helpers `Enutri\View\Helper`

## 3. Objetivos e restrições arquiteturais

## 4. Visão de Casos de Uso

## 5. Visão lógica