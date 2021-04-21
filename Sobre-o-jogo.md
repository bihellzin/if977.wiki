# 30 Secongs
<!--ts-->
- [Sumário](#sumário)
- [Justificativa do Projeto](#justificativa)
- [Cenário](#cenário)
- [Regras do Jogo](#regras)
- [Pontuação](#pontuação)
- [Fim do jogo](#fim-do-jogo)
 <!--te-->

## Sumário

Trata-se de um jogo online multiplayer no qual jogadores duelam entre si: Trechos de cerca de 30 segundos de músicas são reproduzidos e o jogadores deverão tentar adivinhar qual é a música. O vencedor? Aquele(a) jogador(a) que conseguir acertar com mais rapidez qual é a música e obtiver, ao cabo das rodadas, a maior pontuação.

## Justificativa do Projeto

Com as limitações impostas pela [pandemia](https://covid19.who.int/), as opções de entretenimento em espaços externos sofreram um impacto de magnitude poucas vezes visto na história da humanidade. Dentro desse contexto, bombaram as opções de entretenimento "indoor", inclusive os [E-sports](https://www.geekwire.com/2021/analysis-video-game-spending-setting-records-can-industry-meet-increasing-demand/). Dessa forma, ponderamos que existia - e continua a existir - espaço para um jogo proposto nos moldes do que trazemos com este projeto. 

### Por que fazer o que estamos a fazer?
- Ausência de jogo cuja proposta associe música e interatividade
- Aumentar a oferta de entretenimento enquanto as pessoas estão a praticar o isolamento social

## Cenário

- Tela de Login: O usuário digitará seu nickname
- Conjunto de salas dividas por gênero musical
- Dashboard com:
    - Pontuação dos jogadores
    - Características da música (gênero, duração, quantidade de letras na música, quantiadade de letras no autor)
    - Timer
- Janela para o input das respostas
- Janela para o chat

## Regras do Jogo
- Um jogador criará uma sala, definindo o gênero das músicas, e compartilhará o código com os demais jogadores.
- A partida iniciará quando houver, ao menos, dois jogadores na sala.
- No decorrer de cada rodada, serão reproduzidas 30 segundos de música, aleatoriamente, do gênero escolhido para a sala. Enquanto que o trecho é reproduzido, os participantes deverão escrever o nome da música.
- Tentativas fracassadas serão compartilhadas entre os jogadores com exceção das que obtiverem similaridade maior do que 90% da resposta correta. Nesse caso, será exibido um alerta informando que o jogador está muito próximo de acertar.

## Pontuação
Ao acertar a música o jogador, o chat do jogador será desativado, e ele receberá pontuação relativa à ordem de acerto (clique na seta para ver o esquema de pontuação):

| Colocação  | Pontuação |
| ---------- | --------- |
| 1ª         | 9pts      |
| 2ª         | 8pts      |
| 3ª         | 7pts      |
| 4ª ou mais | 6pts      |

## Fim do Jogo
A rodada termina quando o jogador com maior pontuação atingir 120 pontos. Ao cabo da rodada, a pontuação será zerada e o jogador receberá um troféu!