# Enutri: Documento de Requisitos

**Índice**
* 1. [Introdução](#1-introdução)
    * 1.1. [Referências](#11-referências)
* 2. [Requisitos Funcionais](#2-requisitos-funcionais)
* 3. [Regras de Negócio](#3-regras-de-negócio)
* 4. [Requisitos Não Funcionais](#4-requisitos-não-funcionais)

## 1. Introdução

Este documento tem por objetivo centralizar o registro de requisitos funcionais, não funcionais (suplementares) e regras de negócio de todo o projeto.

### 1.1. Referências

* [[Modelo de Casos de Uso]]
* [[Visão]]

## 2. Requisitos Funcionais

| ID | Descrição |
|:---:|----------|
| [[RF-01]] | Gestão de [[Usuários|Glossário#usuário]] |
| [[RF-02]] | Gestão de [[Unidades Executoras|Glossário#unidade-executora]] |
| [[RF-03]] |  |
| [[RF-04]] |  |
| [[RF-05]] |  |
| [[RF-06]] |  |
| [[RF-07]] |  |
| [[RF-08]] |  |
| [[RF-09]] |  |
| [[RF-10]] |  |
| [[RF-11]] |  |
| [[RF-12]] |  |

### RF-02

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
|  | O sistema deve permitir o gerenciamento de [[Unidades Executoras|Glossário#unidade-executora]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Unidades Executoras|Glossário#unidade-executora]]. ||

### RF-03

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Nutrientes|Glossário#nutriente]] | O sistema deve permitir o gerenciamento dos [[Nutrientes|Glossário#nutriente]] que comporão os [[Alimentos|Glossário#alimento]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Nutrientes|Glossário#nutriente]]. ||

### RF-04

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Exercícios|Glossário#exercicio]] | O sistema deve permitir o gerenciamento de [[Exercícios Financeiros|Glossário#exercício]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Exercícios|Glossário#exercício]] e de [[Participantes|Glossário#participante]] do [[Exercícios|Glossário#exercício]]. ||

### RF-05

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Alimentos|Glossário#alimento]] | O sistema deve permitir o gerenciamento dos [[Alimentos|Glossário#alimento]] que comporão os [[Cardápios|Glossário#cardápio]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Alimentos|Glossário#alimento]] e dos [[Nutrientes|Glossário#nutriente]] que os compõem. ||

### RF-06

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Modalidades de Ensino|Glossário#modalidade-de-ensino]] | O sistema deve permitir o gerenciamento das [[Modalidades de Ensino|Glossário#modalidade-de-ensino]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Modalidades|Glossário#modalidade-de-ensino]]. ||

### RF-07

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Referências Nutricionais|Glossário#referência-nutricional]] | O sistema deve permitir o gerenciamento de [[Referências Nutricionais|Glossário#referência-nutricional]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Referências|Glossário#referência-nutricionais]] e dos [[Nutrientes|Glossário#nutriente]] que as compõem. ||

### RF-08

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Preparações|Glossário#preparação]] | O sistema deve permitir o gerenciamento de [[Preparações|Glossário#preparação]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Preparações|Glossário#preparação]] e dos [[Nutrientes|Glossário#nutriente]] que as compõem. ||

### RF-09

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Processos|Glossário#processo]] | O sistema deve permitir o gerenciamento de [[Processos|Glossário#processo]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Processos|Glossário#processo]] | [RN-07](#rn-07) |

### RF-10

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Cardápios|Glossário#cardápio]] | O sistema deve permitir o gerenciamento de [[Cardápios|Glossário#cardápio]] de um [[Processo|Glossário#processo]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Cardápios|Glossário#cardápio]] de um [[Processo|Glossário#processo]] | [RN-07](#rn-07)  ||

### RF-11

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| [[Centralização de Processos|Glossário#processo-centralizado]] | O sistema deve permitir o gerenciamento de [[Processos Centralizados|Glossário#processo-centralizado]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Processos Centralizados|Glossário#processo-centralizado]]. ||

### RF-12

| Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Tipos de Cardápios|Glossário#tipo-de-cardápio]] | O sistema deve permitir o gerenciamento de [[Tipos de Cardápios|Glossário#tipo-de-cardápio]], possibilitando funções de listagem, cadastro, edição e exclusão de [[Tipos de Cardápios|Glossário#tipo-de-cardápio]]. ||

## 3. Regras de Negócio

### RN-01

| Descrição | Referências |
|-----------|:-----------:|
| Os usuários devem estar autenticados para utilizarem as funcionalidades do sistema. | [[UC-01]] |

### RN-02

| Descrição | Referências |
|-----------|:-----------:|
| O sistema deve conceder acesso de um usuário a uma funcionalidade específica apenas se o usuário em questão estar relacionado a um grupo de usuários com permissão para utilizar essa funcionalidade. | [[UC-01]] |

### RN-03

| Descrição | Referências |
|-----------|:-----------:|
| O sistema deve impedir a emissão de [[Previsão de Aquisição|Glossário#previsão-de-aquisição]] de [[Processos|Glossário#processo]] rejeitados pelo(a) [[Nutricionista|Glossário#nutricionista]]. ||

### RN-04

| Descrição | Referências |
|-----------|:-----------:|
| Sempre que houver qualquer alteração em qualquer cardápio, o processo ao qual ele pertence deve receber o status de "Aguardando Avaliação". ||

### RN-05

| Descrição | Referências |
|-----------|:-----------:|
| Todos os registros armazenados no banco de dados devem conter suas respectivas datas de cadastro. | [[UC-01]] |

### RN-06

| Descrição | Referências |
|-----------|:-----------:|
| O sistema deve armazenar a data da última alteração de todos os registros do banco de dados. |  |

### RN-07

| Descrição | Referências |
|-----------|:-----------:|
| Os [[Usuários|Glossário#usuário]] com [[lotação|Glossário#lotação]] em alguma [[Unidade Executora|Glossário#unidade-executora]] só poderão gerenciar os [[Processos|Glossário#processo]] das [[Unidades Executoras|Glossário#unidade-executora]] nas quais estiver lotado. |  |

### RN-08

| Descrição | Referências |
|-----------|:-----------:|
| Cada usuário só poderá a própria senha de acesso. Não deve ser permitido a nenhum usuário alterar a senha de outro usuário. |  |

### RN-09

| Descrição | Referências |
|-----------|:-----------:|
| A senha do usuário deverá ter no mínimo 8 dígitos. | [[UC-01]] |

### RN-10

| Descrição | Referências |
|-----------|:-----------:|
| A senha de acesso do usuário deverá passar por processo de _hash_ antes de ser armazenada no banco de dados. | [[UC-01]] |

### RN-11

| Descrição | Referências |
|-----------|:-----------:|
| São informações obrigatórias para o cadastro de usuário: nome, email, senha, endereço, bairro, UF, município e telefone celular. | [[UC-01]] |

### RN-12

| Descrição | Referências |
|-----------|:-----------:|
| No cadastro e alteração de senha de um usuário, os valores dos campos "Senha" e "Confirmação" de senha devem ser iguais. | [[UC-01]]  |

### RN-13

| Descrição | Referências |
|-----------|:-----------:|
| O sistema não deve permitir dois usuários diferentes cadastrados com um mesmo endereço de email. | [[UC-01]] |

### RN-14

| Descrição | Referências |
|-----------|:-----------:|
| O email do usuário deve ser um endereço de email válido. | [[UC-01]] |

### RN-15

| Descrição | Referências |
|-----------|:-----------:|
| Um usuário não pode possuir duas lotações na mesma Unidade Executora. | [[UC-01]] |

### RN-15

| Descrição | Referências |
|-----------|:-----------:|
| Um usuário não pode possuir duas lotações na mesma Unidade Executora. | [[UC-01]] |

## 4. Requisitos Não Funcionais

### RNF-01

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | O sistema deve possuir uma interface com o usuário intuitiva. Os usuários deverão ser capazes de operar plenamente todas as funcionalidades em no máximo 1 (um) dia de treinamento.  |  |

### RNF-02

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | As telas do sistema devem possuir consistência visual. Os elementos visuais com mesmo significado e/ou comportamento devem ter ícones, tamanho, posições, cores e outras características visuais semelhantes em todas as telas. |  |

### RNF-03

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | Qualquer funcionalidade do sistema deve estar disponível em no máximo três passos (cliques) do usuário.  |  |

### RNF-04

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Desempenho | As respostas das [[requisições|Glossário#requisição-http]] dos usuários deverão ser entregues em no máximo 4 (quatro) segundos.  |  |

### RNF-05

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Suportabilidade | O sistema deve ter característica modular, de forma a facilitar o acréscimo de novas funcionalidades no futuro.  |  |

### RNF-06

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Restrição | O servidor do sistema deve operar em sistema operacional Linux.  |  |

### RNF-07

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | Para prevenir erros do usuário, o sistema deve solicitar que uma senha seja digitada duas vezes em dois campos separados no ato da alteração de senha ou cadastro de um novo usuário.  | [[UC-01]] |

### RNF-08

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | As mensagens apresentadas pelo sistema devem ser classificadas nos tipos: sucesso, erro, alerta, ou informativa.  |  |

### RNF-09

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | As mensagens apresentadas pelo sistema devem possuir uma redação simples e clara que, ao invés de intimidar o usuário com um alerta ou erro, indique uma saída construtiva ou possível solução para algum problema.   | [[UC-01]] |

### RNF-10

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Restrição | Devido à improbabilidade de ocorrência, o cadastro ou alteração das informações das Unidades Federativas deve ser feito diretamente no banco de dados, sem necessidade de existir funcionalidade específica no sistema para essa finalidade.   |  |

### RNF-11

| Categoria       | Descrição   | Referências |
|:---------------:|-------------|:-----------:|
| Usabilidade | Toda funcionalidade de edição de dados (p. ex. cadastro e edição) deve possuir uma opção para cancelar a operação.  | [[UC-01]] |