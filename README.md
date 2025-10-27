# projeto-gerador-massa-dados
Projeto de povoamento de banco de dados PostgreSQL com grande volume de dados para simulação de ambientes reais e otimização de consultas.

# Projeto: Gerador de Massa de Dados em PostgreSQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge&logo=sql&logoColor=white)

## 📄 Descrição do Projeto

Este repositório contém scripts SQL para criar e popular um banco de dados PostgreSQL com um grande volume de dados (**15 milhões de registros**). O objetivo é simular um ambiente de produção que sirva como base para testes de performance, otimização de consultas (`queries`) e estudos de análise de dados.

## 🎯 Contexto e Motivação

Como estudante de Engenharia de Software com foco em Ciência de Dados, percebi a necessidade de trabalhar com datasets que se aproximassem da realidade em termos de volume. Projetos teóricos são ótimos, mas enfrentar os desafios de performance de um banco com milhões de linhas é essencial para o desenvolvimento profissional.

Este projeto foi criado para suprir essa necessidade, servindo como uma base sólida para testar e validar estratégias de banco de dados, machine learning e análise.

## ✨ Funcionalidades Principais

* **Criação de Estrutura:** Script para gerar as tabelas `tipo_despacho`, `documento` e `despacho`, prontas para receber os dados.
* **Povoamento em Massa:** Utiliza um bloco `DO` e a linguagem procedural `PL/pgSQL` para inserir 15 milhões de registros de forma eficiente, através de um laço `LOOP`.
* **Dados Relacionados:** Gera chaves estrangeiras aleatórias para simular a conexão entre as tabelas.

## 🛠️ Tecnologias Utilizadas

* **Banco de Dados:** PostgreSQL
* **Linguagem de Script:** SQL, PL/pgSQL
* **Ferramenta de Acesso:** pgAdmin 4

## 🚀 Como Utilizar

Para replicar este ambiente, siga os passos abaixo:

1.  **Pré-requisitos:**
    * Tenha uma instância do PostgreSQL instalada e em execução.
    * Utilize um cliente de banco de dados de sua preferência (pgAdmin, DBeaver, etc.).

2.  **Passo a Passo:**
    * Clone este repositório:
        ```bash
      (https://github.com/Fatalibgol/projeto-gerador-massa-dados.git)
        ```
    * Conecte-se ao seu servidor PostgreSQL e crie um novo banco de dados.
    * Abra e execute o script `01_create_tables.sql` para criar toda a estrutura de tabelas.
    * Em seguida, abra e execute o script `02_populate_data.sql`.

    ⚠️ **Aviso:** A execução do segundo script é um processo intensivo e pode levar vários minutos para ser concluída, dependendo do hardware da sua máquina.

## 📈 Resultados

O script foi capaz de popular a tabela principal com **15.000.000 de registros**.

* **Tempo de execução em ambiente de teste:** aproximadamente **10 minutos e 10 segundos**.
## 👨‍💻 Autor

Feito por Lucas Gabriel Gois Oliveira 

* **LinkedIn:** [https://www.linkedin.com/in/seu-usuario/](www.linkedin.com/in/lucas-gabriel-8a1a8b172)
* **GitHub:** [https://github.com/seu-usuario](https://github.com/Fatalibgol)
