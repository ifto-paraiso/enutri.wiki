**Histórico de Revisões**

| Data | Iteração | Descrição |
|------|----------|-----------|
| 18/10/2016 | [[IP-I1]] | Elaboração inicial do documento |

# 1. Introdução

Este artefato contém a definição da visão das partes interessadas a respeito do produto a ser desenvolvido, especificada em termos das principais características, necessidades e restrições. Contém um esboço dos principais requisitos vislumbrados para o sistema.

# 2. Posicionamento

## 2.1. Definição do problema

* **O Problema**: A Coordenação da [[Alimentação Escolar|PNAE]] do município de [[Paraíso do Tocantins]] enfrenta dificuldades no planejamento e no [[controle nutricional]] dos [[cardápios]].
* **Afeta**: Todos os envolvidos na gestão do [[PNAE]] no âmbito municipal (nutricionista, coordenadores, gestores e assistentes): 
* **Impacto**: Ineficiência do controle nutricional dos cardápios e dos processos administrativos; 
* **A solução deve:** Ser uma solução informatizada para a gestão das informações, provendo recursos para elaboração de cardápios e previsões de aquisição de alimentos.

## 2.2. Descrição do produto

* **Público-alvo**: Todos os envolvidos na gestão do [[PNAE]] no município de Paraíso do Tocantins (nutricionista, coordenadores, gestores e assistentes);
* **Descrição sintética**: Sistema de apoio à gestão da alimentação escolar;
* **O produto**: Uma solução _open source_ para auxiliar na elaboração de [[cardápios|Cardápio]] e [[previsões de aquisição de alimentos|Previsão de Aquisição de Alimentos]] do PNAE.

# 3. Partes interessadas

## 3.1. Descrição das partes interessadas

* **Nutricionista** - 

* **Coordenador da Alimentação Escolar** - 

* **Assistente Administrativo** -

* **Coordenador de Apoio Escolar** -

## 3.2. Ambiente

Os usuários deverão ter acesso à internet através de um computador _[[desktop|Desktop]]_ e utilizar uma impressora para impressão dos relatórios gerados pelo sistema.

# 4. Visão do produto

## 4.1. Perspectiva geral

O sistema tem por objetivo, inicialmente, a informatização do processo de [[planejamento da alimentação escolar|Planejamento da Alimentação Escolar]], que consiste no planejamento dos cardápios e na emissão de previsões de aquisição de alimentos.

## 4.2. Funcionalidades

### 4.2.1. Requisitos Funcionais

* **[RF-01] Gestão de [[Exercícios|Exercício Financeiro]]** - Os Processos de Execução da Alimentação deverão estar relacionados a um [[Exercício Financeiro]]. Os Exercícios deverão ser gerenciáveis, ou seja, deverá ser possível criar, editar e excluir Exercícios.

* **[RF-02] Gestão de Alimentos** - Os alimentos (elementos fundamentais dos cardápios) deverão estar armazenados em uma base gerenciável, contendo seus atributos necessários à instrução das informações nutricionais.

* **[RF-03] Gestão de [[Unidades Executoras|Unidade Executora]]** - As Unidades Executoras deverão ser armazenadas em uma base gerenciável, ou seja, deverá ser possível criar, editar e excluir Unidades Executoras.

* **[RF-04] Gestão de [[Processos de Execução da Alimentação|Processo de Execução da Alimentação]]** - 

* **[RF-05] Centralização de Processos** - Deverá ser possível elaborar Processos compostos de outros Processos. Isso se faz necessário para a elaboração de licitações centralizadas.

* **[RF-06] Gestão de Preparações** - O sistema deverá possuir uma base gerenciável de preparações (cardápios pré-definidos) para evitar repetição de trabalho pelos usuários.

* **[RF-07] Gestão de Cardápios** - Os processos serão compostos pelos cardápios. O sistema deverá permitir a inclusão, edição e exclusão de cardápios de um processo.

* **[RF-08] Emissão de Relatórios** - O sistema deverá emitir inicialmente quatro relatórios:

 * **Resumo Sintético do Processo** - Contém as informações básicas do processo, a relação de cardápios e a tabela da média diária dos valores nutricionais servidos.

 * **Cardápios** - Relação de cardápios de um processo, contendo seus ingredientes, quantidade per capita, macronutrientes e datas de atendimento.

 * **Calendário do Processo** - Relação de cardápios de um processo ordenada por data de atendimento.

 * **Previsão de Aquisição de Alimentos** - Relação de todos os alimentos, bem como suas respectivas quantidades, a serem utilizados em um processo.

* **[RF-09] Gestão de Usuários** - O acesso ao sistema deverá ser restrito a usuários cadastrados em uma base gerenciável. Os usuários deverão ser classificados de acordo com um nível de acesso. Cada nível deverá ter a acesso apenas às funcionalidades determinadas.

### 4.2.2. Requisitos Não Funcionais

* **[RNF-01] Sistema WEB** - O sistema deverá ter todas as suas funcionalidades plenamente disponíveis através de um navegador _web_.

* **[RNF-02] Interface consistente** - O sistema deverá ter uma interface amigável. Todas as páginas deverão ter consistência visual.

* **[RNF-03] Alta disponibilidade** - O sistema deverá estar disponível em 99% do tempo, priorizado o intervalo compreendido das 6h às 19h, de segunda-feira a sexta-feira.

* **[RNF-04] Modularidade** - O sistema deverá ser desenvolvido de forma modular, facilitando o acréscimo de novas funcionalidades no futuro.

* **[RNF-05] Licenciamento Livre** - O sistema deverá ter seu código-fonte aberto distribuído sob licença livre.

### 4.2.3. Licenciamento e instalação

O sistema será desenvolvido para atender as necessidades específicas da Coordenação da Alimentação Escolar do município de Paraíso do Tocantins. Todo o código-fonte será disponibilizado em repositório público (GitHub) sob licença GPL v3.

Os mantenedores do código-fonte do repositório original não se responsabilizarão por outras instalações ou [[forks|Fork]].

## 4.3. Interligação com outros sistemas

Neste momento não existem interligações com outros sistemas. Porém, em atualizações futuras pode ser considerado o interfaceamento com o [[Sistema de Gestão de Prestação de Contas do FNDE|SIGPC]].

# 5. Restrições

1. O desenvolvimento do sistema não levará em consideração a sua utilização através de dispositivos móveis;
2. A manutenção do sistema, bem como a realização de backups, será de responsabilidade do cliente;
