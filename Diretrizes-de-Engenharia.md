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

- *Por que escolhemos fazer um jogo musical?*  

    <br />
        Em nossas pesquisas do mercado atual, identificamos a ausência de um jogo cuja proposta envolvesse música e iteratividade em grupo, de forma `gratuita` e síncrona, principalmente em período de pandemia onde a necessidade de entretenimento online em grupo se tornou um meio de suporte psicológico para vários grupos.
<br />

- *Como foi feita a escolha das ferramentas utilizadas no projeto?*

    <br />
    Para hospedar a aplicação, decidimos utilizar o `Heroku` por conta de sua facilidade de uso - conseguimos hospedar, implantar e desenvolver a aplicação - e seu potencial de escalabilidade. Para os objetivos da disciplina, conseguimos hospedar a aplicação de maneira gratuita.
    <br />
    <br />

    Na escolha das ferramentas de programação, decidimos usar o estado da arte das stacks - `Typescript`, com `Node` no Back-End e `React` no Front-End; Controle de versionamento com `Git`. O que motivou essas escolhas foi o atual nível de familiaridade dos membros da equipe - quase todos os membros trabalham com uma ou mais tecnologias presentes na stack adotada. O framework de `testes`, o `banco de dados` e o `Orm` foi sugerido por @KaesarZ o qual guiou os demais integrantes da equipe na sua adoção e implementação. 
<br />

- *Definição dos papéis dos integrantes da equipe*

    <br />
    Procuramos distribuir bem as atividades de maneira que ficassem equilibradas para todos os integrantes. Adicionalmente, um critério cuja observação foi crucial para o desenvolvimento do projeto e, consequentemente, a adoção da `Programação em Par` foi o nível de domínio de uma ferramente: no grupo foi observado um desnível de habilidade com certas ferramentas. 
<br />

- *Quais os aspectos relevantes considerados na construção do protótipo?*

    <br />
    Com o uso do Figma, iniciamos a construção do protótipo com a seguinte ideia em mente: como atingiremos o público-alvo da aplicação? Com essa dúvida em mente, decicimos pela construção de um PWA por conta de sua simplicidade de construção - a partir de uma base de código única, conseguiríamos construir uma aplicação para rodar em navegadores no Windows, iOS e Linux. Um aspecto relevante observado fora a capacidade interativa do jogo - as pessoas comunicar-se-iam por meio de um chat. Para o critério de competitividade, decidimos projetar na tela os placares dos usuários - a aplicação terá um pódio. Um debate bastante frutífero ocorreu acerca das cores e a decisão final ficou com o verde - pensamos numa interface chamativa e, ao mesmo tempo, arrojada e amigável para as partidas. Nada muito forte ou excessivamente chamativo.

<br />

- *Quais os indicadores serão adotados para medir a performance do protótipo e quais as metas para cada indicador?*

    - Escolhemos 5 indicadores: 

        - Satisfação dos usuários: após a jogatina deveram ser capturados o feedback de satisfação do usuário. A meta de satisfação será 4 em uma escala de 1 a 5.

        - Tempo resposta da aplicação: o tempo de carregamento das páginas da aplicação. A meta de tempo resposta da aplicação é de 100ms.

        - Taxa de correção de erros encontrados: a relação entre a quantidade de erros corrigidos em razão a quantidade de erros encontrados. A meta de taxa de correção de erros encontrados é de 99%.

        - A taxa de cobertura de testes: a relação entre códigos produzidos e códigos executados durante o teste. A meta de cobertura de testes será de 80%.
<br />

- *Quais os próximos passos?*

    <br />
    Após o término da criação e construção do protótipo, decidimos sondar alguns usuários, de maneira que pudéssemos extrair possíveis melhorias e coletar informações acerca de suas experiências com a aplicação. Por meio de formulários no Google, pudemos captar o que acharam do design da aplicação, quais os aspectos consideraram positivos, quais negativos, a fim de conseguirmos amadurecer o ecossistema do négocio proposto. Na última semana da disciplina, testamos a jogabilidade do MVP com alguns usuários, e pudemos captar alguns pontos de acerto e erro, sob a perspectiva do usuário final.

<br />
