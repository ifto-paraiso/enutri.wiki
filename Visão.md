# Enutri: Visão

**Índice**

* 1. [Introdução](#1-introdução)
    * 1.1. [Referências](#11-referências)
* 2. [Posicionamento](#2-posicionamento)
    * 2.1. [Oportunidade](#21-oportunidade)
    * 2.2. [Definição do Problema](#22-definição-do-problema)
    * 2.3. [Definição do Produto](#23-definição-do-produto)
* 3. [_Stakeholders_](#3-stakeholders)
    * 3.1. [Descrição dos _Stakeholders_](#31-descrição-dos-stakeholders)
    * 3.2. [Ambiente do Usuário](#32-ambiente-do-usuário)
* 4. [Visão do Produto](#4-visão-do-produto)
    * 4.1. [Necessidades e Funcionalidades](#41-necessidades-e-funcionalidades)
* 5. [Restrições](#5-restrições)

## 1. Introdução

Este artefato contém a definição da visão dos _stakeholders_ a respeito do produto a ser desenvolvido, especificada em termos das principais características e necessidades dos _stakeholders_. Contém um esboço dos principais requisitos vislumbrados para o sistema.

### 1.1. Referências

* [[Documento de Requisitos|Requisitos]]
* [[Glossário]]
* [[Modelo de Casos de Uso]]

## 2. Posicionamento

### 2.1. Oportunidade

O desenvolvimento do Enutri atende à demanda por softwares livres que auxiliem a gestão da alimentação escolar de pequenos municípios.

### 2.2. Definição do Problema

* **Problema:** Ausência de mecanismos eficientes de gestão do processo de planejamento da alimentação escolar.
* **Quem é afetado:** Todos os envolvidos na gestão do [[PNAE|Glossário#pnae]] no âmbito municipal de Paraíso do Tocantins (coordenadores, nutricionistas e técnicos administrativos).
* **Impacto:** Controle nutricional da alimentação escolar e [[porcionamento|Glossário#porcionamento]] ineficientes; alta frequência de erros humanos em cálculos; fragmentação de informações.
* **A solução deve:** Gerenciar as informações dos processos e cardápios de todas as [[Unidades Executoras|Glossário#unidade-executora]] da rede municipal de ensino; fornecer relatórios precisos e detalhados das informações nutricionais dos cardápios servidos.

### 2.3. Definição do Produto

* **Para** gestores e colaboradores envolvidos na gestão do [[PNAE|Glossário#pnae]] em âmbito municipal de Paraíso do Tocantins
* **Que** buscam eficiência nos processos de gestão da alimentação escolar
* **O Enutri** auxilia o processo de planejamento da alimentação escolar
* **Que** proporciona a gestão de informações necessárias ao planejamento da alimentação escolar, favorecendo o controle nutricional e reduzindo a probabilidade de ocorrências de erros decorrentes de procedimentos manuais.
* **Diferente** das soluções proprietárias disponíveis no mercado
* **Nosso produto** é uma solução livre, de desenvolvimento colaborativo, escalável, e permite manutenções e acréscimos de funcionalidades futuras.

## 3. _Stakeholders_

### 3.1. Descrição dos _Stakeholders_

| Nome | Descrição | Responsabilidades |
|------|-----------|-------------------|
| Nutricionista || Fornecer informações sobre a gestão nutricional do [[PNAE|Glossário#pnae]];|
| Coordenador da Alimentação Escolar |  | Fornecer informações sobre a gestão do [[PNAE|Glossário#pnae]] no âmbito da [[rede municipal de ensino|Glossário#rede-municipal-de-ensino]]; |
| Coordenador de Apoio Escolar || Fornecer informações sobre a gestão do [[PNAE|Glossário#pnae]] no âmbito das [[Unidades Executoras|Glossário#unidade-executora]].|
| Técnico Administrativo || Fornecer informações sobre os procedimentos técnicos da gestão do [[PNAE|Glossário#pnae]] no âmbito da [[rede municipal de ensino|Glossário#rede-municipal-de-ensino]].|

### 3.2. Ambiente do Usuário

Os usuários estão distribuídos geograficamente pelo município. Os Coordenadores de Apoio Escolar estão localizados nas 15 Unidades Executoras, enquanto que a Nutricionista, a Coordenadora da Alimentação Escolar e os demais Técnicos Administrativos trabalham na Secretaria de Educação. A quantidade total de colaboradores (20) se mantém estável nos últimos 20 anos. Esse número pode ser alterado em função de abertura ou extinção de novas Unidades Executoras.

Os ciclos de tarefas são compostos por exercícios e processos. Os exercícios financeiros têm duração de 1 (um) ano. Os processos de execução da alimentação escolar são abertos mensalmente pelas Unidades Executoras, compreendendo as etapas: planejamento, licitação, execução, e prestação de contas. As etapas de planejamento e licitação duram, juntas, cerca de uma semana e antecedem o mês em que ocorre a etapa de execução. A prestação de contas ocorre posteriormente à execução, e tem duração de cerca de uma semana.

Os Coordenadores de Apoio Escolar se deslocam até a Secretaria de Educação para, juntamente com a Nutricionista, realizarem o planejamento do processo: elaboração dos cardápios e da previsão de aquisição de alimentos. O sistema, por utilizar os recursos da internet e da web, permitirá que esse deslocamento ocorra com menos frequência, pois a elaboração dos cardápios poderá ser realizada na própria Unidade Executora e analisada pela Nutricionista na Secretaria de Educação.

O trabalho atualmente é realizado com auxílio de computadores com sistema operacional Windows através dos softwares Microsoft Excel e Microsoft Word. Todas as tarefas de cálculo são feitas manualmente ou através de planilhas eletrônicas, quando possível. O sistema permitirá a eliminação de compra de licenças de softwares proprietários, visto que poderá ser utilizado em um navegador web independentemente de sistema operacional.

## 4. Visão do Produto

## 4.1. Necessidades e Funcionalidades

1. Gerenciar o processo de planejamento da alimentação escolar, permitindo a elaboração de processos, cardápios e favorecendo o controle nutricional;
1. Permitir que o(a) nutricionista avalie os processos elaborados pelas Unidades Executoras;
1. Permitir que os usuários utilizem o sistema tanto na Entidade Executora quando nas Unidades Executoras;
1. Emitir os relatórios necessários (previsões de aquisição de alimentos, cardápios, informações nutricionais, etc.);
1. Ser uma solução livre, com código-fonte aberto para colaboradores.

## 5. Restrições

1. O sistema inicialmente não atenderá aos processos de licitação, execução (entrega de alimentos, controle de estoque e atendimento) e prestação de contas da alimentação escolar;
1. O projeto não abordará os ciclos posteriores de manutenção e melhorias.