# Enutri: Casos de Uso

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Atores](#2-atores)
* 3. [Casos de Uso](#3-casos-de-uso)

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

<table>
<thead>
  <tr>
    <th> Requisito Funcional </th>
    <th> Caso de Uso </th>
    <th> Nome do Caso de Uso </th> 
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="6">
      [[[RF-01] Gestão de Unidades Executoras|Requisitos-Funcionais#rf-01]]
    </td>
  </tr>
  <tr>
    <td> [[UC-01.01]] </td>
    <td> Listar Unidades Executoras </td>
  </tr>
  <tr>
    <td> [[UC-01.02]] </td>
    <td> Visualizar Unidade Executora </td>
  </tr>
  <tr>
    <td> [[UC-01.03]] </td>
    <td> Cadastrar Unidade Executora </td>
  </tr>
  <tr>
    <td> [[UC-01.04]] </td>
    <td> Editar Unidade Executora </td>
  </tr>
  <tr>
    <td> [[UC-01.05]] </td>
    <td> Excluir Unidade Executora </td>
  </tr>
  <!------------------------------------------------------------>
  <tr>
    <td rowspan="6">
      [[[RF-02] Gestão de Nutrientes|Requisitos-Funcionais#rf-02]]
    </td>
  </tr>
  <tr>
    <td> [[UC-02.01]] </td>
    <td> Listar Nutrientes </td>
  </tr>
  <tr>
    <td> [[UC-02.02]] </td>
    <td> Visualizar Nutriente </td>
  </tr>
  <tr>
    <td> [[UC-02.03]] </td>
    <td> Cadastrar Nutriente </td>
  </tr>
  <tr>
    <td> [[UC-02.04]] </td>
    <td> Editar Nutriente </td>
  </tr>
  <tr>
    <td> [[UC-02.05]] </td>
    <td> Excluir Nutriente </td>
  </tr>
  <!------------------------------------------------------------>
  <tr>
    <td rowspan="9">
      [[[RF-03] Gestão de Referências Nutricionais|Requisitos-Funcionais#rf-03]]
    </td>
  </tr>
  <tr>
    <td> [[UC-03.01]] </td>
    <td> Listar Referências Nutricionais </td>
  </tr>
  <tr>
    <td> [[UC-03.02]] </td>
    <td> Visualizar Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.03]] </td>
    <td> Cadastrar Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.04]] </td>
    <td> Editar Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.05]] </td>
    <td> Excluir Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.06]] </td>
    <td> Inserir Nutriente na Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.07]] </td>
    <td> Remover Nutriente da Referência Nutricional </td>
  </tr>
  <tr>
    <td> [[UC-03.08]] </td>
    <td> Editar Nutriente da Referência Nutricional </td>
  </tr>
  <!------------------------------------------------------------>
  <tr>
    <td rowspan="9">
      [[[RF-04] Gestão de Alimentos|Requisitos-Funcionais#rf-04]]
    </td>
  </tr>
  <tr>
    <td> [[UC-04.01]] </td>
    <td> Listar Alimentos </td>
  </tr>
  <tr>
    <td> [[UC-04.02]] </td>
    <td> Visualizar Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.03]] </td>
    <td> Cadastrar Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.04]] </td>
    <td> Editar Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.05]] </td>
    <td> Excluir Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.06]] </td>
    <td> Incluir Nutriente no Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.07]] </td>
    <td> Excluir Nutriente do Alimento </td>
  </tr>
  <tr>
    <td> [[UC-04.08]] </td>
    <td> Editar Nutriente do Alimento </td>
  </tr>
</tbody>
</table>

| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.01]]  | Listar Exercícios                 |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.02]]  | Visualizar Exercício              |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.03]]  | Cadastrar Exercício               |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.04]]  | Editar Exercício                  |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.05]]  | Excluir Exercício                 |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.06]]  | Incluir Participante no Exercício |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.07]]  | Remover Participante do Exercício |
| [[RF-05|Requisitos-Funcionais#rf-05]] | [[UC-05.08]]  | Editar Participante do Exercício  |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.01]]  | Listar Processos                          |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.02]]  | Visualizar Processo                       |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.03]]  | Cadastrar Processo                        |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.04]]  | Editar Processo                           |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.05]]  | Excluir Processo                          |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.06]]  | Incluir Modalidade de Ensino no Processo  |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.07]]  | Remover Modalidade de Ensino do Processo  |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.08]]  | Emitir Resumo do Processo                 |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.09]]  | Emitir Previsão de Aquisição de Alimentos |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.10]]  | Emitir Cardápios do Processo              |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.11]]  | Emitir Calendário do Lanche               |
| [[RF-06|Requisitos-Funcionais#rf-06]] | [[UC-06.12]]  | Avaliar Processo                          |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.01]]  | Listar Preparações                |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.02]]  | Visualizar Preparação             |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.03]]  | Cadastrar Preparação              |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.04]]  | Editar Preparação                 |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.05]]  | Excluir Preparação                |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.06]]  | Incluir Ingrediente na Preparação |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.07]]  | Remover Ingrediente da Preparação |
| [[RF-07|Requisitos-Funcionais#rf-07]] | [[UC-07.08]]  | Editar Ingrediente da Preparação  |

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-01%5D%20Gest%C3%A3o%20de%20Unidades%20Executoras.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-02%5D%20Gest%C3%A3o%20de%20Nutrientes.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-03%5D%20Gest%C3%A3o%20de%20Refer%C3%AAncias%20Nutricionais.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-04%5D%20Gest%C3%A3o%20de%20Alimentos.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-05%5D%20Gest%C3%A3o%20de%20Exerc%C3%ADcios.png)

![](https://github.com/renatouchoa/enutri/blob/artefatos/uc/%5BRF-06%5D%20Gest%C3%A3o%20de%20Processos.png)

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