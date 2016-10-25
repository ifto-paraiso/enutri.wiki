# Enutri: Requisitos Suplementares

**Índice**
* 1. [Introdução](#1-introdução)
* 2. [Categorias de Requisitos Suplementares](#2-categorias-dos-requisitos-suplementares)
* 3. [Relação dos Requisitos Suplementares](#3-relação-dos-requisitos-suplementares)

## 1. Introdução

## 2. Categorias dos Requisitos Suplementares

| Categoria          | Descrição                                                                                 |
|--------------------|-------------------------------------------------------------------------------------------|
| Global             | Requisitos complementares aos requisitos funcionais, abrangendo a aplicação como um todo. |
| Usabilidade        | Referentes à utilização do software pelo usuário.                                         |
| Confiabilidade     | Confiança nos dados armazenados e processados.                                            |
| Desempenho         | Requisitos relacionados ao comportamento do sistema.                                      |
| Suportabilidade    | Requisitos referentes à manutenção do sistema após a implantação.                         |
| Restrição          | Restrições e impedimentos impostos                                                        |
| Interoperabilidade | Interfaces e interações com outros sistemas.                                              |
| Regulação          | Legislação e normas aplicáveis.                                                           |

## 3. Relação dos Requisitos Suplementares

| RS | Categoria       | Descrição                                                                                   | 
|----|-----------------|---------------------------------------------------------------------------------------------|
| 01 | Usabilidade     | As telas do sistema devem possuir consistência visual.                                      |
| 02 | Usabilidade     | Cada funcionalidade deve estar disponível em no máximo 3 cliques.                           |
| 03 | Global          | Os usuários devem estar autenticados para usar o sistema                                    |
| 04 | Global          | O sistema deve registrar em _[[logs|Log]]_ as exceções lançadas.                            |
| 05 | Desempenho      | O sistema deve responder cada requisição em no máximo 4 segundos.                           |
| 06 | Desempenho      | O sistema deve estar disponível 24h por dia, durante no mínimo 99% do tempo.                |
| 07 | Suportabilidade | Deverão ser realizados _backups_ diários.                                                   |
| 08 | Suportabilidade | As dependências do sistema deverão ser atualizadas semanalmente.                            |
| 09 | Suportabilidade | Os softwares do servidor da aplicação, incluindo o O.S., devem ser atualizados semanalmente |
| 10 | Restrições      | Todo o processo de desenvolvimento e vida do sistema deve ser feito com suporte de software livre |
| 11 | Regulação       | O sistema deve ser disponibilizado em repositório público sob licença de software livre     |
| 12 | Restrição       | Os mantenedores do sistema original não se responsabilizarão por _forks_ de outros desenvolvedores |
| 13 | Usabilidade     | Todas as telas do sistema devem possuir uma barra de localização (_breadcrumb_). |
| 14 | Global          | Todos os registros armazenados no banco de dados devem possuir data e horário de criação e da última modificação. |