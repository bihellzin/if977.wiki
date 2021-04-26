`💡 Summarize your team's approach to engineering here.`

# Regras para a construção de código

Códigos bem escritos, legíveis e funcionais são importantíssimos para a o pleno funcionamento da nossa equipe. Antes de fazermos um commit, tentamos, algumas vezes sem sucesso, avaliar critérios como o design, funcionalidade - o código funciona do jeito que o autor deseja? -, complexidade - é possível construir um código com as mesmas funções, porém mais simples? -, testes - o código possui testes automatizados? -, nomeação - as variáveis possuem nomes claros e coesos? -, estilo - o código segue nossas diretrizes de padrão? -, entre outros.

## Padrões a Seguir

A fim de que nosso código fique o mais padronizado possível, facilitando sua atualização e modificação, estamos a aplicar algumas diretrizes de construção de código.

- Em geral, os símbolos importados via `import` deverão manter o mesmo nome. 

    ```jsx
    import * as RoomController from './room.controller.ts';
    import * as AuthController  from './auth.controller.ts';
    ```

- Alinhamento Horizontal é desencorajado

    ```jsx
    {
    jogadores: 15, // Show de bola
    rodadas: 10, // show de bola
    };

    {
    jogadores:   15, // Desencorajado
    rodadas:     10, // Desencorajado
    };
    ```
- Sempre declarar variáveis locais com `const`

    ```jsx
    const env = process.env.NODE_ENV;
    const defaultOptions = await getConnectionOptions();
    ```

- Nunca declarar mais de uma variável por declaração

    - Permitido :thumbsup::
        ```jsx
        const SocketContext = createContext<Socket>(SocketClient.socket);
        const SocketConsumer = SocketContext.Consumer;
        ```
    - Não Permitido :thumbsdown::
        ```jsx
        const userRepository = getRepository(User), const user = new User();
        ```

- Não usar o construtor `Array`

    - Não permitido :rotating_light::
        ```jsx
        const secongs_0= new Array(s1, s2, s3);
        const secongs_1 = new Array(s1);
        const secongs_2 = new Array();
        ```
    No segundo caso, existem duas possibilidades: se `s1` for um número inteiro, então `secongs_1` será um array de tamanho `s1`, no qual todos os elementos serão `undefined`; se `s1` não for um número inteiro, uma exceção ocorrerá.

    - Permitido :dart::
        ```jsx
        const secongs_0 = [s1, s2, s3];
        const secongs_1 = [s1];
        const secongs_2 = [];
        ```

- Dê preferência à `Arrow Functions`
    ```jsx
    socket.on('disconnecting', (reason: any) => {
        if (player.roomId && player.roomId in rooms) {
            rooms[player.roomId].messages.push({
            id: uuid(),
            from: player.id,
            message: 'has left!',
            });
            Object.keys(rooms[player.roomId].players).map(id => {
            if (player.roomId) {
                socket.to(id).emit('chat-message', rooms[player.roomId].messages);
                socket.to(id).emit('player-left', player.id);
            }
            });
        }
    });
    ```

- Sempre colocar `()` quando invocar um construtor
    ```jsx
    app = new App([new AuthController()]).app;
    ```

- Todas as variáveis `const` devem estar no singular se não forem compostas
    ```jsx
    const room = roomRepository.create();
    const data = await roomRepository.save(room);
    ```
    - Compostas seguirão o `camel case`
        ```jsx
        const musicRepository = getRepository(Music);
        const roomRepository = getRepository(Room);
        ```

# Lições Aprendidas

No decorrer dos últimos 2 meses, nosso grupo botou a mão na massa e empenhou-se para construir um software legal, cativante e funcional, o qual, no futuro - esperamos -, será utilizado por milhares de usuários. Nesse processo, aprendemos, erramos, identificamos problemas e soluções, refletimos acerca da necessidade de utilizarmos uma tecnologia `X` a utilizarmos a tecnologia `Y`, em conjunto com a aplicação de técnicas estudas na disciplina de [Engenharia de Software](https://github.com/IF977/if977). Como resultado de todo esse trabalho prático e reflexivo, pudemos extrair algumas conclusões, as quais formam este tópico - as [lições aprendidas](https://www.pmi.org/learning/library/lessons-learned-next-level-communicating-7991) são extremamente importantes para qualquer projeto, posto que, no caso de sua ausência, nossa equipe estará fadada a repetir os mesmos erros cometidos aqui, em projetos futuros, e os acertos cometidos aqui poderão igualmente ser esquecidos. Abaixo traremos algumas questiúnculas sobre as quais nos debruçamos. 

- Ao testarmos a aplicação, os usuários poderão enviar inúmeras mensagens, as quais serão armazenadas no banco  de dados relacional - se fosse um NoSQL, a depender da ramificação da aplicação, poderíamos melhorar o desempenho das consultas. No entanto, para que os outros usuários partícipes da sala possam ver a mensagem, deverão, cada um, fazer consultas ao Backend a fim de pegar cada mensagem enviada. O ideal, como observado por nossa equipe, seria construir o módulo de mensagem via socket, porque, dessa maneira, somente uma requisição processaria todos os pedidos. Além disso, poderíamos armazenar a requisições em cache. 

- Outro ponto de aprendizado para o nosso grupo foi a importância de dividir as branches no `Github`. Como passamos boa parte do período de desenvolvimento realizando `commits`na branch `Master`, alguns códigos e soluções foram acidentalmente excluídos. Na parte final do projeto, criamos uma branch `Dev`. Mudanças eram implementadas e, ao cabo de uma sessão de programação, se o código estivesse a funcionar corretamente, faríamos o merge com a branch `Master`.

## Pontos Positivos
 
 <img src="https://github.com/bihellzin/if977/blob/master/wiki_images/positivos.gif" alt="Genre_Test" height="450px" />

- Programação em Par
- Live-Share do Vs Code
- Modularização do Projeto
- Projeto Desafiador


## Pontos Negativos

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/negativos.gif" alt="Genre_Test" height="460px" />

- Mal Gerenciamento das Branches (Fizemos todos os commits na Master)
- Começamos a Trabalhar no Projeto relativamente tarde
- Má definição das Competências (Não se tinha uma definição rigorosa de quem ficaria no Back ou Front-End)
- Subestimamos a Complexidade do Projeto

# Como Tomamos as Principais Decisões Acerca do Projeto

Quando iniciamos o projeto, algumas discussões ocorreram via [Whatsapp](https://en.wikipedia.org/wiki/WhatsApp) e [Discord](https://en.wikipedia.org/wiki/Discord_(software)). Diversas ideias foram ventiladas - aplicações empresariais, pequenos projetos pessoais -, no entanto decidimos construir um jogo. Por quê o 30Secongs? De acordo com o escopo da disciplina, e o tempo disponível, pensamos em contruir um produto o qual fosse fácil de jogar, multiplataforma - usuários poderiam jogá-lo em qualquer aparelho, exceto TVs, sistemas de automóveis, com um navegador. Dentro da avaliação inicial da aplicação, precisamos avaliar alguns critérios primários relacionados ao projeto - quais sistemas utilizaríamos, quais os benefícios únicos da solução proposta, quais os principais concorrentes no mercado, qual a oportunidade observada pela equipe. Para decidirmos o que fazer, como fazer - o quando fazer fora definido anteriormente, posto que a disciplina possui um cronograma -, conduzimos pesquisas com possíveis usuários, observamos outras aplicações existentes no mercado, suas qualidades, defeitos, ausência de funcionalidades, e buscamos as ferramentas que utilizaríamos no processo. Explicamos abaixo:

- Por que escolhemos fazer um jogo musical?
    ```
    Em nossas pesquisas do mercado atual, identificamos a ausência de um jogo cuja proposta envolvesse música\n e iteratividade em grupo, de forma `gratuita` e síncrona, principalmente em período de pandemia onde a necessidade de entretenimento online em grupo se tornou um meio de suporte psicológico para vários grupos.
    ```
