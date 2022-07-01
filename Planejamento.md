_**Uma versão resumida e em formato de apresentação desta sessão está disponível no repositório [aqui](https://github.com/lChilmanl/HandGun/blob/main/Docs/HandGun_Planejamento.pdf).**_

O primeiro passo em qualquer projeto é decidir o que fazer, e pra mim foi bastante difícil. Considerei algumas possibilidades do que fazer, mas toda vez que começava a desenvolver mais a ideia acabava desistindo porque parecia muito complexo de desenvolver ou não ficaria divertido de jogar, eu justamente estava atrás de uma ideia que fosse o equilíbrio entre esses dois.

Uma coisa só se manteve entre as diversas ideias que tive, desde o princípio, que era fazer algo similar a uma Power Glove. Eu sou fissurado por VR/AR, mesmo não tendo tido muitas oportunidades de experimentar a tecnologia em primeira mão, e desde que fiquei sabendo da Power Glove original que foi criada muito antes da tecnologia VR se tornar vastamente presente fiquei com vontade de fazer algo parecido, porque vamos encarar é simplesmente legal demais.

Focando na ideia da Power Glove eu continuei pensando em ideias de projeto até que finalmente cheguei no conceito inicial da Hand Gun, que parecia ser a ideia mais promissora dentre as demais que tive, com isso me decidi por seguir pra frente com ela.

***

## Conceito
Inspirado pela Power Glove e levando meu gosto por VR/AR acabei chegando numa ideia que combinasse um pouco de cada um desses de forma interessante e que não tivesse uma complexidade muito grande de ser desenvolvido, afinal esta foi minha primeira experiência trabalhando com Arduino e eletrônica no geral.

A ideia se trata de uma "reinvenção" ou "adaptação" de [Beat Saber](https://store.steampowered.com/app/620980/Beat_Saber/), um dos jogos mais populares nas plataformas de VR. Caso você não esteja familiarizado, Beat Saber é um jogo de ritmo, um "runner parado" por assim dizer, em que os alvos vêm até sua direção e você deve destruí-los. No jogo você tem dois sabres, vermelho para mão esquerda e azul para mão direita, e para destruir um alvo você tem de usar o sabre da cor correta e cortá-lo na orientação indicada pelo alvo.
 
Minha ideia foi, basicamente, substituir os sabres de luz por uma arma ou algo que disparasse projéteis ou feitiços, dai o nome super pensado para o projeto. Essa "arma" seria mirada pelo movimento da mão e os alvos seriam destruídos pelo tipo específico de disparo que pode ser escolhido de acordo a pose feita com a mão.

O único porém é que por mais que seja minha vontade, atualmente não tenho a possibilidade de desenvolver projetos para VR, que seria a plataforma ideal para o projeto, mas isso acabou dando até mais sentido em desenvolver a Hand Gun pois ela passa a ser uma plataforma alternativa ao VR com funções bastante similares, pelo menos dentro das limitações do projeto.

## Tecnologia
_É importante citar que aqui estou relatando as escolhas de modelos e componentes que eu fiz, não as únicas possíveis para o projeto, então caso você queira replicar o projeto lembre que existem muitos itens que podem ser substituídos facilmente ou até mesmo você pode pensar em uma solução completamente diferente para realizar as mesmas funções, como vai ser possível de ver que eu mesmo fiz para o tracking dos dedos._

Com a pergunta "O que fazer?" respondida chegou a a hora de entender o "Como?". O objetivo agora era selecionar os componentes eletrônicos e o modelo de Arduino que juntos fossem capazes de suprir todas as funções necessárias para o projeto: captação de movimento, tracking dos dedos, e conexão sem fio - que não foi citada anteriormente mas é interessante já que se trata de um controle que vai se mover bastante -, além de funções simples como botão para atuar o disparo.

Outro pequeno detalhe que levei em consideração foi tentar reduzir ao máximo ou até extinguir a necessidade de trabalhar com solda, sei que eu seria capaz fazer isso, porém não tinha uma área de trabalho ideal para manusear um ferro de solda com tranquilidade.

Com a orientação do meu professor e um pouco de pesquisa consegui rapidamente selecionar os componentes necessários para o desenvolvimento do projeto.

### Arduino - Cérebro
Para este componente eu poderia optar por diversos modelos. Primeiramente estava considerando a utilização de um [Arduino Uno](https://docs.arduino.cc/hardware/uno-rev3) ou [Arduino Micro](https://docs.arduino.cc/hardware/micro), por mais que o modelo Uno não seja tão pequeno quanto o Micro, ambos tem um tamanho aceitável para colocar em uma luva além de serem capazes de suprir todas funções básicas de Arduino que seriam necessárias (quantidade de portas, forma de alimentação de energia, passagem de dados). O porém desses modelos é que eu teria de utilizar unidades de **conexão sem fio** e de **captação de movimento** (componentes que capturam variação de ângulo e, em alguns casos, movimento). Mesmo que não seja um grande problema, o ideal seria um modelo que já possuísse essas funções, para simplificar desenvolvimento além de reduzir o valor gasto. 

Levando isso em consideração e, de novo, com a orientação do professor Fernando Pinho Marson o modelo de Arduino escolhido para o projeto foi o [Arduino Nano IoT 33](https://docs.arduino.cc/hardware/nano-33-iot). Assim, considerando os pontos citados ele foi escolhido por conta de algumas características principais que possui:
* Tamanho compacto
* Unidade de conexão WiFi nativa
* Unidade IMU(acelerômetro + giroscópio) nativa

### Tracking dos dedos
Como eu estava na procura de uma solução simples e não tinha acesso a algo como a tecnologia de tracking de mão e dedos presente em algumas das grandes plataformas de VR, minha primeira opção foi utilizar sensores flexíveis.

Esse tipo de sensor possui forma de uma pequena faixa e detecta com certa precisão o quão dobrado está. Por conta de como os dedos se movem, mesmo com apenas um desses sensores em cada dedo é possível reproduzir com bastante fidelidade a posição dos dedos, sem ser necessário um sensor para cada sessão do dedo. Inclusive por conta desse movimento do dedo existem tecnologias que utilizam apenas um fio colocado na ponta do dedo e roteado ao longo do dedo até o pulso para determinar a posição do dedo. Enquanto ambas opções tragam a maior precisão no tracking dos dedos, elas possuem alguns problemas. No caso dos sensores flexíveis o valor elevado e a dificuldade de encontrar fizeram essa opção ser desconsiderada. Já no caso do sistema de fios que teria de atuas junto de alguns potenciômetros, a dificuldade de montagem dessa "engenhoca" com as habilidades e recursos que tenho disponíveis fez com que eu também desconsiderasse a opção.

Agora que eu havia averiguado as duas opções para tracking que eu já sabia que funcionam por ter visto ser utilizadas em outros projetos e acabei tendo de descartar ambas tive de partir para pesquisa de soluções alternativas. A primeira coisa que me ocorreu é que para este projeto eu não tinha necessidade de captar a posição exata dos dedos, apenas saber se eles estão fechados/dobrados ou abertos/esticados. Essa simples realização abriu uma grande quantidade de possibilidades. A primeira opção que pensei foi simplesmente um botão que seria apertado por cada dedo quando estivesse dobrado, mas como essa ideia não me agradou muito parti novamente para a pesquisa de outras opções. Depois de bastante procura acabei passando por um vídeo que ensinava a montar placas de pressão caseiras(não me pergunte como eu cheguei nisso, eu estava fundo no buraco da internet). O funcionamento dessas placas se baseia em abrir e fechar circuitos, assim como interruptores e botões funcionam, é bem simples: 
* Primeiro fio deve ser conectado à fonte de energia(ou no nesse caso uma das portas digitais) e outro conectado no terra/negativo de um circuito(no caso do Arduino a porta Ground)
* A outra ponta desses fios tem de ser conectada a uma folha de papel alumínio(ou seja desencapar a ponta para que o fio faça contado com a folha)
* Quando essas 2 folhas fizerem contato o circuito passa a ser completo/fechado

Usando esse conceito e aplicando na proporção da mão, é possível posicionar esses contatos de papel alumínio na ponta do dedo e na palma da mão para detectar quando o dedo está totalmente dobrado. 

## Gameplay
Baseado no conceito e nas funções já indicadas que o jogo vai ter, foi possível pensar nas mecânicas de jogo:
* O sistema de pontuação e fase no geral seria similar ao de Beat Saber, que é bem padrão para qualquer jogo de ritmo
* A mira desta "arma" seria feita com a mão acompanhando o movimento assim como os controles de VR fazem, e além disso todas outras funções e botões seriam colocadas nesse controle em forma de luva o que retrata muito bem o que a Power Glove fazia, assim como sua estética
* As fases tem número e frequência de obstáculos diferentes - baseado na música de fundo da fase
* Os obstáculos spawnam aleatoriamente em uma das posições predeterminadas, sempre da mesma distância do player
* O disparo é efetuado com um simples botão
* Variação dos alvos: para destuir um alvo deve ser utilizado um tipo de disparo correto, que é indicado pelo visual dele
* Para disparar tipos de tiros diferentes é utilizado o tracking dos dedos, que em conjunto formam uma pose da mão. Certas poses permitem disparar os tipos de disparos necessários para destruir os alvos 