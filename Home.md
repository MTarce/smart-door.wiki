# Relatório das atividades

## 1. Utilizando o sensor de luminosidade BH1750

![BH1750_beide_Modelle](https://github.com/user-attachments/assets/8e05980d-c396-4f06-af8e-c63ba1377adf)

[Datasheet - BH1750](https://cdn.awsli.com.br/821/821277/arquivos/Datasheet%20bh1750fvi-e.pdf)

**Descrição:** Sensor digital de luz que mede a intensidade da luz em lux(lx). Possui diferentes modos de operação que afetam o tempo de medição,precisão e consumo de energia. O modo escolhido vai depender do projeto que pode estar visando **rapidez, precisão ou consumo**.

🔧**Modos disponiveis no BH1750**

Modos

| Modo                 | código       | Tempo típico | Resulução       | Corrente típica| Descrição
|------------|---------|--------------|----------    |-----------------|----------------| 
| CONTINUOUS_H_1_MODE  | 0x10         | ~120ms       |       1lx       |    ~0.12 mA    |Alta resolução, leitura contínua
| CONTINUOUS_H_2_MODE  | 0x11         | ~120ms       |      0.5lx      |    ~0.12 mA    |Mais precisa, mas pode ser ruidosa
| CONTINUOUS_L_MODE    | 0x13         | ~16ms        |      4lx        |    ~0.12 mA    |Rápida, menos precisa 
| ONE_TIME_H_1_MODE    | 0x20         | ~120ms       |      1lx        |    ~0.01 mA    |Alta resolução, só uma leitura
| ONE_TIME_H_2_MODE    | 0x21         | ~120ms       |      0.5lx      |    ~0.01 mA    |Uma leitura mais precisa
| ONE_TIME_L_MODE      | 0x23         | ~16ms        |      4lx        |    ~0.01 mA    |Rápida e com baixo consumo

Para o uso desse componente no SIP é necessario utilizar uma biblioteca já existente ou cria-lá em linguagem C. A biblioteca utilizada como base para adptação para o SIP está logo abaixo:

https://github.com/ebrezadev/BH1750FVI-Light-Intensity-Sensor-C-Driver 

Pinos utilizados: 

* SDA --> 06
* SCL --> 07

![WhatsApp Image 2025-07-03 at 15 17 57 (1)](https://github.com/user-attachments/assets/36cc1d5e-d631-41af-bbc3-a0f1f012137f)
![circuit_image](https://github.com/user-attachments/assets/fac0f44e-651b-4d7b-8404-1719a1663cd2)


### 1.1 Programando o BH1750

**Identificando as funções necessarias:**

No arquivo _bh1750fvi.h_ da biblioteca disponibilizada foram utilizadas as seguintes funções para inicializar e fazer a leitura respectivamente.

`void lightSensor_begin(uint8_t address, uint8_t mode_of_operation);`

`uint16_t lightSensor_meter();`

![WhatsApp Image 2025-07-13 at 18 58 47](https://github.com/user-attachments/assets/17d222b3-4216-4f3a-a998-583b35e1048d)



## 2. ReedSwitch (Sensor Magnético MC-38)

![image](https://github.com/user-attachments/assets/40ecc461-e3ac-400d-9f3b-049ae3264cb2)

Pino utilizado: 

* GPIO02


![WhatsApp Image 2025-07-13 at 19 01 34](https://github.com/user-attachments/assets/2343c9e5-ba9a-4989-83cd-ad87163d7b62)


## 3.Configurando e utilizando MQTT 

### 3.1 Organizando as funções:

1) O primeiro passo foi buscar as funções de inicialização da rede NB-IoT para depois configurar o protoloco MQTT. Portanto, o arquivo _HT_MQTT_API.c_ está organizado dessa maneira.

2) Durante os teste de conectividade do MQTT, estava ocorrendo um conflito de verificação de recebimentdo da dados via MQTT. Esse conflito ocorria entre a task _void HT_Yield_Task(void *arg)_ e uma condição de if dentro de _HT_MQTT_Connect()_ 
`if(mqtt_client->ping_outstanding == 0) {
            if ((MQTTStartRECVTask(mqtt_client)) != SUCCESS){
                return 1;
            }
        }`

<img width="850" height="400" alt="teste_sub" src="https://github.com/user-attachments/assets/bd8e4d9c-7ca3-44fe-9653-12b36140f0b2" />

<img width="850" height="400" alt="teste_pub_switch" src="https://github.com/user-attachments/assets/854c0943-3021-4ec9-bec1-81688a6fead5" />


