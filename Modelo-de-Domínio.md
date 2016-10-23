# Enutri: Modelo de Domínio

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Entidades](#2-entidades)
* 3. [Relacionamentos](#3-relacionamentos)
* 4. [Diagrama de Entidades e Relacionamentos](#4-diagrama-de-entidades-e-relacionamentos)

## 1. Introdução

## 2. Entidades

### 2.1. Usuário

* **Tabela**: `usuarios`
* **Descrição**: Usuário do sistema.

| Atributo | Campo      | Tipo     | Tamanho | Obrigatório | Descrição                           |
|----------|------------|----------|---------|-------------|-------------------------------------|
| Id       | `id`       | Numérico |-        | Sim         | Identificador único do usuário      |
| Email    | `email`    | Texto    | 200     | Sim         | Email do usuário                    |
| Nome     | `nome`     | Texto    | 200     | Sim         | Nome completo do usuário            |
| Senha    | `senha`    | Texto    | 20      | Sim         | Senha do usuário utilizada para autenticar-se no sistema |
| CRN      | `crn`      | Texto    | 20      | Não         | Número de registro no Conselho Regional de Nutrição      |
| Endereço | `endereco` | Texto    | 100     | Não         | Endereço do usuário                                      |
| Bairro   | `bairro`   | Texto    | 100     | Não         | Bairro da residência do usuário                          |

### 2.2. Unidade Executora

* **Tabela**: `uexs`
* **Descrição**: Unidade de ensino (escola, creche, etc.).

### 2.3. Unidade Federativa

* **Tabela**: `ufs`
* **Descrição**: Unidade federativa brasileira (estado ou o DF)

### 2.4. Exercício `exercicios`

* **Tabela**: `exercicios`
* **Descrição**: Período anual de execução da alimentação escolar

### 2.5. Unidade de Medida

* **Tabela**: `medidas`
* **Descrição**: Unidade usada para medir algum alimento ou nutriente.

### 2.6. Alimento

* **Tabela**: `alimentos`
* **Descrição**: 

### 2.7. Referência Nutricional

* **Tabela**: `referencias`
* **Descrição**: Relação de nutrientes e suas respectivas quantidades diárias suficientes para suprir as necessidades de algum grupo de indivíduos.

### 2.8. Processo

* **Tabela**: `processos`
* **Descrição**: 

### 2.9. Preparação

* **Tabela**: `preparacoes`
* **Descrição**: 

### 2.10. Cardápio

* **Tabela**: `cardapios`
* **Descrição**: 

### 2.11. Data de Atendimento

* **Tabela**: `atendimentos`
* **Descrição**: 

### 2.12. Centralização

* **Tabela**: `centralizacoes`
* **Descrição**: 

## 3. Relacionamentos