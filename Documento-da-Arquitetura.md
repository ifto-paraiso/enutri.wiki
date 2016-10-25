# Enutri: Documento da Arquitetura

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Objetivos e restrições arquiteturais](#3-objetivos-e-restrições-arquiteturais)
* 4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
* 5. [Visão lógica](#5-visão-lógica)

## 1. Introdução

### 1.1. Propósito

Este documento tem por objetivo apresentar uma visão acerca da [[arquitetura|Arquitetura de Software]] a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e favorecer a [[manutenibilidade|Manutenibilidade]] do sistema Enutri.

### 1.2. Escopo

### 1.3. Referências

1. [Framework CakePHP](https://cakephp.org/)

## 2. Representação da Arquitetura

Este documento apresenta a arquitetura como uma série de visões: visão de casos de uso, visão lógica, visão de processos, visão de implantação e visão de implementação. Essas visões são apresentadas como modelos e utilizam a Linguagem Unificada de Modelagem (UML).

## 3. Objetivos e restrições arquiteturais

1. O sistema será implementado utilizando o _framework_ CakePHP;

## 3. Visão de Casos de Uso

Para a compreensão da arquitetura, foram identificados os casos de uso relacionados ao controle de acesso, bem como cinco casos de uso para exemplificar operações CRUD (criação, recuperação, alteração, e exclusão) básicas do sistema.

| Caso de Uso  | Descrição                    |
|--------------|------------------------------|
| [[UC-11.01]] | Login                        |
| [[UC-11.02]] | Logout                       |
| [[UC-11.03]] | Conceder Permissão           |
| [[UC-01.01]] | Listar Unidades Executoras   |
| [[UC-01.02]] | Visualizar Unidade Executora |
| [[UC-01.03]] | Cadastrar Unidade Executora  |
| [[UC-01.04]] | Editar Unidade Executora     |
| [[UC-01.05]] | Excluir Unidade Executora    |

## 4. Visão lógica

### 4.1. Visão geral

O Enutri utiliza o _framework_ CakePHP, o qual disponibiliza uma estrutura arquitetural baseada no modelo MVC (_Model_-_View_-_Controller_), que busca separar a lógica de negócio da apresentação dos dados. O modelo MVC possui as seguintes partes fundamentais:

* **Camada de Modelo (_Model_)** - responsável pela lógica de negócio, recuperação, persistência de dados, validação e transformação de dados;
* **Camada de Visão (_View_)** - responsável pela apresentação dos dados oriundos da camada de modelo;
* **Camada de Controle (_Controller_)** - responsável por receber as requisições dos usuários e delegar responsabilidades aos participantes corretos. Além disso, também realiza as ações de autenticação e controle de acesso.

![](https://github.com/renatouchoa/enutri/blob/artefatos/arquitetura/Vis%C3%A3o%20Geral.png)

### 4.2. Diagrama de Pacotes

![Diagrama de Pacotes da Arquitetura](https://github.com/renatouchoa/enutri/blob/artefatos/arquitetura/Vis%C3%A3o%20L%C3%B3gica%20(Pacotes).png)

### 4.2. Diagramas de Classes

#### 4.2.1. Camada de controle

#### 4.2.2. Camada de modelo

#### 4.2.3. Camada de visão

## 5. Visão da implantação