**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Organização do Projeto](#2-organização-do-projeto)
 * 2.1. [Identificação do time de desenvolvimento](#21-identificação-do-time-de-desenvolvimento)
 * 2.2. [Identificação dos papeis](#22-identificação-dos-papeis)
 * 2.3. [Distribuição dos papeis](#23-distribuição-dos-papeis)
* 3. [Processo de desenvolvimento](#3-processo-de-desenvolvimento)
 * 3.1. [Fases](#31-fases)
 * 3.2. [Marcos](#32-marcos)
* 4. [Metodologias e ferramentas](#4-metodologias-e-ferramentas)

## 1. Introdução

Este artefato registra todas as informações necessárias para gerenciar o projeto Enutri. Seu principal objetivo consiste em definir um plano genérico, contendo as fases e os marcos do projeto.

## 2. Organização do projeto

### 2.1. Identificação do time de desenvolvimento

| Nome                 | Descrição                                                                                                                                                                                   |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ângelo Neto          | Acadêmico do [[Curso Superior de Tecnologia em Gestão da Tecnologia da Informação|GTI]] do [[Instituto Federal de Educação, Ciência e Tecnologia do,Tocantins|IFTO]] - [[IFTO]].                                 |
| Bárbara Cavalcante   | [[Nutricionista]] responsável técnica pelo [[Programa Nacional da Alimentação Escolar|PNAE]] na [[Secretaria Municipal de Educação|Semec]] ([[Semec]]) do município de Paraíso do Tocantins |
| Renato Uchôa Brandão | Acadêmico do [[Curso Superior de Tecnologia em Gestão da Tecnologia da Informação|GTI]] do [[Instituto Federal de Educação, Ciência e Tecnologia do,Tocantins|IFTO]] - [[IFTO]].                |

### 2.2. Identificação dos Papeis

| Papel              | Descrição                                                                                                                                                                                                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Arquiteto          | Este papel é responsável por definir a arquitetura de software,,incluindo a tomada das principais decisões técnicas que orientam todo o design e a implementação do projeto.                                                                                                                           |
| Gerente do Projeto | Conduz o planejamento do projeto, coordena as interações com os,Stakeholders e mantêm a equipe de projeto focada em alcançar os objetivos do projeto.                                                                                                                                                  |
| Analista           | A pessoa neste papel representa os interesses do cliente e do usuário final, recolhendo informações dos _Stakeholders_ para entender o problema a ser resolvido, capturando os requisitos e definindo suas prioridades.                                                                                |
| Testador           | Este papel é responsável pelas principais atividades do esforço de teste. Estas atividades incluem identificar, definir, implementar e conduzir os testes necessários, bem como registrar e analisar os resultados dos testes.                                                                         |
| Desenvolvedor      | Este papel é responsável por desenvolver uma parte do sistema, incluindo a construção de seu design de forma que ele atenda a arquitetura e possivelmente a prototipagem da interface de usuário, e então implementar, executar o teste de unidade e integrar os componentes que são parte da solução. |
| _Stakeholder_      | Este papel representa grupos de interessados cujas necessidades devem,ser satisfeitas pelo projeto. É um papel que pode ser executado por qualquer um que seja (ou potencialmente possa ser) materialmente afetado,pelo resultado do projeto.                                                          |

### 2.3. Distribuição de Papeis

| Papel              | Renato Uchôa Brandão | Ângelo Neto | Bárbara Cavalcante |
|--------------------|----------------------|-------------|--------------------|
| Arquiteto          |           x          |      x      |                    |
| Gerente do Projeto |           x          |             |                    |
| Analista           |           x          |      x      |                    |
| Testador           |           x          |      x      |                    |
| Desenvolvedor      |           x          |      x      |                    |
| _Stakeholder_      |                      |             |          x         |

## 3. Processo de Desenvolvimento

### 3.1. Fases

| Fase       | Início                | Término               | Objetivos                                                                                                                                      |
|------------|-----------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Concepção  | 08/10/2016            | 18/10/2016 (Previsão) | Determinar o escopo e os objetivos do projeto.                                                                                                 |
| Elaboração | 20/10/2016 (Previsão) | 13/11/2016 (Previsão) | Desenvolver a arquitetura e projetar as funcionalidades do sistema.                                                                            |
| Construção | 14/11/2016 (Previsão) | 15/01/2017 (Previsão) | Implementar e testar da maior parte do software.                                                                                               |
| Transição  | 16/01/2017 (Previsão) | 23/01/2017 (Previsão) | Implantar o software para no ambiente do cliente e obter da concordância dos _stakeholders_ de que o desenvolvimento do produto está completo. |

### 3.2. Marcos

| Marco                                   | Data Prevista | Data da Entrega | Objetivos                                                                                                                                                                                                                                                                        |
|-----------------------------------------|---------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Marco dos Objetivos                     | 19/10/2016    | -               | 1. Escopo do projeto definido; <br> 2. Requisitos principais do sistema identificados; <br> 3. Ciclo de vida do desenvolvimento descrito; <br> 4. Abordagem arquitetural definida;<br> 5. Projeto planejado; <br> 6. Consenso obtido entre os _stakeholders_.                    |
| Marco da Arquitetura                    | 13/11/2016    | -               | 1. Casos de uso especificados;<br> 2. Banco de dados implantado;<br> 3. Framework implantado e configurado;<br> 4. Interface com o usuário implementada;<br> 5. Casos de uso priorizados para a implementação;<br> 6. Lista de Itens de Trabalho alimentada com os Casos de Uso. |
| Marco da Capacidade Operacional Inicial | 15/01/2017    | -               | 1. 100% dos Casos de Uso implementados.                                                                                                                                                                                                                                          |
| Marco da Liberação do Produto           | 23/01/2017    | -               | 1. Sistema implantado no ambiente do cliente;<br> 2. Usuários treinados;<br> 3. Sistema homologado.                                                                                                                                                                              |

## 4. Metodologias e ferramentas

### 4.1. Gestão do Projeto

* O Cronograma do projeto será mantido por meio do software Planner.
* A Lista de Itens de Trabalho será mantida através da ferramenta Projects do GitHub;

### 4.2. Documentação do Projeto

A maioria dos artefatos de documentação do projeto será mantida através da ferramenta Wiki do GitHub.

### 4.3. Modelagem

A produção de modelos UML será feita através do software Astah Community. Os artefatos e os diagramas convertidos em imagem (PNG) estarão disponíveis no _branch_ Artefatos do repositório.

### 4.4. Codificação

A codificação do sistema utilizará preferencialmente a IDE Netbeans.

### 4.5. Versionamento

* O versionamento será feito através do sistema GIT;

#### 4.5.1. Repositórios

* O código-fonte será mantido através de um repositório público do GitHub, contendo os seguintes _branches_:
 * **master** - Código em produção (versão homologada do sistema);
 * **dev** - Código em versão beta (versão em homologação);
 * **gh-pages** - Arquivos do website de apresentação do Enutri;
 * **artefatos** - Demais artefatos do projeto que não estão na Wiki (diagramas, etc.).

#### 4.5.2. Numeração das versões

* A numeração das versões seguirá as regras do [[Versionamento Semântico 2.0.0|http://semver.org/lang/pt-BR/]];

## 5. Lições aprendidas

(A ser redigido no fim do projeto)