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

A arquitetura do Enutri está baseada no framework PHP CakePHP, o qual divide a aplicação em três partes lógicas: _Model_, _View_ e _Controller_ (Modelo, Visão e Controle)

### 2.1. Camada _Model_

A camada Model representa a parte da aplicação que implementa a lógica de negócio. Ela é responsável por recuperar dados e convertê-los nos conceitos significativos primários na aplicação. Isto inclui processar, validar, associar ou qualquer outra tarefa relacionada à manipulação de dados.

### 2.2. Camada _View_

A View renderiza uma apresentação de dados modelados. Estando separada dos objetos da _Model_, é responsável por utilizar a informação que tem disponível para produzir qualquer interface de apresentação que a aplicação possa precisar.

### 2.3. Camada _Controller_

A camada _Controller_ manipula requisições dos usuários. É responsável por renderizar uma resposta com o auxílio de ambas as camadas, _Model_ e _View_ respectivamente.

Um _controller_ pode ser visto como um gerente que certifica-se que todos os recursos necessários para completar uma tarefa sejam delegados aos trabalhadores corretos. Ele aguarda por petições dos clientes, checa suas validades de acordo com autenticação ou regras de autorização, delega requisições ou processamento de dados da camada _Model_, seleciona o tipo de dados de apresentação que os clientes estão aceitando, e finalmente delega o processo de renderização para a camada _View_.

## 3. Objetivos e restrições arquiteturais

## 4. Visão de Casos de Uso

## 5. Visão lógica