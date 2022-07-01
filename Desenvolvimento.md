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

Essa versão agora já mais "legível" foi o modelo final que representa a montagem da Hand Gun.

## Aplicação real + Aduino IDE

## Unity

## Problemas