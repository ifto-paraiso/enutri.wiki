# Enutri: Plano do Projeto

**Índice**
* 1. [Introdução](#1-introdução)
    * 1.1. [Referências](#11-referências)
* 2. [Organização do Projeto](#2-organização-do-projeto)
    * 2.1. [Membros do Time](#21-membros-do-time)
    * 2.2. [Papéis](#22-papéis)
    * 2.3. [Distribuição de Papéis](#23-distribuição-dos-papéis)
* 3. [Processo de Desenvolvimento](#3-processo-de-desenvolvimento)
* 4. [Ciclo de Vida](#4-ciclo-de-vida)
    * 4.1. [Fases](#41-fases)
    * 4.2. [Iterações](#42-iterações)
    * 4.3. [Marcos](#43-marcos)

## 1. Introdução

Este artefato define os parâmetros para o acompanhamento do progresso do projeto e especifica os objetivos de alto nível das iterações e seus marcos. Descreve também como o projeto está organizado e quais papéis estão atribuídos a quem.

### 1.1. Referências

* [[Glossário]];
* [[Visão]].

## 2. Organização do Projeto

### 2.1. Membros do Time

| Nome | Descrição |
|------|-----------|
| Bárbara | Nutricionista da Secretaria Municipal de Educação e Cultura de [Paraíso do Tocantins - TO](http://www.paraiso.to.gov.br), responsável técnico pelo [[Programa Nacional da Alimentação Escolar|Glossário#pnae]] em âmbito municipal. |
| Renato Uchôa Brandão | Acadêmico do Curso Superior de Tecnologia em Gestão da Tecnologia da Informação do [Instituto Federal de Educação, Ciência e Tecnologia do Tocantins](http://www.paraiso.ifto.edu.br) |

### 2.2. Papéis

| Papel | Descrição |
|:-----:|-----------|
| Analista | A pessoa nesta responsabilidade representa os interesses do cliente e dos usuários finais recolhendo informações dos _stakeholders_ para entender o problema a ser resolvido, capturando os requisitos e definindo suas prioridades. |
| Arquiteto | Este papel é responsável por definir a arquitetura do software, incluindo a tomada das principais decisões técnicas que orientam todo o design e a implementação do projeto. |
| Desenvolvedor | Este papel é responsável por desenvolver uma parte do sistema, incluindo a construção de seu [[_design_|Glossário#design]] de forma que ele atenda a [[arquitetura|Glossário#arquitetura]] e possivelmente a prototipagem da interface de usuário, e então [[implementar|Glossário#implementação]], executar o [[teste de unidade|Glossário#teste-unitário]], e [[integrar|Glossário#integração]] os componentes que são parte da solução. |
| Gerente do Projeto | Conduz o planejamento do projeto, coordena as interações com os _stakeholders_ e mantêm a equipe de projeto focada em alcançar os objetivos do projeto. |
| Testador | Este papel é responsável pelas principais atividades do esforço de teste. Estas atividades incluem identificar, definir, implementar e conduzir os testes necessários, bem como registrar os resultados dos testes e analisar os resultados. |
| _Stakeholder_ | Este papel representa os grupos de interesse cujas necessidades devem ser atendidas pelo projeto. É um papel que deve ser executado por qualquer pessoa que é, ou será, afetada materialmente pelo resultado do projeto. |

### 2.3. Distribuição dos Papéis

| Papel              | Bárbara | Renato Uchôa Brandão |
|--------------------|:-------:|:--------------------:|
| Analista           ||x|
| Arquiteto          ||x|
| Desenvolvedor      ||x|
| Gerente do Projeto ||x|
| Testador           ||x|
| _Stakeholder_      |x||

## 3. Processo de Desenvolvimento

O processo de desenvolvimento segue o modelo de ciclo de vida iterativo e incremental, sendo baseado no [[OpenUP|Glossário#openup]] em conjunto com a metodologia _Feature Driven Development_ (Desenvolvimento Dirigido por Funcionalidade) para a fase de construção.

## 4. Ciclo de Vida

### 4.1. Fases

| Fase       | Objetivos | Início     | Fim        | Duração |
|:----------:|-----------|:----------:|:----------:|:-------:|
| Concepção  | O propósito desta fase é conseguir entendimento simultâneo entre todos os stakeholders dos objetivos de ciclo de vida para o projeto. | 27/10/2016 | 30/10/2016 | 03 dias |
| Elaboração | O propósito desta fase é estabelecer uma linha de base da arquitetura do sistema e prover uma base estável para o volume de esforço de desenvolvimento na próxima fase. | 30/10/2016 | 13/11/2016 | 13 dias |
| Construção | Terceira das quatro fases no ciclo de vida do projeto, a construção  tem foco no design, implementação e teste das funcionalidades para desenvolver um sistema completo. | 14/11/2016 | 15/01/2017 | 57 dias |
| Transição  | A finalidade desta fase é assegurar que o software esteja pronto para ser entregue aos usuários. | 16/01/2017 | 23/01/2017 | 07 dias |

### 4.2. Iterações

| Fase      | Iteração     | Objetivos  | Início     | Fim        | Duração  |
|:---------:|:------------:|------------|:----------:|:----------:|:--------:|
| Concepção | [[I1|IP-I1]] | Iniciar o projeto e descrever a visão do produto e do problema a ser resolvido. | 27/10/2016 | 30/10/2016 | 3 dias   |
|Elaboração|[[E1|IP-E1]]|Refinar os requisitos, especificar os casos de uso e elaborar casos de teste.|30/10/2016|15/11/2016|16 dias|
|Elaboração|[[E2|IP-E2]]|Desenvolver o banco de dados da aplicação.|15/11/2016|17/11/2016|2 dias|
|Elaboração|[[E3|IP-E3]]|Desenvolver os sistemas de autenticação e controle de acesso|22/12/2016|23/12/2016|1 dia|
|Construção|[[C1|IP-C1]]|Desenvolver demais funcionalidade da gestão de usuários.|23/12/2016|24/12/2016|1 dia|

### 4.3. Marcos

| Marco                          | Data       | Objetivos |
|--------------------------------|:----------:|-----------|
| Objetivos                      | 30/10/2016 | Concordância dos _stakeholders_ sobre a definição do escopo, estimativas iniciais do cronograma, definições e prioridades para um conjunto inicial de requisitos. |
| Arquitetura                    | 13/11/2016 | Estabilidade da [[Visão]] e da arquitetura; elementos de maior risco tratados e resolvidos por meio de protótipos e testes de avaliação; iterações da fase de Construção planejadas; ambiente de desenvolvimento implantado e configurado.  |
| Capacidade Operacional Inicial | 15/01/2017 | Liberação do produto estável e madura o suficiente para ser implantada na comunidade de usuários; todos os casos de uso, regras de negócio, testes, e demais requisitos implementados; manual do usuário desenvolvido. |
| Liberação do Produto           | 23/01/2017 | Produto pronto; satisfação dos usuários e aceitação do produto; Início do ciclo de vida de melhorias e manutenção. |