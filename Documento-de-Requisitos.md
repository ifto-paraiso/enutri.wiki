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

| Regra de Negócio | Descrição |
|:---:|---|
| [[RN-01]] | Ao solicitar a utilização de uma funcionalidade, o sistema deve conceder permissão apenas se o usuário estiver autenticado e pertencer a um grupo de usuários com permissão para utilizar essa funcionalidade. |
| [[RN-02]] | O sistema deve impedir a emissão de [[Previsão de Aquisição|Glossário#previsão-de-aquisição]] de [[Processos|Glossário#processo]] rejeitados pelo(a) [[Nutricionista|Glossário#nutricionista]]. |
| [[RN-03]] | Sempre que houver qualquer alteração em qualquer cardápio, o processo ao qual ele pertence deve receber o status de "Aguardando Avaliação". |
| [[RN-04]] | Todos os registros armazenados no banco de dados devem conter suas respectivas datas de cadastro. |
| [[RN-05]] | O sistema deve armazenar a data da última alteração de todos os registros do banco de dados. |
| [[RN-06]] | Os [[Usuários|Glossário#usuário]] com [[lotação|Glossário#lotação]] em alguma [[Unidade Executora|Glossário#unidade-executora]] só poderão gerenciar os [[Processos|Glossário#processo]] das [[Unidades Executoras|Glossário#unidade-executora]] nas quais estiver lotado. |
| [[RN-07]] | Cada usuário deve possuir permissão para alterar apenas a própria senha. |
| [[RN-08]] | A senha do usuário deverá ter no mínimo 8 dígitos. |
| [[RN-09]] | A senha de acesso do usuário deverá passar por processo de _hash_ antes de ser armazenada no banco de dados. |
| [[RN-10]] | São informações obrigatórias para o cadastro de usuário: nome, email, senha, endereço, bairro, UF, município e telefone celular. |
| [[RN-11]] | No cadastro, alteração e redefinição de senha de um usuário, os valores dos campos "Senha" e "Confirmação" de senha devem ser iguais. |
| [[RN-12]] | O sistema não deve permitir dois usuários diferentes cadastrados com um mesmo endereço de email. |
| [[RN-13]] | O email do usuário deve ser um endereço de email válido.  |
| [[RN-14]] | Um usuário não pode possuir duas lotações na mesma Unidade Executora. |
| [[RN-15]] | São informações obrigatórias para a edição de usuário: nome, email, endereço, bairro, UF, município e telefone celular. |
| [[RN-16]] | Dados obrigatórios no cadastro e edição de uma UEx. |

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