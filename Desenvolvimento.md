Depois de conseguir pensar em um projeto interessante e fazer a pesquisa necessária para comprovar, até um certo nível pelo menos, que é um projeto viável eu pude começar o desenvolvimento de fato do hardware e software necessários para alcançar o resultado esperado que foi definido pelo conceito e gameplay.

Esta é uma sessão longa então aqui vocÊ pode saltar direto para a parte desejada:
  * [Tinkercad](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#tinkercad)
  * [Aplicação real + Arduino IDE](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#aplicação-real--aduino-ide)
  * [Unity](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#unity)
  * [Problemas](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#problemas)
***

## Tinkercad
A fase inicial foi planejar o circuito e código que seria utilizado com o Arduino. Depois de explorar um pouco o Tinkercad e entender melhor como a plataforma e os componentes eletrônicos funcionam eu pude, depois de algumas tentativas fazer a primeira versão do circuito. 

### Primeiro circuito
_Disponível [aqui](https://www.tinkercad.com/things/1nV3yoBIb2A)_

![Hand Gun mk0](https://user-images.githubusercontent.com/64097254/176803423-967c8423-fcf1-4d92-8450-4db12e5431c0.png)

```
// C++ code
//
const int calibration = 2;
const int ledC = 8;

const int trigger = 4;
const int ledT = 12;

const int vibrator = 6;

const int finger[4] = { A0, A1, A2, A3};

int flexVal[4] = {0,0,0,0};

void setup()
{
  Serial.begin(9600);
  
  pinMode(calibration, INPUT_PULLUP);
  pinMode(trigger, INPUT_PULLUP);
  
  pinMode(ledC, OUTPUT);
  pinMode(ledT, OUTPUT);
  
  pinMode(vibrator, OUTPUT);
  
  digitalWrite(vibrator, 1000);
  
}

void loop()
{
  
  for(int i=0; i <4; i++){
  	flexVal[i] = analogRead(finger[i]);
    flexVal[i] = map(flexVal[i], 990, 1017, 0, 100);
    Serial.print("Finger ");
    Serial.print(i);
    Serial.print(": ");
    Serial.println(flexVal[i]);
  }
  
  if(digitalRead(calibration) == LOW) digitalWrite(ledC, HIGH);
  else digitalWrite(ledC, LOW);
  
  if(digitalRead(trigger) == LOW) digitalWrite(ledT, HIGH);
  else digitalWrite(ledT, LOW);
  
  
  
  Serial.println("------------------");
}
```

A primeira versão, por mais que bem mais simples do que a final, se mostrou promissora, esta versão foi desenvolvida ainda durante a etapa de planejamento, por isso que contém os sensores flexíveis. Nesta versão minha única preocupação foi captar os dados dos sensores flexíveis, pois eu imaginava até então que o tracking dos dedos seriam uma das partes mais complexas.

![Hand Gun mk0 - Serial Monitor](https://user-images.githubusercontent.com/64097254/176804050-22bdb312-be7d-409a-af0f-4ee5d1a1261d.png)

Esta etapa foi um sucesso. O modelo de circuito base foi desenvolvido e eu consegui captar os dados do sensor flexível com um algoritmo simples.

### Circuito baseado na placa de pressão

_Disponível [aqui](https://www.tinkercad.com/things/4X53ETH5Kkj)_

![Hand Gun mk0 1 - Gambiarra Edition](https://user-images.githubusercontent.com/64097254/176805473-732beb78-1216-490e-a2d5-f78b1d791c9e.png)

Este circuito foi o a adaptação que eu fiz depois da etapa de planejamento, agora considerando o mecanismo dos pedaços de papel alumínio nos dedos. Infelizmente esse modelo acabou ficando confuso pelo roteamento de cabos na breadboard, mas assim como o primeiro serviu como uma prova de conceito mais do que qualquer outra coisa. Os cabos rosas representam a ação de dobrar o dedo e fechar o circuito.
```
// C++ code
//
const int calibration = 4;

const int trigger = 7;

const int vibrator = 3;

const int finger[4] = { 12, 11, 10, 9};

void setup()
{
  Serial.begin(9600);
  
  pinMode(calibration, INPUT_PULLUP);
  pinMode(trigger, INPUT_PULLUP);
  
  pinMode(finger[0], INPUT_PULLUP);
  pinMode(finger[1], INPUT_PULLUP);
  pinMode(finger[2], INPUT_PULLUP);
  pinMode(finger[3], INPUT_PULLUP);
 
  
  pinMode(vibrator, OUTPUT);
  
  //digitalWrite(vibrator, 1000);
  
}

void loop()
{
  
  for(int i=0; i <4; i++){
    Serial.print("Finger ");
    Serial.print(i);
    Serial.print(": ");
    if(digitalRead(finger[i]) == LOW){
    	Serial.println("CLOSED");
    }
    else{
      Serial.println("OPEN");
    }
  }  
  
  if(digitalRead(trigger) == LOW) {
    Serial.println("Triger Pressed");
    digitalWrite(vibrator, HIGH);
  }
  else digitalWrite(vibrator, LOW);
  if(digitalRead(calibration) == LOW) Serial.println("Calibration Pressed");
  
  
  Serial.println("------------------");
}
```

É interessante apontar que a parte do algoritmo que diz respeito ao tracking dos dedos foi a mesma utilizada no código final, pois mesmo sendo simples era toda a informação necessária.

Também começam a aparecer mais componentes responsáveis pelo feedback para o player. Já na primeira versão eu havia colocado o motor de vibração mas não estava funcional, já nesta um dos botões ativa o motor e uma buzina. Ainda, eram apenas alguns testes que eu estava realizando.

### Circuito final

_Disponível [aqui](https://www.tinkercad.com/things/lKDgGzGBIVR)_

O terceiro e último modelo de circuito foi criado na verdade apenas após a finalização do projeto, já que a partir do modelo base que o segundo circuito me ofereceu eu passei a testar muito mais diretamente com o Arduino físico e desenvolvendo o software no Arduino IDE.

![Hand Gun mk1 - Gambiarra Edition](https://user-images.githubusercontent.com/64097254/176808364-96858a7b-4bc7-4f91-9366-3d1b3f814807.png)

Essa versão agora já mais "legível" foi o modelo final que representa a montagem da Hand Gun. A breadboard menor na parte inferior é está como representação do mecanismo de tracking dos dedos, infelizmente não tem uma forma ideal de traduzir isso para o Tinkercad e não tive tempo de fazer um montagem para isso. Além disso temos o algoritmo:

```
const int vibrator = 12;
const int trigger = 11;
const int reload = 10;
const int led = 2;

const int finger[4] = { 6, 7, 8, 9};

bool on = false;
bool pressed = false;


void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);

  pinMode(vibrator, OUTPUT);
  pinMode(trigger, INPUT_PULLUP);
  pinMode(reload, INPUT_PULLUP);
  pinMode(led, OUTPUT);

  pinMode(finger[0], INPUT_PULLUP);
  pinMode(finger[1], INPUT_PULLUP);  
  pinMode(finger[2], INPUT_PULLUP);  
  pinMode(finger[3], INPUT_PULLUP);  

  
}

void loop() {  

    fingers();
    
    buttons();

    Serial.println(' ');
}


void toogle(){
  on = !on;
}

void fingers(){
  for(int i=0; i<4; i++){
    if(digitalRead(finger[i]) == LOW){  
      Serial.print("CLOSED");    
    }
    else{
      Serial.print("OPEN");
    }
    Serial.print(' ');
  }
}

void buttons(){
  if(digitalRead(trigger) == LOW){
    Serial.print("FIRE");
    shoot(true);
  }
  else{
    Serial.print("OFF");
    shoot(false);
  }

  Serial.print(" ");
  
  if(digitalRead(reload) == LOW){
    Serial.print("RELOAD");
  }
  else{
    Serial.print("OFF");
  }

  Serial.print(" ");
}

void shoot(bool v)
{
  if(v)
  {
    digitalWrite(vibrator, HIGH);
    digitalWrite(led, HIGH);
  }
  else 
  {
    digitalWrite(vibrator, LOW);
    digitalWrite(led, LOW);
  }
   
}
```

Este algoritmo foi retirado diretamente do final que foi utilizado no projeto, apenas não possui as partes referentes à IMU(acelerômetro e giroscópio). Essa forma de comunicação em que cada componente de input representa uma parte da string enviada para o Serial Monitor é o padrão que foi utilizado no projeto, pois é a forma que o Ardity(plug-in utilizado na Unity) utiliza para "compreender" o Arduino.

Segue a lista de componentes utilizados:
```
* 1 x Arduino Nano IoT 33
* 2 x Resístores de 1kΩ
* 1 x Resístor de 220Ω
* 1 x Transístor NPN
* 1 x Motor de vibração de celular
* 2 x Botões
* 1 x LED Vermelho
* 1 x Breadboard Half-size
```
Lembrando que não estão inclusos jumpers, os mecanismos de tracking dos dedos nem nenhum dos materiais para montagem estrutural da luva. 

## Aplicação real + Aduino IDE

Com os modelos já estruturados no Tinkercad, agora era hora de botar a mão na massa. Primeiramente para utilizar o Arduino é necessário baixar a [Arduino IDE](https://www.arduino.cc/en/software), o que possibilita enviar o código para o Arduino para que então funcione. Com isso, apenas experimentei um pouco com funções básicas do Arduino como utilização de botões e acender LEDs. Foi uma pequena experimentação principalmente para perder o medo de estragar alguma coisa e começar a me acostumar com os componentes.

![IMG_2235-2](https://user-images.githubusercontent.com/64097254/176872489-8fabcf9f-b1d4-4a6e-9345-2d985201567f.png)

Tanto essas experimentações como o resto do desenvolvimento da Hand Gun foi feito utilizando, além do Arduino, uma breadboard e itens de um kit iniciante de Arduino(componentes como jumpers, resístores de frequências variadas, botões, LEDs).

Em seguida testei pela primeira vez o sistema de tracking dos dedos com uma versão muito similar a que mostrei no planejamento:

![IMG2](https://user-images.githubusercontent.com/64097254/176872992-64897fa8-2354-4515-b543-58a8c68a45a5.png)

A imagem é apenas para referência pois não tenho recordação do sistema que montei de fato para fazer o teste. A maior diferença em relação ao mostrado acima é que em vez de depender de um polo negativo/terra para cada um dos 4 dedos, passei a usar o mesmo para todos. A forma que fiz foi encapar a parte externa de uma pequena caixa com papel alumínio e fazer um cabo entrar em contato com o papel e levar até o terra do Arduino, assim é possível usar apenas uma grande área de contato como terra de vários dedos.

Em seguida complementei esta versão que possuía apenas o tracking dos dedos com dois botões que seriam utilizados para atirar e re-calibrar no futuro. Junto disso fiz a implementação do motor de vibração e do LED para que ativem juntos quando o botão de tiro é pressionado.

Agora mesmo tendo implementado apenas algumas funções as únicas coisas que faltam do lado do Arduino são a conexão WiFi, que não é essencial para o funcionamento, e a captura dos dados do IMU(acelerômetro e giroscópio).

### Captura dos dados do IMU
Primeiramente, para utilizar os dados do IMU é necessário baixar e incluir a biblioteca [Arduino_LSM6DS3](https://www.arduino.cc/reference/en/libraries/arduino_lsm6ds3/). Importante citar que essa é a biblioteca necessária no caso do modelo de Arduino que eu utilizei neste projeto, Nano IoT 33, se você estiver usando outro modelo com IMU nativo ou estiver usando um módulo de acelerômetro e giroscópio independente a biblioteca necessária vai ser diferente.

Depois de diversos testes na tentativa de compreender o comportamento do IMU de acordo com os dados que ele estava registrando, acabei me encontrando em uma situação problemática devido às limitações do modelo que eu escolhi. Para detalhes sobre os problemas e soluções acompanhe a sessão de [Problemas](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#problemas) no fim da página.

Depois de compreender essas limitações e encontrar uma forma de contornar os problemas eu acabei chegando no formato final, em que eu uso apenas os dados do giroscópio - que indica a variação de ângulo - para capturar o movimento da mão, vai ficar mais detalhado na sessão da [Unity](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#unity) em seguida.

Esta é a versão final do código que o Arduino utiliza, também disponível [aqui](https://github.com/ChilmanDev/HandGun/blob/main/Arduino%20IDE%20-%20Sketches/HandGun%20mk0.1.ino) no repositório:

_muita coisa está comentada porque não tive tempo de limpar assim como indiquei no início da wiki_ 

```
#include <Arduino_LSM6DS3.h>
#include <WiFiNINA.h>


const int vibrator = 12;
const int trigger = 11;
const int reload = 10;
const int led = 2;

const int finger[4] = { 6, 7, 8, 9};

bool on = false;
bool pressed = false;

unsigned long last_time = 0;

int count = 0, timer = 50000;

float x, y, z;

int degreeX, degreeY;

float xT = -10.0, yT = -10.0, zT = -10.0;

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  IMU.begin();

  pinMode(vibrator, OUTPUT);
  pinMode(trigger, INPUT_PULLUP);
  pinMode(reload, INPUT_PULLUP);
  pinMode(led, OUTPUT);

  pinMode(finger[0], INPUT_PULLUP);
  pinMode(finger[1], INPUT_PULLUP);  
  pinMode(finger[2], INPUT_PULLUP);  
  pinMode(finger[3], INPUT_PULLUP);  

  
}

void loop() {  
  // put your main code here, to run repeatedly:
  //Print a heartbeat
  // if (millis() > last_time + 2000)
  // {
  // Serial.println("Arduino is alive!!");
  // last_time = millis();
  // }
  // //Send some message when I receive an 'A' or a 'Z'.
  // switch (Serial.read())
  // {
  //   case 'A':
  //     Serial.println(2);
  //     break;
  //   case 'Z':
  //     Serial.println(3);
  //     break;
  // } 

  // if(digitalRead(trigger) == LOW && !pressed){
  //   pressed = true;
  //   toogle();
  // }
  // if(digitalRead(trigger) == HIGH && pressed){
  //   pressed = false;
  // }


  // if(on){
  //   digitalWrite(led, HIGH);
  //   digitalWrite(vibrator, HIGH);
  // }
  // else{
  //   digitalWrite(led, LOW);
  //   digitalWrite(vibrator, LOW);
  // }


  if(count == 0)
  {
    fingers();
    //accel();
    buttons();

    gyro();

    Serial.println(' ');
  }

  count++;

  if(count == timer) count = 0;

}

void toogle(){
  on = !on;
}

void fingers(){
  for(int i=0; i<4; i++){
    if(digitalRead(finger[i]) == LOW){  
      Serial.print("CLOSED");    
    }
    else{
      Serial.print("OPEN");
    }
    Serial.print(' ');
  }
}

void gyro(){
  if (IMU.gyroscopeAvailable()){
    IMU.readGyroscope(x,y,z);

    // if(x < xT || x > 0) 
    // {
    //   Serial.print("X: ");
    //   Serial.print(x);
    //   Serial.print(' ');
    // }
    
    // if(y < yT || y > 0) 
    // {
    //   Serial.print("Y: ");
    //   Serial.print(y);
    //   Serial.print(' ');
    // }
    // if(z < zT || z > 0) 
    // {
    //   Serial.print("Z: ");
    //   Serial.print(z);
    // }

    // if(x < xT || x > 0) Serial.print(x*-1);
    // else Serial.print(0);

    Serial.print(x*-1);

    Serial.print(' ');
    
    // if(y < yT || y > 0) Serial.print(y);
    // else Serial.print(0);

    Serial.print(y);

    Serial.print(' ');

    // if(z < zT || z > 0) Serial.print(z);
    // else Serial.print(0);

    Serial.print(z);

    Serial.print(' ');

    

    // if(y > plusThreshold)
    // {
    //   Serial.println("Collision front");
    //   delay(500);
    // }
    // if(y < minusThreshold)
    // {
    //   Serial.println("Collision back");
    //   delay(500);
    // }
    // if(x < minusThreshold)
    // {
    //   Serial.println("Collision right");
    //   delay(500);
    // }
    //   if(x > plusThreshold)
    // {
    //   Serial.println("Collision left");
    //   delay(500);
    // }    
  }
}

void accel(){
  if (IMU.accelerationAvailable()) {
    float w;
    IMU.readAcceleration(x, y, z);

    x*=100;
    y*=100;

    if(z >= 0)
    {
      degreeX = map(x, -100, 100, -180, 0);
      degreeY = map(y, -100, 100, -180, 0);
    }
    else
    {
      degreeX = map(x, 100, -100, 0, 180);
      degreeY = map(y, 100, -100, 0, 180);
    }

    Serial.print(degreeX);
    //Serial.print(x);
    Serial.print(' ');
    Serial.print(degreeY);
    // Serial.print(y);
    // Serial.print(' ');
    // Serial.print(z);
    // Serial.print(' ');
    // Serial.println(w);
  }
}

void buttons(){
  if(digitalRead(trigger) == LOW){
    Serial.print("FIRE");
    shoot(true);
  }
  else{
    Serial.print("OFF");
    shoot(false);
  }

  Serial.print(" ");
  
  if(digitalRead(reload) == LOW){
    Serial.print("RELOAD");
  }
  else{
    Serial.print("OFF");
  }

  Serial.print(" ");
}

void shoot(bool v)
{
  if(v)
  {
    digitalWrite(vibrator, HIGH);
    digitalWrite(led, HIGH);
  }
  else 
  {
    digitalWrite(vibrator, LOW);
    digitalWrite(led, LOW);
  }
   
}
```

### Montagem da luva
Com toda parte funcional da Hand Gun em ordem a última coisa a fazer é montar os componentes na luva. Novamente, existem muitas formas diferentes de fazer isso. No meu caso, eu combinei os componentes que eu tinha por conta do kit iniciante com itens disponíveis em casa. 

Por conta da quantidade de testes eu eu sabia que estavam por vir além da quantidade de versões diferentes que eu imaginei que teria de fazer até chegar numa que ficasse satisfeito eu optei por fazer a Hand Gun de forma "modular". Em vez de fixar os componentes à luva e vestir tudo de uma vez, eu coloco a luva apenas para proteger a mão e então acoplo os componentes com fios elásticos e conecto todos os cabos necessários. 

Eu acabei dividindo em duas partes: os inputs que ficam na palma da mão e a breadboard com o Arduino no topo da mão.

![glove1](https://user-images.githubusercontent.com/64097254/176873554-75e73f58-669d-46ea-95ae-9635801ff402.png)

Como é possível ver, eu utilizei uma simples caixa de doce para servir de base para a parte dos inputs. Nela eu posicionei o botão de tiro e de re-calibragem, o motor de vibração - esse fica no lado de "dentro" em contato com a palma da mão -, o LED e o terra que completa o mecanismo de tracking dos dedos. Sobre esse último, inicialmente eu tinha apenas a faixa de papel alumínio para fazer o contato com os dedos, assim como indiquei que pode ser feito, porém depois fiz a troca por uma chave de tamanho muito adequado que se mostrou ter um melhor contato.

Assim, a parte física do projeto está feita! Agora partimos para a integração disso com um jogo.

## Unity

_Lembrando que tanto a Build quanto o Projeto do jogo estão disponíveis no [Repositório](https://github.com/ChilmanDev/HandGun)._

Nesta sessão eu vou explicar de forma mais superficial o desenvolvimento do jogo dentro da Unity.

### Comunicação Arduino -> Unity
Primeiro o mais importante para o projeto, para poder fazer um jogo que utiliza Arduino a Unity tem de entender o que o Arduino diz. Para isso eu utilizei o [Ardity](https://assetstore.unity.com/packages/tools/integration/ardity-arduino-unity-communication-made-easy-123819), que é um Plug-in/Asset disponível na Asset Store da Unity. O Ardity possui um setup muito simples, a forma mais fácil de começar é abrir uma das cenas de demonstração, recomendo a "JustRead", indicar a porta de comunicação no "SerialController"-essa porta é a mesma que aparece na Arduino IDE quando seu Arduino está conectado- e você já está pronto pra receber informações do Arduino.

Uma forma fácil de explicar é a partir de um dos códigos de exemplo disponibilizados  "SampleUserPolling_JustRead.cs":
```
/**
 * Ardity (Serial Communication for Arduino + Unity)
 * Author: Daniel Wilches <dwilches@gmail.com>
 *
 * This work is released under the Creative Commons Attributions license.
 * https://creativecommons.org/licenses/by/2.0/
 */

using UnityEngine;
using System.Collections;
using System;

/**
 * Sample for reading using polling by yourself. In case you are fond of that.
 */
 
public class SampleUserPolling_JustRead : MonoBehaviour
{
    public SerialController serialController;

    // Initialization
    protected void Start()
    {
        serialController = GameObject.Find("SerialController").GetComponent<SerialController>();
	}

    // Executed each frame
    void Update()
    {
        string message = serialController.ReadSerialMessage();

        if (message == null)
            return;

        // Check if the message is plain data or a connect/disconnect event.
        if (ReferenceEquals(message, SerialController.SERIAL_DEVICE_CONNECTED))
            Debug.Log("Connection established");
        else if (ReferenceEquals(message, SerialController.SERIAL_DEVICE_DISCONNECTED))
            Debug.Log("Connection attempt failed or disconnection detected");
        else
        {
            //Your code here           
        }
    }
}
```

Apenas com isso você passa a receber todas mensagens que o Arduino está mandando para o Serial Monitor na variável message, e para utilizar esses dados da forma que quiser basta utilizar a área "//Your code here", lembrando que essa mensagem que chega é uma grande String. No meu caso utilizei bastante o .Split() e .Parse() para lidar com a String de dados:
```
//Your code here  
string[] data = message.Split(' ');


            if(data[0].Length > 0)
            {            
                finger[0] = (data[0] == "CLOSED") ? true : false;
                finger[1] = (data[1] == "CLOSED") ? true : false;
                finger[2] = (data[2] == "CLOSED") ? true : false;
                finger[3] = (data[3] == "CLOSED") ? true : false;
            }

            if(data.Length >= 5)
            {
                trigger = (data[4] == "FIRE") ? true : false;

                reload = (data[5] == "RELOAD") ? true : false;
                
            }

            if(data.Length >= 7)
            {
                gyro[0] = Single.Parse(data[6]);
                gyro[1] = Single.Parse(data[7]);
                gyro[2] = Single.Parse(data[8]);
            }
```
A String que chega aqui não é aleatória nem criptografada, ela é a String que resulta de todos os Serial.print() que são feitos no código do Arduino que está na sessão [Captura de Dados do IMU](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#captura-dos-dados-do-imu) acima. Com esta interpretação da String feita, temos todos os dados necessários para controlar o jogo: Tracking dos 4 dedos, indicação de quando os botões de tiro e calibragem são pressionados e os 3 valores enviados pelo giroscópio. Agora é questão de tratar e usar esses dados.

### Animação dos dedos
Para criar a animação da mão eu segui a parte inicial deste [vídeo](https://youtu.be/DxKWq7z4Xao) que mostra a implementação de animação de mão para VR, porém como, assim como é demonstrado no vídeo, o controle da animação da mão pode ser feito por qualquer objeto, pois é apenas uma questão de alterar variáveis do Animator da mão. Usando isso eu utilizei os dados do tracking dos dedos para determinar se a variável de animação deveria ser 0, quando o dedo está esticado, ou 1, quando está dobrado.

### Mira
A mira funciona com uma adaptação dos dados do giroscópio para uma variação 2D da posição da mão in-game.

Quando o jogador está jogando a impressão é de que o jogo está de fato captando os movimentos da sua mão, em especial se estiver com o braço esticado. Porém na realidade o giroscópio não capta variação de movimento, mas sim variação de ângulo. De forma resumida o que eu fiz foi elevar a altura da mão quando o giroscópio é inclinado para cima e o contrário para baixo e a mesma lógica para inclinar para os lados. Fazer essa transformação com translação dentro do jogo é muito mais fácil de lidar do que realmente alterar o ângulo, porque, bom, ângulos são complicados e eu não sou bom com matemática desde o ensino médio.

Dentro do jogo a câmera está posicionada próxima à posição que seria a sua cabeça, o que ajuda ainda mais na ilusão da captura de movimento. E com isso eu uso o sistema de Raycast da Unity para criar uma linha a partir da câmera, passando pela mão e continuando até acertar algo. Esse "algo" é o que vai ser atingido caso um disparo seja efetuado, criando assim a mira a partir do movimento da mão na vida real.

#### Assistência de mira
Em vez de usar a função comum de Raycast eu utilizei o SphereCast, que é uma variação, em vez de simplesmente verificar colisões nessa "linha perfeita" que é gerada ela também verifica por colisões em em raio em volta dessa linha, o jeito fácil de entender é que em vez de apenas verificar uma linha fina, o SphereCast verifica um cilindro e você pode definir o quão "grosso" esse cilindro é.
Com essa função eu consigo criar uma assistência de mira, em que o jogador não tem de mirar perfeitamente no alvo, apenas próximo dele que a mira vai "grudar" no alvo.

### Música
A música de cada fase é o determinante da dificuldade e variedade. O sistema que eu criei spawna alvos em qualquer uma das 4 posições predeterminadas numa frequência referente ao BPM da música. Existem 3 dificuldades(Fácil, Médio, Difícil), o jeito que a dificuldade interage com a frequência de alvos é o seguinte: no modo difícil todo bit da música um alvo é spawnado, no médio a cada 2 bits e no fácil a cada 3. Não é um ótimo sistema para criar fases divertidas como a criação de fases de Beat Saber que permite criar todo o padrão e criar alvos no momento desejado, porém como o foco do projeto era a integração com Arduino e não o jogo em si, resolvi que não tinha sentido investir o tempo necessário para fazer um sistema melhor. Esse sistema de fase possibilita criar várias fases rapidamente que possuem um grau considerável de variação, portanto considerei suficiente para o projeto.

## Problemas
Ao longo desta sessão eu falei sobre o desenvolvimento e a forma final que decidi implementar as diversas mecânicas e integrações necessárias. Porém o que eu deixei de fora foram a maioria dos problemas que ocorreram no meio do caminho, as versões que não funcionaram e coisas que acabaram não chegando no resultado final por um motivo ou outro. Então como é claro que todo projeto, ainda mais quando feito com uma tecnologia nova vem carregado de problemas, e comigo não foi diferente, passei por diversos perrengues e gostaria de falar sobre alguns deles.

### Leitura do IMU
Os problemas com a leitura do acelerômetro e giroscópio começaram bem cedo, já na primeira vez em que testei a captura desses dados.

De início eu tentei usar apenas o acelerômetro para capturar o que eu entendia ser ângulo atual em que o arduino estava inclinado. Porém em vez de obter 3 valores de ângulo, para x,y e z o que eu recebia eram 2 valores que de fato eram ângulos e um terceiro valor que eu não conseguia compreender.

Nesse momento eu já tinha conseguido passar os dados para Unity mas eu estava tendo resultados inesperados, em que apenas algumas posições eram capturadas corretamente enquanto outras não.

Depois de muito teste, e pouca pesquisa porque o meu modelo de Arduino é pouco usado então tem pouca informação, finalmente entendi o que os 3 valores juntos significam: os 2 primeiros são valores de ângulo para x e y, já o terceiro valor puramente indica se o Arduino está de ponta-cabeça ou não - quando a orientação está normal retorna um valor positivo e de ponta-cabeça um valor negativo.

Isso foi bom, porque agora eu tinha um ponto de partida para utilizar os dados, porém também gerou um outro problema, que eu não tinha como contornar. Agora eu tinha como capturar 2 ângulos com precisão, por mais que durante a variação fosse bastante "tremido", mas eu ainda não conseguia retratar corretamente a rotação de mais de um ângulo. Depois de estudar um pouco a matemática da questão eu entendi que sem ter o terceiro ângulo eu jamais poderia reproduzir corretamente a "posição angular" do  Arduino dentro do jogo, isso é por conta de que rotações em 3 dimensões tem resultados diferentes de acordo com a ordem das rotações em cada plano(x, y,z), ou seja inclinar algo pra cima e depois pra direita resulta numa posição diferente de inclinar para direita e depois pra cima.

Eu achei que não teria como contornar o problema, que simplesmente tinha escolhido um modelo de Arduino que não servia para o propósito que eu precisava. A ideia se eu não conseguisse resolver seria adaptar o jogo para que de alguma forma conseguisse fazer a mira com apenas 2 ângulos, isso realmente aconteceu na versão final porém de forma um pouco diferente. Com mais teste e mais pesquisa eu descobri que esse tipo de captura de ângulo geralmente é feita com um filtro que combina a informação do acelerômetro, que é muito preciso para a posição atual porém é bastante instável durante uma alteração, com o giroscópio, que cria um erro cumulativo na posição atual porém é extremamente suave durante uma alteração. Eu tentei implementar um filtro desse tipo mas foi complexo demais para mim e não consegui.

Depois de todos esses problemas e aprendizado eu cheguei em uma versão funcional e que ficou interessante para o jogador. Primeiro, em vez de utilizar os dados do acelerômetro passei a usar os do giroscópio, para que a gameplay ficasse mais fluida sem "jittering". Além disso eu fiz a adaptação que citei na parte da [Mira](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#mira), em vez de rotacionar um objeto dentro da Unity eu mudo a posição da mão in-game em um plano(x,y), então quando o Arduino é inclinado para cima a mão no jogo sobe e contrário para baixo, mesma lógica para os lados. Com isso, quando o braço do player está esticado a impressão é de que os movimentos estão sendo captados.

A última parte deste problema é o erro cumulativo que os dados do giroscópio possuem, rapidamente a sua mira fica desincronizada, para isso então eu recorri a orientação do meu professor, que me deu uma ótima ideia: O jogador vai ter um numero de tiros limitado(como se fosse munição), quando acabar ele deve recarregar. Então nesse momento o jogador deve posicionar sua mão no centro da sua visão e apertar o botão de recarregar. Nesse momento o jogo leva a posição da mão in-game para o meio também, assim re-sincronizando a mira. Não é uma aplicação perfeita, mas devido a situação foi um contorno do problema que resultou numa experiência interessante para o player.

### Conexão sem fio
Um dos motivos de eu optar pelo modelo Nano IoT 33 foi a conexão sem fio nativa presente nele. Porém a versão final da Hand Gun necessita estar conectada direto no computador porque não consegui implementar essa função.

Esse foi um problema causado mais pela minha falta de conhecimento, porque aparentemente eu tinha sim como ter colocado essa função no projeto, porém mesmo com bastante pesquisa e tentativas com diversos métodos não consegui fazer isso funcionar. As duas maiores dificuldades que me atrapalharam em conseguir deixar a Hand Gun sem fio foram o meu modelo que não possui tanta informação sobre o uso e o Ardity que não possui uma maneira direta de conexão sem fio, então a rota que eu teria que seguir para conectar o Arduino sem fio com a Unity seria enviar os dados para o computador, isso imprimir para o Serial Monitor e então a Unity poderia receber os dados.

Esse problema não foi resolvido, foi uma das poucas coisas inicialmente planejadas que não chegou na versão final.

### Partículas
Uma coisa bem menor, mas como fez parte do projeto achei interessante de citar é o pequeno "problema" que eu tive com o sistema de partículas. Se você testar o jogo, mesmo sem conectar um Arduino poderá ver que eu coloquei alguns efeitos, e mesmo que não tenham ficado maravilhosos serviram o propósito de diferencias os 2 tipos de alvo. Quando eu estava mexendo nessa parte eu também quis aplicar um Script de Outline nos alvos para indicar de maneira melhor qual alvo está "travado" na assistência de mira. O que aconteceu é que o Outline conflitou com o sistema de partículas o que deixava todos os efeitos em uma cor solida, a cor do Outline.

Um problema bobo e menos importante, mas que fez parte do aprendizado.

### Estrutura do código
Assim como deixei claro na página inicial desta wiki, os códigos não foram polidos nem comentados e a estrutura de código não foi consertada. O estado atual do projeto é a primeira versão funcional e que entrega o desejado para o jogador, olhando por trás dos panos existem partes de código e até scripts inteiros que não estão sendo utilizados, estruturas de código incoerente - tem dados similares seguindo caminhos diferentes - e outros problemas do tipo. Então não estranhe se você for revisar o funcionamento do jogo e ficar perdido.