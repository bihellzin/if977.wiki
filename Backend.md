# Backend
`💡 Este tópico abordará todas as tecnologias e práticas utilizadas para a construção do servidor da aplicação.`

Dado que nosso objetivo é criar uma aplicação para rodar nos browsers dos usuários, 24/7, resolvemos escolher:
 
## Typescript
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typescript.png" alt="Typescript" height="200px" />

Dado que nosso objetivo, de acordo com princípios estudados na disciplina de [Engenharia de Software](https://github.com/IF977/if977), é construir códigos com a menor quantidade possível de erros, debugáveis, limpos, e inteligíveis, não pensamos 2 vezes: Typescript é a solução! Como uma linguagem de programação [tipada](https://www.sitepoint.com/typing-versus-dynamic-typing/), concede-nos um arcabouço de ferramentas poderosíssimo, com o qual podemos construir uma aplicação cujos códigos são orientados à [refatoração](https://engsoftmoderna.info/cap9.html).

[Documentação](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)

## Node
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/node.jpg" alt="Node" height="200px" />

Além de ter sido escolhido por conta de sua suposta curva tranquila de aprendizado, além de juntar-se à familiaridade dos integrantes da equipe com Typescript\Javascript, estamos a utilizar o Node.js por conta de sua fantástica capacidade de manejar diversas conexões concorrentes, o que é ideal para os objetivos desta aplicação. Adicionalmente, o seu package manager, [Npm](https://docs.npmjs.com/), apresenta-se como uma excelente fonte de templates e bibliotecas as quais podem ser incorporadas ao código, adicionando valor ao projeto.

[Documentação](https://nodejs.org/en/docs/)

## Express
Estamos usando Express.Js para escrever nossas APIs de back-end. Trata-se de uma excelente alternativa para o manejo de requisições e respostas via HTTP. Outrossim, forcene também configurações extremamente úteis para a aplicação - configuração de portas, templates para a renderização da resposta etc.  

[Documentação](https://expressjs.com/pt-br/4x/api.html).

## ORM
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typeorm.png" alt="TypeOrm" height="200px" />

Para podermos utilizar todo o poder da programação orientada à objetos que Typescript consegue oferecer, decidimos utilizar a ideia de [Mapeamento Objeto-Relacional](https://pt.wikipedia.org/wiki/Mapeamento_objeto-relacional), a partir da qual escreveremos queries. Com o uso do [Typeorm](https://typeorm.io/#/) - o escolhemos porque pode ser utilizado com React, Node, além de dispor de funcionalidades como [Active Record](https://typeorm.io/#/active-record-data-mapper/what-is-the-active-record-pattern) e [Data Mapper](https://typeorm.io/#/active-record-data-mapper/what-is-the-data-mapper-pattern) - conseguiremos, a partir de sua compatibilidade com PostgreSQL gerar todas as estruturas em SQL das entidades da aplicação. 

### Abaixo exibiremos uma demonstração de como estamos a utilizar esta ferramenta na prática:
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/typeorm_execution.PNG" alt="TypeOrm" height="300px"/>



Toda vez que inicializamos o Back-End, O Banco de Dados é acionado, de maneira que conseguimos observar se tudo está a correr da maneira planejada.

[Documentação](https://typeorm.io/#/connection)

## PostgreSQL
<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/postgres.jpg" alt="Postgresql" height="200px" />

Estamos a utilizar o Postgres para nossa base de dados. 

[Documentação](https://www.postgresql.org/docs/).
