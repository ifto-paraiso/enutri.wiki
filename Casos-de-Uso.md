# Enutri: Casos de Uso

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Atores](#2-atores)
* 3. [Casos de Uso](#3-casos-de-uso)
    * 3.1. [[RF-01] Gestão de Unidades Executoras](#31-rf-01-gestão-de-unidades-executoras)
    * 3.2. [[RF-02] Gestão de Nutrientes](#32-rf-02-gestão-de-nutrientes)
    * 3.3. [[RF-03] Gestão de Referências Nutricionais](#33-rf-03-gestão-de-referências-nutricionais)
    * 3.4. [[RF-04] Gestão de Alimentos](#34-rf-04-gestão-de-alimentos)
    * 3.5. [[RF-05] Gestão de Exercícios](#35-rf-05-gestão-de-exercícios)
    * 3.6. [[RF-06] Gestão de Processos](#36-rf-06-gestão-de-processos)
    * 3.7. [[RF-07] Gestão de Preparações](#37-rf-07-gestão-de-preparações)
    * 3.8. [[RF-08] Gestão de Cardápios](#38-rf-08-gestão-de-cardápios)
    * 3.9. [[RF-09] Centralização de Processos](#39-rf-09-centralização-de-processos)
    * 3.10. [[RF-10] Gestão de Usuários](#310-rf-10-gestão-de-usuários)
    * 3.11. [[RF-11] Controle de Acesso](#311-rf-11-controle-de-acesso)
    * 3.12. [[RF-12] Gestão de Modalidades de Ensino](#312-rf-12-gestão-de-modalidades-de-ensino)

## 1. Introdução

Este documento tem por objetivo apresentar os atores e casos de uso, bem como a relação entre esses elementos.

## 2. Atores

|Ator|Descrição|
|----|---------|
| **Usuário do Sistema**                 | Ator base para os demais atores. Representa qualquer usuário do sistema.    |
| **Coordenador de Apoio Escolar**       | Responsável por planejar a [[Alimentação Escolar]] na [[Unidade Executora]]. |
| **Técnico Administrativo**             | Colaborador localizado na [[Semec]] responsável por auxiliar a gestão da [[Alimentação Escolar]] na [[Rede de Ensino]]. |
| **Coordenador da Alimentação Escolar** | Responsável máximo pela gestão da [[Alimentação Escolar]] da [[Rede de Ensino]]. |
| **Nutricionista** | Responsável pela gestão nutricional da [[Alimentação Escolar]] da [[Rede de Ensino]]. |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/Atores.png)

## 3. Casos de Uso

| RF | Caso de Uso | Nome do Caso de Uso |
|----|-------------|---------------------|
| [[RF-01|Requisitos-Funcionais#rf-01]] | [[UC-01.01]]  | Listar Unidades Executoras   |
| [[RF-01|Requisitos-Funcionais#rf-01]] | [[UC-01.02]]  | Visualizar Unidade Executora |
| [[RF-01|Requisitos-Funcionais#rf-01]] | [[UC-01.03]]  | Cadastrar Unidade Executora  |
| [[RF-01|Requisitos-Funcionais#rf-01]] | [[UC-01.04]]  | Editar Unidade Executora     |
| [[RF-01|Requisitos-Funcionais#rf-01]] | [[UC-01.05]]  | Excluir Unidade Executora    |
| [[RF-02|Requisitos-Funcionais#rf-02]] | [[UC-02.01]]  | Listar Nutrientes            |
| [[RF-02|Requisitos-Funcionais#rf-02]] | [[UC-02.02]]  | Visualizar Nutriente         |
| [[RF-02|Requisitos-Funcionais#rf-02]] | [[UC-02.03]]  | Cadastrar Nutriente          |
| [[RF-02|Requisitos-Funcionais#rf-02]] | [[UC-02.04]]  | Editar Nutriente             |
| [[RF-02|Requisitos-Funcionais#rf-02]] | [[UC-02.05]]  | Excluir Nutriente            |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.01]]  | Listar Referências Nutricionais             |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.02]]  | Visualizar Referência Nutricional           |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.03]]  | Cadastrar Referência Nutricional            |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.04]]  | Editar Referência Nutricional               |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.05]]  | Excluir Referência Nutricional              |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.06]]  | Inserir Nutriente na Referência Nutricional |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.07]]  | Remover Nutriente da Referência Nutricional |
| [[RF-03|Requisitos-Funcionais#rf-03]] | [[UC-03.08]]  | Editar Nutriente da Referência Nutricional  |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.01]]  | Listar Alimentos              |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.02]]  | Visualizar Alimento           |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.03]]  | Cadastrar Alimento            |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.04]]  | Editar Alimento               |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.05]]  | Excluir Alimento              |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.06]]  | Incluir Nutriente no Alimento |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.07]]  | Excluir Nutriente do Alimento |
| [[RF-04|Requisitos-Funcionais#rf-04]] | [[UC-04.08]]  | Editar Nutriente do Alimento  |


![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-01%5D%20Gest%C3%A3o%20de%20Unidades%20Executoras.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-02%5D%20Gest%C3%A3o%20de%20Nutrientes.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-03%5D%20Gest%C3%A3o%20de%20Refer%C3%AAncias%20Nutricionais.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-04%5D%20Gest%C3%A3o%20de%20Alimentos.png)

### 3.5. [RF-05] Gestão de Exercícios

| ID do Caso de Uso | Nome do Caso de Uso               |
|-------------------|-----------------------------------|
| **[[UC-05.01]]**  | Listar Exercícios                 |
| **[[UC-05.02]]**  | Visualizar Exercício              |
| **[[UC-05.03]]**  | Cadastrar Exercício               |
| **[[UC-05.04]]**  | Editar Exercício                  |
| **[[UC-05.05]]**  | Excluir Exercício                 |
| **[[UC-05.06]]**  | Incluir Participante no Exercício |
| **[[UC-05.07]]**  | Remover Participante do Exercício |
| **[[UC-05.08]]**  | Editar Participante do Exercício  |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-05%5D%20Gest%C3%A3o%20de%20Exerc%C3%ADcios.png)

### 3.6. [RF-06] Gestão de Processos

| ID do Caso de Uso | Nome do Caso de Uso                       |
|-------------------|-------------------------------------------|
| **[[UC-06.01]]**  | Listar Processos                          |
| **[[UC-06.02]]**  | Visualizar Processo                       |
| **[[UC-06.03]]**  | Cadastrar Processo                        |
| **[[UC-06.04]]**  | Editar Processo                           |
| **[[UC-06.05]]**  | Excluir Processo                          |
| **[[UC-06.06]]**  | Incluir Modalidade de Ensino no Processo  |
| **[[UC-06.07]]**  | Remover Modalidade de Ensino do Processo  |
| **[[UC-06.08]]**  | Emitir Resumo do Processo                 |
| **[[UC-06.09]]**  | Emitir Previsão de Aquisição de Alimentos |
| **[[UC-06.10]]**  | Emitir Cardápios do Processo              |
| **[[UC-06.11]]**  | Emitir Calendário do Lanche               |
| **[[UC-06.12]]**  | Avaliar Processo                          |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-06%5D%20Gest%C3%A3o%20de%20Processos.png)

### 3.7. [RF-07] Gestão de Preparações

| ID do Caso de Uso | Nome do Caso de Uso               |
|-------------------|-----------------------------------|
| **[[UC-07.01]]**  | Listar Preparações                |
| **[[UC-07.02]]**  | Visualizar Preparação             |
| **[[UC-07.03]]**  | Cadastrar Preparação              |
| **[[UC-07.04]]**  | Editar Preparação                 |
| **[[UC-07.05]]**  | Excluir Preparação                |
| **[[UC-07.06]]**  | Incluir Ingrediente na Preparação |
| **[[UC-07.07]]**  | Remover Ingrediente da Preparação |
| **[[UC-07.08]]**  | Editar Ingrediente da Preparação  |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-07%5D%20Gest%C3%A3o%20de%20Prepara%C3%A7%C3%B5es.png)

### 3.8. [RF-08] Gestão de Cardápios

| ID do Caso de Uso | Nome do Caso de Uso                     |
|-------------------|-----------------------------------------|
| **[[UC-08.01]]**  | Cadastrar Cardápio                      |
| **[[UC-08.02]]**  | Editar  Cardápio                        |
| **[[UC-08.03]]**  | Excluir Cardápio                        |
| **[[UC-08.04]]**  | Editar Ingredientes do Cardápio         |
| **[[UC-08.05]]**  | Editar Datas de Atendimento do Cardápio |
| **[[UC-08.06]]**  | Converter Cardápio em Preparação        |
| **[[UC-08.07]]**  | visualizar Cardápio                     |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-08%5D%20Gest%C3%A3o%20de%20Card%C3%A1pios.png)

### 3.9. [RF-09] Centralização de Processos

| ID do Caso de Uso | Nome do Caso de Uso                                     |
|-------------------|---------------------------------------------------------|
| **[[UC-09.01]]**  | Listar Centralizações                                   |
| **[[UC-09.02]]**  | Visualizar Centralização                                |
| **[[UC-09.03]]**  | Cadastrar Centralização                                 |
| **[[UC-09.04]]**  | Editar Centralização                                    |
| **[[UC-09.05]]**  | Excluir Centralização                                   |
| **[[UC-09.06]]**  | Incluir Processo na Centralização                       |
| **[[UC-09.07]]**  | Remover Processo da Centralização                       |
| **[[UC-09.08]]**  | Emitir Resumo da Centralização                          |
| **[[UC-09.09]]**  | Emitir Previsão de Aquisição de Alimentos Centralizada  |
| **[[UC-09.10]]**  | Emitir Mapa de Distribuição de Alimentos                |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-09%5D%20Centraliza%C3%A7%C3%A3o%20de%20Processos.png)

### 3.10. [RF-10] Gestão de Usuários

| ID do Caso de Uso | Nome do Caso de Uso |
|-------------------|---------------------|
| **[[UC-10.01]]**  | Listar Usuários     |
| **[[UC-10.02]]**  | Visualizar Usuário  |
| **[[UC-10.03]]**  | Cadastrar Usuário   |
| **[[UC-10.04]]**  | Editar Usuário      |
| **[[UC-10.05]]**  | Excluir Usuário     |
| **[[UC-10.07]]**  | Lotar Usuário       |
| **[[UC-10.08]]**  | Excluir Lotação     |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-10%5D%20Gest%C3%A3o%20de%20Usu%C3%A1rios.png)
  
### 3.11. [RF-11] Controle de Acesso

| ID do Caso de Uso | Nome do Caso de Uso |
|-------------------|---------------------|
| **[[UC-11.01]]**  | Login               |
| **[[UC-12.02]]**  | Logout              |
| **[[UC-13.03]]**  | Conceder Acesso     |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-11%5D%20Controle%20de%20Acesso.png)

### 3.12. [RF-12] Gestão de Modalidades de Ensino

| ID do Caso de Uso | Nome do Caso de Uso            |
|-------------------|--------------------------------|
| **[[UC-12.01]]**  | Listar Modalidades de Ensino   |
| **[[UC-12.02]]**  | Cadastrar Modalidade de Ensino |
| **[[UC-12.03]]**  | Editar Modalidade de Ensino    |
| **[[UC-12.04]]**  | Excluir Modalidade de Ensino   |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-12%5D%20Gest%C3%A3o%20de%20Modalidades%20de%20Ensino.png)