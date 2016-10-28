# Enutri: Documento de Requisitos

## 1. Introdução

### 1. Referências

* [[Modelo de Casos de Uso]]

## 2. Requisitos Funcionais

### RF-01

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Usuários|Glossário#usuário]] | O sistema deve manter uma base gerenciável com as [[Unidades Executoras|Glossário#unidade-executora]]. ||

### RF-02

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Unidades Executoras|Glossário#unidade-executora]] | O sistema deve permitir o gerenciamento de [[Exercícios Financeiros|Glossário#exercício]]. ||

### RF-03

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Nutrientes|Glossário#nutriente]] | O sistema deve permitir o gerenciamento dos [[Nutrientes|Glossário#nutriente]] que comporão os [[Alimentos|Glossário#alimento]]. ||

### RF-04

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Nutrientes|Glossário#nutriente]] | O sistema deve permitir o gerenciamento dos [[Nutrientes|Glossário#nutriente]] que comporão os [[Alimentos|Glossário#alimento]]. ||

### RF-05

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Alimentos|Glossário#alimento]] | O sistema deve permitir o gerenciamento dos [[Alimentos|Glossário#alimento]] que comporão os [[Cardápios|Glossário#cardápio]]. ||

### RF-06

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Modalidades de Ensino|Glossário#modalidade-de-ensino]] |  ||


### RF-07

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Referências Nutricionais|Glossário#referência-nutricional]] |  ||

### RF-08

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Preparações|Glossário#preparação]] |  ||

### RF-09

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Processos|Glossário#processo]] |  ||

### RF-10

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| Gestão de [[Cardápios|Glossário#cardápio]]|  ||

### RF-11

| Nome do Requisito Funcional | Descrição | Referências |
|-----------------------------|-----------|:-----------:|
| [[Centralização de Processos|Glossário#processo-centralizado]] |  ||


## 3. Regras de Negócio

| RN | Descrição da Regra de Negócio |
|:--:|-------------------------------|
|    | Os usuários devem estar autenticados para utilizarem as funcionalidades do sistema. |
|    | O sistema deve conceder acesso de um usuário a uma funcionalidade específica apenas se o usuário em questão estar relacionado a um grupo de usuários com permissão para utilizar essa funcionalidade. |
|    | O sistema deve impedir a emissão de [[Previsão de Aquisição|Glossário#previsão-de-aquisição]] de [[Processos|Glossário#processo]] rejeitados pelo(a) [[Nutricionista|Glossário#nutricionista]]. |
|    | Sempre que houver qualquer alteração em qualquer cardápio, o processo ao qual ele pertence deve receber o status de "Aguardando Avaliação". |


### 4. Requisitos Não Funcionais

