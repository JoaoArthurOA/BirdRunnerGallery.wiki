<h1>-BIRD RUNNER</h1>

Bird Runner é um jogo plataforma 2D, feito por Felipe Maciel e João Arthur Auler, cujo protagonista, Martim Fishman, corre por uma cidade futurista enquanto grafita cartazes de políticos.
<br>
![image](https://github.com/JoaoArthurOA/BirdRunnerGallery/assets/101645963/80ca823a-ecad-422f-ac15-cb56dbe0ee66)
<br>
Martim foi baseado em uma espécie de pássaro real chamado Martim-Pescador-Indiano, também conhecido como Martim-Pescador Anão Oriental.
<br>
<br>
![image](https://github.com/JoaoArthurOA/BirdRunnerGallery/assets/101645963/0b0d9c42-def7-47b7-b2b5-aa6157f7c177)
![image](https://github.com/JoaoArthurOA/BirdRunnerGallery/assets/101645963/8e2d5d22-f8c8-456b-98bf-6ff5536a0743)
<br>

<h1>-Elementos do Jogo</h1>
Dentro do jogo, inicia numa tela de menu. Com a logo animada, o fundo correndo com efeito Parallax e abaixo uma caixa de texto dizendo para pressionar a tecla Espaço. Ao pressionar a tecla, é ativado um canva que apresenta dois botões "Play" e "Graffiti". O botão "Play" chamará a Scene "SugarHill" que é a fase padrão do jogo, onde estão todos os elementos de gameplay. Já o botão "Graffiti" chamará a Scene de mesmo nome, usada para demonstração da mecânica de grafite presente no jogo

<h1>-Desenvolvimento e Funcionamento</h1>
<h3>Personagem Principal</h3>
Sendo um jogo de plataforma, o personagem possui comandos básicos, como o movimento na horizontal e o pulo, para implementar na mecânica de plataforma do jogo, foram adicionadas a mecânica de pulo duplo e dash/deslizar, que além de impulsionar o jogador, também faz com que o personagem deslize, permitindo-o que passe por de baixo de pilares
O movimento horizontal do jogo foi feito utilizando da nova propriedade de Input Manager do Unity, permitindo que possa ser controlado tanto no WASD quanto nas setas do teclado.
O personagem possui 3 "corações" de vida, significando que só é capaz de sofrer 3 contatos com um inimigo, estes corações são representados por latinhas de spray presentes no canto esquerdo superior da tela. Sua apresentação é feita por meio de um canva e seu funcionamento acontece quando a colisão do personagem com um inimigo, ao perder um ponto de vida , ficará inatingível por alguns segundos para que o jogador tenha tempo de reação.
A mecânica de grafite é uma das principais características únicas do jogo. Ao permanecer em contato com um dos objetos semelhantes a cartazes com rosto de pessoas, o jogador pode pressionar a tecla G para pichar o objeto. A programação escolhe aleatoriamente entre 4 grafites disponíveis para gerar ali através de uma array de prefabs.
<h3>Música</h3>
A música foi pensada para combinar com a temática do jogo, por isso, utilizamos as músicas feitas por nosso amigo DaffDzn. Músicas no gênero breakcore, com batidas constantes que realçam a jogabilidade rápida do jogo. No Menu, é tocada a música "Hanzo", durante a fase toca "Penow Pepe" e na tela dos Grafites "Technological Graffiti V2".

<h3>Referências e Inspirações</h3>
Nos inspiramos em dois jogos pertencentes a mesma empresa, SEGA, primeiro sendo Sonic, com o gênero de jogo plataforma mais rápido, dinâmico e fuído, e segundamente, Jet Set Radio, na temática futurista, o personagem realiza manobras radicais, mecânica de grafite e o ambiente urbano.
<br>

<h1> Vídeo demonstração do jogo </h1>



https://github.com/JoaoArthurOA/BirdRunnerGallery/assets/101645963/7b43c606-0f6e-42f5-bf5d-9aab13d913d4


