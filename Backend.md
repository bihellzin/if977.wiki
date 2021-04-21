# Backend
`💡 Este tópico abordará todas as tecnologias e práticas utilizadas para a construção do servidor da aplicação.`

Dado que nosso objetivo é criar uma aplicação para rodar nos browsers dos usuários, 24/7, resolvemos escolher:
 
## Node
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9d603825-f99b-4694-acd2-b3e13db2d4b9/react.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210414%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210414T220934Z&X-Amz-Expires=86400&X-Amz-Signature=4ac0c286bb06a8258dadc59fca11e7ca1139bb14669609057b3dad6ea2dd595d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22react.jpeg%22" alt="React" height="200px" />

## Express
Estamos usando Express.Js para escrever nossas APIs de back-end. Para obter um guia de introdução ao Express.Js, verifique esta [documentação](https://expressjs.com/pt-br/4x/api.html).

## ORM
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/0aa8ffb9-7545-44d1-bfaa-1422c4ccf280/typeorm.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210414%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210414T221551Z&X-Amz-Expires=86400&X-Amz-Signature=3a287c1a370bb25133798c1d370f7b64350219b88bd87c822156e549ffd5afeb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22typeorm.png%22" alt="Typescript" height="200px" />

Para podermos utilizar todo o poder da programação orientada à objetos que Typescript consegue oferecer, decidimos utilizar a ideia de [Mapeamento Objeto-Relacional](https://pt.wikipedia.org/wiki/Mapeamento_objeto-relacional), a partir da qual escreveremos queries. Com o uso do [Typeorm](https://typeorm.io/#/) - o escolhemos porque pode ser utilizado com React, Node, além de dispor de funcionalidades como [Active Record](https://typeorm.io/#/active-record-data-mapper/what-is-the-active-record-pattern) e [Data Mapper](https://typeorm.io/#/active-record-data-mapper/what-is-the-data-mapper-pattern) - conseguiremos, a partir de sua compatibilidade com PostgreSQL gerar todas as estruturas em SQL das entidades da aplicação. 

### Abaixo exibiremos uma demonstração de como estamos a utilizar esta ferramenta na prática:
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typeorm_execution.PNG" alt="TypeOrm" height="300px"/>


Toda vez que inicializamos o Back-End, O Banco de Dados é acionado, de maneira que conseguimos observar se tudo está a correr da maneira planejada.

## PostgreSQL
<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/798117d5-70d9-447d-9b61-e616e2df5b8c/postgres.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210414%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210414T221631Z&X-Amz-Expires=86400&X-Amz-Signature=00de5e0c43e2d4f31e8cb0b378a0ff464353ac97b48867dd798b35f2df31c081&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22postgres.jpg%22" alt="Postgresql" height="200px" />

Nos usamos Postgres para nossa base de dados. Para o guia de como começar com Postgres, verifique a esta [documentação](https://www.postgresql.org/docs/).
