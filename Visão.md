# Enutri: Visão do Produto

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Posicionamento](#2-posicionamento)
 * 2.1. [Definição do Problema](#21-definição-do-problema)
 * 2.2. [Descrição do Produto](#22-descrição-do-produto)
* 3. [Partes Interessadas](#3-partes-interessadas)
 * 3.1. [Descrição das Partes Interessadas](#31-descrição-das-partes-interessadas)
 * 3.2. [Ambiente](#32-ambiente)
* 4. [Visão do Produto](#4-visão-do-produto)
 * 4.1. [Perspectiva Geral](#41-perspectiva-geral)
 * 4.2. [Requisitos Funcionais](#42-requisitos-funcionais)
 * 4.3. [Requisitos Suplementares](#43)
 

## 1. Introdução

Este artefato contém a definição da visão das partes interessadas a respeito do produto a ser desenvolvido, especificada em termos das principais características, necessidades e restrições. Contém um esboço dos principais requisitos vislumbrados para o sistema.

## 2. Posicionamento

### 2.1. Definição do problema

* **O Problema**: A Coordenação da [[Alimentação Escolar|PNAE]] do município de [[Paraíso do Tocantins]] enfrenta dificuldades no planejamento e no [[controle nutricional]] dos [[cardápios]].
* **Afeta**: Todos os envolvidos na gestão do [[PNAE]] no âmbito municipal (nutricionista, coordenadores, gestores e assistentes): 
* **Impacto**: Ineficiência do controle nutricional dos cardápios e dos processos administrativos; 
* **A solução deve:** Ser uma solução informatizada para a gestão das informações, provendo recursos para elaboração de cardápios e previsões de aquisição de alimentos.

### 2.2. Descrição do produto

* **Público-alvo**: Todos os envolvidos na gestão do [[PNAE]] no município de Paraíso do Tocantins (nutricionista, coordenadores, gestores e assistentes);
* **Descrição sintética**: Sistema de apoio à gestão da alimentação escolar;
* **O produto**: Uma solução _open source_ para auxiliar na elaboração de [[cardápios|Cardápio]] e [[previsões de aquisição de alimentos|Previsão de Aquisição de Alimentos]] do PNAE.

## 3. Partes interessadas

### 3.1. Descrição das partes interessadas

| Nome                                   |Descrição|
|----------------------------------------|---------|
| **Nutricionista**                      |  |
| **Coordenador da Alimentação Escolar** |  |
| **Técnico Administrativo**             |  |
| **Coordenador de Apoio Escolar**       |  |

### 3.2. Ambiente

Os usuários deverão ter acesso à internet através de um computador _[[desktop|Desktop]]_ e utilizar uma impressora para impressão dos relatórios gerados pelo sistema.

## 4. Visão do produto

### 4.1. Perspectiva geral

O sistema tem por objetivo, inicialmente, a informatização do processo de [[planejamento da alimentação escolar|Planejamento da Alimentação Escolar]], que consiste no planejamento dos cardápios e na emissão de previsões de aquisição de alimentos.

### 4.2. Requisitos Funcionais

| RF     |Nome                                |Descrição|
|--------|------------------------------------|---------|
| **01** | Gestão de Unidades Executoras      | As Unidades Executoras deverão ser armazenadas em uma base gerenciável, ou seja, deverá ser possível criar, editar e excluir Unidades Executoras |
| **02** | Gestão de Nutrientes               |  |
| **03** | Gestão de Referências Nutricionais |  |
| **04** | Gestão de Alimentos                |  |
| **05** | Gestão de Exercícios               |  |
| **06** | Gestão de Processos                |  |
| **07** | Gestão de Processos                |  |
| **08** | Gestão de Preparações              |  |
| **09** | Gestão de Cardápios                |  |
| **10** | Centralização de Processos         |  |
| **11** | Gestão de Usuários                 |  |
| **12** | Controle de Acesso                 |  |

### 4.3. Requisitos Suplementares

> Verificar o documento [[Requisitos Suplementares]]

## 4.2.3. Licenciamento e instalação

O sistema será desenvolvido para atender as necessidades específicas da Coordenação da Alimentação Escolar do município de Paraíso do Tocantins. Todo o código-fonte será disponibilizado em repositório público (GitHub) sob licença GPL v3.

Os mantenedores do código-fonte do repositório original não se responsabilizarão por outras instalações ou [[forks|Fork]].

## 4.3. Interligação com outros sistemas

Neste momento não existem interligações com outros sistemas. Porém, em atualizações futuras pode ser considerado o interfaceamento com o [[Sistema de Gestão de Prestação de Contas do FNDE|SIGPC]].

# 5. Restrições

1. O desenvolvimento do sistema não levará em consideração a sua utilização através de dispositivos móveis;
2. A manutenção do sistema, bem como a realização de backups, será de responsabilidade do cliente;
