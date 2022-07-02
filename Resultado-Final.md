Este projeto foi muito interessante para mim, mesmo passando por bastante dificuldade para desenvolver algumas das funções e tendo algumas frustrações me diverti bastante trabalhando com uma tecnologia nova para mim. Como eu todo estou feliz com o processo e com o resultado final. Esta sessão possui algumas informações adicionais sobre Hand Gun assim como faz um fechamento desta wiki.

***

## Análise do resultado
Eu acredito que a medida de sucesso neste projeto venha da combinação entre o quanto das propostas iniciais foram cumpridas com o quanto o resultado final me agradou de forma geral.

Sobre o cumprimento das propostas iniciais eu consegui implementar quase todas. Citando as principais:
* A conexão do Arduino com a Unity
* Mira do jogo baseada no movimento da mão do jogador - mesmo que tenha sido feita de forma diferente do que inicialmente planejado o resultado final ficou dentro das expectativas
* Tracking dos dedos para criar poses de mão que variam o tipo de disparo - também foi aplicado de forma bem diferente do que foi pensado inicialmente mas resultou em uma ótima mecânica
* Fases que tem variação dependente da música 

O jogo de forma geral alcançou as expectativas, todas funções essenciais e a maioria das secundárias foram implementadas. A única função relevante que não está presente no resultado final é a conexão sem fio, que mesmo sendo algo que melhoraria a experiência, não muda consideravelmente o jogo ou o nível de sucesso do projeto.

Com isso eu considero o projeto como um grande sucesso. De forma alguma está perfeito, existe muito polimento que pode ser feito, parte dos códigos está uma bagunça, existem outras funções que podem ser implementação(não só a conexão sem fio) e o próprio hardware poderia passar por um processo de polimento, visto que está no estado mais cru possível de um protótipo. Porém nenhuma dessas coisas transformaria o projeto em outra coisa, apenas o melhoraria, o que acredito que reforce minha posição de que Hand Gun foi um sucesso - exceto pelo nome, que deveria ser outro.

## Sobre o repositório
No [repositório](https://github.com/ChilmanDev/HandGun) estão presentes:
* Projeto do Jogo na Unity
* Build do Jogo
* Sketch utilizado no Arduino
* Documentos e fotos extras utilizados nesta wiki

## Instruções do projeto e jogo
Como o código está bagunçado e sem comentários além do jogo não possuir uma fase de tutorial existem algumas orientações que acho importante passar sobre Hand Gun.

### Projeto
* Input de Arduino ou de Mouse: o projeto suporta utilizar o teclado na fase para comandar o jogo, selecionar o tipo de Input é simples
  * Encontre o objeto RighHandController na cena da fase
  * Este possui um componente ArduinoController e KeyboardController, faça questão de deixar apenas o desejado ativo. Deixando o KeyboardController ativo e o ArduinoController desativado faz o jogo funcionar inteiramente por teclado, o contrário é o setup padrão por Arduino
    * Controlando pelo teclado WASD ou setas controlam a posição da mão, E atira, R recarrega e as teclas UIOP permitem fechar os dedos da mão.
* Criação de fase: é simples e rápido para fazer a criação de uma nova fase.
  * Duplique uma fase existente
  * Substitua o arquivo de música - O GameObject que possui esse elemento vai estar nomeado algo como "100BPM - Nome da música"
  * No componente Music preencha o BPM e duração em segundos da música.
  * No GameManager selecione a dificuldade desejada
  * Para melhor resultado altere também o DelayStart no GameManager para que a música comece a tocar apenas quando os alvos alcançarem o portal que os ativa.

### Jogo
Existem algumas coisa que não são explicadas dentro do jogo que são importantes para que você consiga jogar
* Tipos de disparo:
  * Durante uma fase você verá 2 tipos de alvo, um pegando fogo e outro com raios. Para destruí-los você deve atirar neles com o mesmo tipo de efeito
  * Fazer uma pose de arma com a mão(Indicador e Médio esticados e Anelar e Mínimo dobrados) sua mão passa a ter o efeito de fogo(ele aparece visualmente para deixar claro), quando sua mão está nessa pose você consegue destruir os alvos em chamas 
  * Fazer uma pose de soco com a mão(4 dedos dobrados) sua mão fica "energizada"(aparece visualmente para deixar claro), quando a sua mão está nessa pose você consegue destruir os alvos cheios de raios 
* Cargas/Munição:
  * Você tem 3 cargas de "feitiço/munição", quando elas acabam seus disparos não são mais contabilizados
  * Atirar "no nada" ou usar o tipo de tiro errado num alvo gasta uma carga
* "Cheat code":
  * Pressionar a tecla "Numpad 7" durante uma fase faz ela encerrar instantaneamente
  * Isso não causa nenhum erro no jogo, e a pontuação é referente ao quanto da fase você jogou então também funciona normalmente

## Demonstração
Uma curta e simples demonstração do projeto em funcionamento




[![thumbvideo](https://user-images.githubusercontent.com/64097254/176993276-a5190db1-5d95-477a-b366-a7c563012e68.png)](https://user-images.githubusercontent.com/64097254/176993080-abe81e4b-e046-4ae8-93e3-7b9f4e5e6bab.mp4)


