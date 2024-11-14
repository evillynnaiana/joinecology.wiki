## Estrutura de Banco de Dados do Sistema Join Ecology🪑:

A seguir, apresento um demonstrativo da estrutura de banco de dados que o sistema Join Ecology seguirá, destacando os relacionamentos e as cardinalidades entre as tabelas:

* A tabela users está relacionada à tabela user_areas em um relacionamento de 1, onde um único usuário pode estar associado a várias áreas.

* A tabela areas também se relaciona com user_areas, indicando que uma área pode estar associada a múltiplos usuários.

* A tabela areas está associada à tabela areas_category em um relacionamento de N:1, no qual uma categoria pode ter diversas áreas, mas cada área pertence a apenas uma única categoria.

Abaixo, segue uma ilustração da estrutura do banco de dados:

![Ambiente Destruído](https://github.com/evillynnaiana/joinecology/blob/148cc3e9f3f7095f47ee8c68e426d1e6a69cd9df/estrutura_banco_dados.png)  