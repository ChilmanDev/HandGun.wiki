Este projeto foi 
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
* Criação de fase: é simples e rápido para fazer a criação de uma nova fase.
  * Duplique uma fase existente
  * Substitua o arquivo de música - O GameObject que possui esse elemento vai estar nomeado algo como "xxxBPM - Nome da música"
  * No componente Music preencha o BPM e duração em segundos da música.
  * Para melhor resultado altere também o DelayStart no GameManager para que a música comece a tocar apenas quando os alvos alcançarem o portal que os ativa.


### Jogo
