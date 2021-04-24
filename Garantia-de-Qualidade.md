# Diretrizes de Garantia de Qualidade

`💡 Este tópico expõe os processos utilizados por nossa equipe para a garantia de qualidade a fim de entregar um produto de software livre de bugs.`

Como vimos durante a disciplina, os processos de Garantia de Qualidade de um software permitem que este chegue ao usuário final com a menor quantidade possível de bugs. Além disso, os processos supracitados buscam assegurar que o software passará por processos de refatoração e melhorias no futuro, de maneira que possa adaptar-se a novas demandas e corrigir possíveis inconsistências que porventura venham a surgir em integrações futuras. Com essas informações em mente, nosso grupo realizar alguns testes automatizados, usando [Jest](https://jestjs.io/docs/getting-started). Buscamos observar os princípios [FIRST](https://engsoftmoderna.info/cap8.html) os quais satisfazem às seguintes propriedades:

- [x] Rápidos
- [x] Independentes
- [x] Determinísticos
- [x] Auto-Verificáveis
- [x] Escritos o quanto antes :EMOJICODE: 

## Processos

## Testes

### Testes de Integração

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/testing_routine.PNG" alt="testing_routine" height="300px" />

- Rotina de testes automatizados

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/test_error.PNG" alt="test_error" height="300px" />

- Alguns casos de teste falharam nesta execução

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/tests_3.png" alt="tests" height="300px" />

- Mais uma execução da rotina de testes

### Testes Unitários

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/test_room_controller.png" alt="tests_unitarios" height="300px" />

- Estamos a testar alguns módulos do controller "room"

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/genre_test_jest.PNG" alt="Genre_Test" height="220px" />

- Teste do Modelo Sala

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/music_test_jest.PNG" alt="Genre_Test" height="250px" />

- Teste do módulo Música

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/room_owner_test_jest.PNG" alt="Genre_Test" height="250px" />

- Teste de consistência da sala: cada e toda sala deverá ter um owner

### Fazendo alterações no código

Abaixo elencamos um corpo de boas práticas para alterações no código:

- Teste os PRs rigorosamente antes de solicitar uma revisão:exclamation:
- Inclua casos de teste que você verificou em sua descrição de RP:exclamation:

### Revisão do código

Abaixo elencamos um corpo de boas práticas para revisões do código:

- Se a mudança for substancial e voltada para o usuário, puxe o galho para baixo.
- Teste para casos (particularmente casos extremos) que o autor de RP pode ter perdido.

### Garantia de Qualidade

Abaixo elencamos um corpo de boas práticas para assegurar a qualidade do produto:

- Veja a lista de itens que serão lançados no dia seguinte.
- Vá para baixo na lista um por um e teste completamente as alterações.
- Sempre testar funcionalidades novas:exclamation:
- Comunicação ampla com os programadores:exclamation: