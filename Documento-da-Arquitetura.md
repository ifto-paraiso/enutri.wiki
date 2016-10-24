# Enutri: Documento da Arquitetura

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
    * 2.1. [Pacotes do _Framework_ `Cake`](#21-pacotes-do-framework-cake)
        * 2.1.1. [Camada de Controle `Cake\Controller`](#211-camada-de-controle-cakecontroller)
            * 2.1.1.1. [_Components_ `Cake\Controller\Component`](#2111-components-cakecontrollercomponent)
        * 2.1.2. [Mapeamento Objeto-Relacional `Cake\ORM`](#212-mapeamento-objeto-relacional-cakeorm)
            * 2.1.2.1. [_Behaviors_ `Cake\ORM\Behavior`](#2121-behaviors-cakeormbehavior)
        * 2.1.3. [Camada de Visão `Cake\View`](#213-camada-de-visão-cakeview)
            * 2.1.3.1 [Helpers `Cake\View\Helper`](#2131-helpers-cakeviewhelper)
    * 2.2. [Pacotes da aplicação `Enutri`](#22-pacotes-da-aplicação-enutri)
        * 2.2.1. [Camada de controle `Enutri\Controller`](#221-camada-de-controle-enutricontroller)
            * 2.2.1.1. [_Components_ `Enutri\Controller\Component`](#2211-components-enutricontrollercomponent)
        * 2.2.2. [Camada de modelo `Enutri\Model`](#222-camada-de-modelo-enutrimodel)
            * 2.2.2.1. [Tabelas `Enutri\Model\Table`](#2221-tabelas-enutrimodeltable)
            * 2.2.2.2. [Entidades `Enutri\Model\Entity`](#2222-entidades-enutrimodelentity)
            * 2.2.2.3. [_Behaviors_ `Enutri\Model\Behavior`](#2223-behaviors-enutrimodelbehavior)
        * 2.2.3. [Camada de visão `Enutri\View`](#223-camada-de-visao-enutriview)
    * 2.3. [_Templates_](#23-templates)
        * 2.3.1. [_Elements_](#231-elements)
        * 2.3.2. [_Layouts_](#232-layouts)
        * 2.3.3. [Extensão (herança) de _templates_](#233-extensão-herança-de-templates)
    * 2.4. [Funções globais](#24-funções-globais)
    * 2.5. [Arquivos de configuração](#25-arquivos-de-configuração)
* 3. [Objetivos e restrições arquiteturais](#5-objetivos-e-restrições-arquiteturais)
* 4. [Visão de Casos de Uso](#6-visão-de-casos-de-uso)
* 5. [Visão lógica](#7-visão-lógica)

## 1. Introdução

Este documento tem por objetivo apresentar uma visão acerca da [[arquitetura|Arquitetura de Software]] a ser utilizada de modo a estabelecer um padrão de projeto e possibilitar uma melhor modularização e favorecer a [[manutenibilidade|Manutenibilidade]] do sistema Enutri.

O sistema utiliza o _framework_ CakePHP, que oferece um enorme biblioteca com inúmeros recursos. No entanto, este documento descreve apenas os pacotes (_namespaces_) e classes relevantes ao entendimento da arquitetura do projeto.

Este documento utiliza a denominação em língua inglesa dos pacotes (_namespaces_) e classes para evitar ambiguidades.

## 2. Representação da Arquitetura

A arquitetura do Enutri está baseada no framework PHP CakePHP, o qual divide a aplicação em três camadas lógicas: modelo, visão e controle, as quais estão organizadas em dois [[pacotes|Pacote]]-base: [`Cake`](#21-pacotes-do-framework-cake) e [`Enutri`](#22-pacotes-da-aplicação-enutri).

Os nomes dos pacotes (_namespaces_) estão linkados para as suas páginas da documentação oficial do [CakePHP](http://api.cakephp.org).

## 2.1. Pacotes do _framework_ [`Cake`](http://api.cakephp.org/3.3/namespace-Cake.html)

O pacote-raiz do framework contém todas as classes-base para o funcionamento da aplicação.

### 2.1.1. Camada de Controle [`Cake\Controller`](http://api.cakephp.org/3.3/namespace-Cake.Controller.html)

Pacote contendo classes-base da camada de controle. 

| Classe       | Descrição                                           |
|--------------|-----------------------------------------------------|
| [`Controller`](http://api.cakephp.org/3.3/class-Cake.Controller.Controller.html) | Classe-base de todos os controladores da aplicação. |
| [`Component`](http://api.cakephp.org/3.3/class-Cake.Controller.Component.html)  | Classe-base de todos os _components_ da aplicação.  |

#### 2.1.1.1. _Components_ [`Cake\Controller\Component`](http://api.cakephp.org/3.3/namespace-Cake.Controller.Component.html)

Pacote contendo classes auxiliares (_components_) dos controladores, fornecendo funcionalidades que são compartilhadas entre eles.

| Classe               | Descrição                                                     |
|----------------------|---------------------------------------------------------------|
| [`AuthComponent`](http://api.cakephp.org/3.3/class-Cake.Controller.Component.AuthComponent.html)      | Auxilia os controllers na tarefa de autenticação de usuários. |
| [`CookieComponent`](http://api.cakephp.org/3.3/class-Cake.Controller.Component.CookieComponent.html)    | Manipulador de cookies.                                       |
| [`FlashComponent`](http://api.cakephp.org/3.3/class-Cake.Controller.Component.FlashComponent.html)     | Manipulador de mensagens armazenadas em sessão.               |
| [`PaginatorComponent`](http://api.cakephp.org/3.3/class-Cake.Controller.Component.PaginatorComponent.html) | Auxilia na paginação de resultados.                           |

### 2.1.2. Mapeamento objeto-relacional [`Cake\ORM`](http://api.cakephp.org/3.3/namespace-Cake.ORM.html)

Pacote contendo as classes do [[mapeamento objeto-relacional|ORM]].

| Classe      | Descrição                                                                        |
|-------------|----------------------------------------------------------------------------------|
| [`Table`](http://api.cakephp.org/3.3/class-Cake.ORM.Table.html)     | Classe-base para mapear uma entidade em um registro no banco de dados, e vice-versa.  |
| [`Entity`](http://api.cakephp.org/3.3/class-Cake.ORM.Entity.html)    | Classe-base de um registro do banco de dados na forma de objeto.               |
| [`Behavior`](http://api.cakephp.org/3.3/class-Cake.ORM.Behavior.html)  | Classe-base dos behaviors (comportamentos) das classes `Table` |

#### 2.1.2.1. _Behaviors_ [`Cake\ORM\Behavior`](http://api.cakephp.org/3.3/namespace-Cake.ORM.Behavior.html)

Pacote com os _Behaviors_ do _framework_. Essas classes fornecem comportamentos para as classes `Cake\ORM\Table`.

| Classe              | Descrição                                                                |
|---------------------|--------------------------------------------------------------------------|
| [`TimestampBehavior`](http://api.cakephp.org/3.3/class-Cake.ORM.Behavior.TimestampBehavior.html) | Acrescenta os horários de criação e edição às entidades ao persisti-las. |

### 2.1.3. Camada de visão [`Cake\View`](http://api.cakephp.org/3.3/namespace-Cake.View.html)

Pacote (_namespace_) contendo as classes da camada de visão.

| Classe      | Descrição|
|-------------|---------|
| [`View`](http://api.cakephp.org/3.3/class-Cake.View.View.html)      | Apresenta os dados oriundos das ações dos controllers. |
| [`Helper`](http://api.cakephp.org/3.3/class-Cake.View.Helper.html)    | Classe-base para os _helpers_. |

##### 2.1.3.1. Helpers [`Cake\View\Helper`](http://api.cakephp.org/3.3/namespace-Cake.View.Helper.html)

| Classe      | Descrição|
|-------------|---------|
| [`HtmlHelper`](http://api.cakephp.org/3.3/class-Cake.View.Helper.HtmlHelper.html)  | Helper para a construção de elementos HTML. |
| [`FormHelper`](http://api.cakephp.org/3.3/class-Cake.View.Helper.FormHelper.html) | Contém métodos para a construção de formulários HTML. |
| [`PaginatorHelper`](http://api.cakephp.org/3.3/class-Cake.View.Helper.PaginatorHelper.html) | Auxilia na construção de links de paginação de resultados. |

## 2.2. Pacotes da aplicação `Enutri`

Pacote contendo as classes específicas do sistema Enutri.

> **Observação**: Na configuração _default_ do CakePHP o pacote (_namespace_) padrão da aplicação é denominado `App`. Neste projeto ele foi renomeado para `Enutri` para compreendermos melhor o seu propósito.

### 2.2.1. Camada de Controle `Enutri\Controller`

Contém os controllers da aplicação.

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

Contém os _components_ utilizados pelos _controllers_ da aplicação.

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
|-------------|---------------------|
| `Uex`       | Entidade Executora  |

#### 2.2.2.3. _Behaviors_ `Enutri\Model\Behavior`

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

### 2.3. Templates


Os _templates_ no CakePHP são arquivos com extensão `.ctp` (CakePHP template) utilizados pela _view_ para a geração da saída (normalmente HTML). Os arquivos estão localizados no diretório `Template` da aplicação.

#### 2.3.1. _Elements_

Os _elements_ (diretório `Template/Element` da aplicação) são pequenos pedaços de código HTML reutilizáveis pelos templates.

#### 2.3.2. _Layouts_

_Layouts_ são arquivos contendo a estrutura visual na qual os demais templates são apresentados.

#### 2.3.3. Extensão (herança) de templates

### 2.4. Funções Globais

| Função   | Descrição |
|----------|-----------|
| [`h`](http://api.cakephp.org/3.3/function-h.html)  | Alternativa para a função nativa do PHP [`htmlspecialchars`](http://php.net/manual/en/function.htmlspecialchars.php) |
| [`pr`](http://api.cakephp.org/3.3/function-pr.html) | Alternativa para a função nativa do PHP [`print_r`](http://php.net/manual/en/function.print-r.php). Gera uma saída formatada. |

### 2.5. Objetivos e restrições arquiteturais

## 3. Visão de Casos de Uso

| Caso de Uso | Descrição |
|-------------|-----------|
| | Login |
| | Logout |
| | Conceder Permissão |
| | Listar Unidades Executoras |
| | Visualizar Unidade Executora |
| | Cadastrar Unidade Executora |
| | Editar Unidade Executora |
| | Excluir Unidade Executora |

## 4. Visão lógica

### 4.1. Diagrama de Pacotes

![Diagrama de Pacotes da Arquitetura](https://github.com/renatouchoa/enutri/blob/artefatos/arquitetura/Vis%C3%A3o%20L%C3%B3gica%20(Pacotes).png)

### 4.2. Diagramas de Classes

#### 4.2.1. Camada de controle

#### 4.2.2. Camada de modelo

#### 4.2.3. Camada de visão

## 5. Visão da implantação