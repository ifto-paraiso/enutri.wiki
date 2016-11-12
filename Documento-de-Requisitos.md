# Enutri: Documento de Requisitos

**Índice**
* 1. [Introdução](#1-introdução)
    * 1.1. [Referências](#11-referências)
* 2. [Requisitos Funcionais](#2-requisitos-funcionais)
* 3. [Regras de Negócio](#3-regras-de-negócio)
* 4. [Requisitos Não Funcionais](#4-requisitos-não-funcionais)
    * 4.1. [Requisitos de Usabilidade](#41-requisitos-de-usabilidade)
    * 4.2. [Requisitos de Confiabilidade](#42-requisitos-de-confiabilidade)
    * 4.3. [Requisitos de Desempenho](#43-requisitos-de-desempenho)
    * 4.4. [Requisitos de Segurança](#44-requisitos-de-segurança)
    * 4.5. [Requisitos de Suportabilidade](#45-requisitos-de-suportabilidade)
    * 4.6. [Restrições](#46-restrições)

## 1. Introdução

Este documento tem por objetivo centralizar o registro de requisitos funcionais, não funcionais (suplementares) e regras de negócio de todo o projeto.

### 1.1. Referências

* [[Modelo de Casos de Uso]]
* [[Visão]]

## 2. Requisitos Funcionais

Relação de todos os requisitos funcionais. O ID está em forma de link para a página com detalhes de cada requisito, incluindo os seus respectivos casos de uso.

| ID | Descrição |
|:---:|----------|
| [[RF-01]] | Gestão de [[Usuários|Glossário#usuário]] |
| [[RF-02]] | Gestão de [[Unidades Executoras|Glossário#unidade-executora]] |
| [[RF-03]] | Gestão de [[Nutrientes|Glossário#nutriente]]  |
| [[RF-04]] | Gestão de [[Exercícios|Glossário#exercicio]] |
| [[RF-05]] | Gestão de [[Alimentos|Glossário#alimento]] |
| [[RF-06]] | Gestão de [[Modalidades de Ensino|Glossário#modalidade-de-ensino]] |
| [[RF-07]] | Gestão de [[Referências Nutricionais|Glossário#referência-nutricional]] |
| [[RF-08]] | Gestão de [[Preparações|Glossário#preparação]] |
| [[RF-09]] | Gestão de [[Processos|Glossário#processo]] |
| [[RF-10]] | Gestão de [[Cardápios|Glossário#cardápio]] |
| [[RF-11]] | [[Centralização de Processos|Glossário#processo-centralizado]] |
| [[RF-12]] | Gestão de [[Tipos de Cardápios|Glossário#tipo-de-cardápio]] |
| [[RF-13]] | Autenticação de Usuários |

## 3. Regras de Negócio

| Regra de Negócio | Descrição sucinta |
|:---:|---|
| [[RN-01]] | Controle de acesso geral. |
| [[RN-02]] | Controle de emissão de Previsão de Aquisição. |
| [[RN-03]] | Regra para edição de Cardápio. |
| [[RN-04]] | Regra para criação de registros no banco de dados. |
| [[RN-05]] | Regra para edição de registros no banco de dados. |
| [[RN-06]] | Restrição de acesso a usuários lotados. |
| [[RN-07]] | Restrição para alteração da senha do Usuário. |
| [[RN-08]] | A senha do usuário deverá ter no mínimo 8 dígitos. |
| [[RN-09]] | Criptografia de senha. |
| [[RN-10]] | Dados exigidos no cadastro de Usuários. |
| [[RN-11]] | Validação de senha (confirmação de senha). |
| [[RN-12]] | Validação do email do Usuário (email único). |
| [[RN-13]] | Validação do email do Usuário (email válido).  |
| [[RN-14]] | Restrição de lotação do Usuário. |
| [[RN-15]] | Dados exigidos edição de um Usuário. |
| [[RN-16]] | Dados obrigatórios no cadastro e edição de uma UEx. |
| [[RN-17]] | Dados obrigatórios no cadastro e edição de um Nutriente. |
| [[RN-18]] | Dados obrigatórios no cadastro e edição de um Exercício. |
| [[RN-19]] | Dados obrigatórios no cadastro e edição de um Participante de um Exercício. |
| [[RN-20]] | Ano único para cada Exercício. |
| [[RN-21]] | Dados obrigatórios no cadastro e edição de um Alimento. |
| [[RN-22]] | Validação do fator de conversão de unidade de medida do Alimento. |
| [[RN-23]] | Validação dos dados do Nutriente do Alimento. |
| [[RN-24]] | Validação dos dados da Modalidade de Ensino. |
| [[RN-25]] | Validação dos dados da Referência Nutricional. |
| [[RN-26]] | Validação dos dados do Nutriente da Referência Nutricional. |
| [[RN-27]] | Validação dos dados da Preparação. |
| [[RN-28]] | Validação dos dados do Ingrediente de uma Preparação. |
| [[RN-29]] | Validação dos dados da Centralização. |
| [[RN-30]] | Validação dos dados de Tipos de Cardápio. |
| [[RN-31]] | Validação dos dados do Processo. |
| [[RN-32]] | Validação dos dados da Modalidade do Processo. |

## 4. Requisitos Não Funcionais

### 4.1. Requisitos de Usabilidade

| Requisito     | Título |
|:-------------:|--------|
| [[RNF-01.01]] | Tempo de treinamento dos usuários |
| [[RNF-01.02]] | Consistência visual |
| [[RNF-01.03]] | Quantidade de cliques para acionar uma funcionalidade |
| [[RNF-01.04]] | Prevenção de erros de definição de senha |
| [[RNF-01.05]] | Classificação das mensagens |
| [[RNF-01.06]] | Redação das mensagens |
| [[RNF-01.07]] | Cancelamento de operações de cadastro/edição/exclusão. |

### 4.2. Requisitos de Confiabilidade

### 4.3. Requisitos de Desempenho

| Requisito     | Título |
|:-------------:|--------|
| [[RNF-03.01]] | Tempo de resposta do sistema |

### 4.4. Requisitos de Segurança

| Requisito     | Título |
|:-------------:|--------|
| [[RNF-04.01]] | Uso de protocolo seguro. |

### 4.5. Requisitos de Suportabilidade

| Requisito     | Título |
|:-------------:|--------|
| [[RNF-05.01]] | Modularidade |
| [[RNF-05.02]] | Navegadores (_browsers_) suportados |

### 4.6. Restrições

| Requisito     | Título |
|:-------------:|--------|
| [[RNF-06.01]] | Sistema operacional |
| [[RNF-06.02]] | Gestão de Unidades Federativas |