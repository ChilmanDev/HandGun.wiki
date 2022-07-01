Depois de conseguir pensar em um projeto interessante e fazer a pesquisa necessária para comprovar, até um certo nível pelo menos, que é um projeto viável eu pude começar o desenvolvimento de fato do hardware e software necessários para alcançar o resultado esperado que foi definido pelo conceito e gameplay.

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

![IMG_2235](https://user-images.githubusercontent.com/64097254/176819014-44d92b69-73bf-446f-9dce-db66a0a80aa9.png)

Tanto essas experimentações como o resto do desenvolvimento da Hand Gun foi feito utilizando, além do Arduino, uma breadboard e itens de um kit iniciante de Arduino(componentes como jumpers, resístores de frequências variadas, botões, LEDs).

Em seguida testei pela primeira vez o sistema de tracking dos dedos com uma versão muito similar a que mostrei no planejamento:

![ApplicationFrameHost_vIEYVYlb3W](https://user-images.githubusercontent.com/64097254/176820433-e08ea323-5948-4291-b8ab-3869f658fa6e.jpg)

A imagem é apenas para referência pois não tenho recordação do sistema que montei de fato para fazer o teste. A maior diferença em relação ao mostrado acima é que em vez de depender de um polo negativo/terra para cada um dos 4 dedos, passei a usar o mesmo para todos. A forma que fiz foi encapar a parte externa de uma pequena caixa com papel alumínio e fazer um cabo entrar em contato com o papel e levar até o terra do Arduino, assim é possível usar apenas uma grande área de contato como terra de vários dedos.

Em seguida complementei esta versão que possuía apenas o tracking dos dedos com dois botões que seriam utilizados para atirar e re-calibrar no futuro. Junto disso fiz a implementação do motor de vibração e do LED para que ativem juntos quando o botão de tiro é pressionado.

Agora mesmo tendo implementado apenas algumas funções as únicas coisas que faltam do lado do Arduino são a conexão WiFi, que não é essencial para o funcionamento, e a captura dos dados do IMU(acelerômetro e giroscópio).

### Captura dos dados do IMU
Primeiramente, para utilizar os dados do IMU é necessário baixar e incluir a biblioteca [Arduino_LSM6DS3](https://www.arduino.cc/reference/en/libraries/arduino_lsm6ds3/). Importante citar que essa é a biblioteca necessária no caso do modelo de Arduino que eu utilizei neste projeto, Nano IoT 33, se você estiver usando outro modelo com IMU nativo ou estiver usando um módulo de acelerômetro e giroscópio independente a biblioteca necessária vai ser diferente.

Depois de diversos testes na tentativa de compreender o comportamento do IMU de acordo com os dados que ele estava registrando, acabei me encontrando em uma situação problemática devido às limitações do modelo que eu escolhi. Para detalhes sobre os problemas e soluções acompanhe a sessão de [Problemas](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#problemas) no fim da página.

Depois de compreender essas limitações e encontrar uma forma de contornar os problemas eu acabei chegando no formato final, em que eu uso apenas os dados do giroscópio - que indica a variação de ângulo - para capturar o movimento da mão, vai ficar mais detalhado na sessão da [Unity](https://github.com/ChilmanDev/HandGun/wiki/Desenvolvimento#unity) em seguida.

Por fim esta é a versão final do código que o Arduino utiliza:
_muita coisa está comentada porque não tive tempo de limpar assim como indiquei no início da wiki_ 

## Unity

## Problemas