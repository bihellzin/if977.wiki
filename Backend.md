# Backend
`💡 Este tópico abordará todas as tecnologias e práticas utilizadas para a construção do servidor da aplicação.`

Dado que nosso objetivo é criar uma aplicação para rodar nos browsers dos usuários, 24/7, resolvemos escolher:
 
## Node
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/node.jpg" alt="Node" height="200px" />

## Express
Estamos usando Express.Js para escrever nossas APIs de back-end. Para obter um guia de introdução ao Express.Js, verifique esta [documentação](https://expressjs.com/pt-br/4x/api.html).

## ORM
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typeorm.png" alt="TypeOrm" height="200px" />

Para podermos utilizar todo o poder da programação orientada à objetos que Typescript consegue oferecer, decidimos utilizar a ideia de [Mapeamento Objeto-Relacional](https://pt.wikipedia.org/wiki/Mapeamento_objeto-relacional), a partir da qual escreveremos queries. Com o uso do [Typeorm](https://typeorm.io/#/) - o escolhemos porque pode ser utilizado com React, Node, além de dispor de funcionalidades como [Active Record](https://typeorm.io/#/active-record-data-mapper/what-is-the-active-record-pattern) e [Data Mapper](https://typeorm.io/#/active-record-data-mapper/what-is-the-data-mapper-pattern) - conseguiremos, a partir de sua compatibilidade com PostgreSQL gerar todas as estruturas em SQL das entidades da aplicação. 

### Abaixo exibiremos uma demonstração de como estamos a utilizar esta ferramenta na prática:
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typeorm_execution.PNG" alt="TypeOrm" height="300px"/>


Toda vez que inicializamos o Back-End, O Banco de Dados é acionado, de maneira que conseguimos observar se tudo está a correr da maneira planejada.

## PostgreSQL
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/postgres.jpg" alt="Postgresql" height="200px" />

Nos usamos Postgres para nossa base de dados. Para o guia de como começar com Postgres, verifique a esta [documentação](https://www.postgresql.org/docs/).
