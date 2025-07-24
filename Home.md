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


### 1.1 Programando o BH1750

**Identificando as funções necessarias:**

No arquivo `bh1750fvi.h` da biblioteca disponibilizada somente foi ajustado a _struct_ para tempos dos modos pois estava escrita na linguagem C++ e ficou reescrita dessa forma abaixo: 

```c
struct delay_time
{
  uint16_t continuous_h_1;
  uint16_t continuous_h_2;
  uint16_t continuous_l;
  uint16_t one_time_h_1;
  uint16_t one_time_h_2;
  uint16_t one_time_l;
};

struct delay_time delay_time = {
    .continuous_h_1 = CONTINUOUS_H_1_DELAY_DEFAULT,
    .continuous_h_2 = CONTINUOUS_H_2_DELAY_DEFAULT,
    .continuous_l = CONTINUOUS_L_DELAY_DEFAULT,
    .one_time_h_1 = ONE_TIME_H_1_DELAY_DEFAULT,
    .one_time_h_2 = ONE_TIME_H_2_DELAY_DEFAULT,
    .one_time_l = ONE_TIME_L_DELAY_DEFAULT};
```
No arquivo `bh1750fvi_low_level.c` foi implementado usando as funções fornecidas do SDK para transmissão, leitura e inicialização do i2c.

```c
static void HT_I2C_MasterReceiveCallback(uint32_t event);

/*transmits one byte of command to bh1750fvi. in case of bh1750 sensor, there's no internal register map. each 'write' to i2c is a 'command'*/
void light_i2c_write_single(uint8_t device_address, uint8_t command)
{
    HAL_I2C_MasterTransmit_IT(&hi2c0, device_address, &command, 1);
}

/*function to read two bytes of measured illuminance from bh1750fvi. note: there's no register address, just request two bytes of data from bh1750 (slave)*/
void light_i2c_read(uint8_t device_address, uint8_t *data_array)
{
    HAL_I2C_MasterReceive_IT(&hi2c0,device_address,data_array,2);
}

/*==============================================
Funções e variaveis para o init do i2c
================================================*/
static volatile uint8_t i2c_tx_callback = 0;
static volatile uint8_t i2c_rx_callback = 0;

static void HT_I2C_MasterReceiveCallback(uint32_t event) {

    if(event & ARM_I2C_EVENT_TX_DONE) {
        i2c_tx_callback = 1;
    } else if(event & ARM_I2C_EVENT_RX_DONE) {
        i2c_rx_callback = 1;
    }
}


void bh1750_I2C_init()
{
    HAL_I2C_InitClock(HT_I2C0);

    HAL_I2C_Initialize(HT_I2C_MasterReceiveCallback, &hi2c0);
    HAL_I2C_PowerControl(ARM_POWER_FULL, &hi2c0);
    
    HAL_I2C_Control(ARM_I2C_BUS_SPEED, ARM_I2C_BUS_SPEED_STANDARD, &hi2c0);
    HAL_I2C_Control(ARM_I2C_BUS_CLEAR, 1, &hi2c0);
}



/*function for delay in milliseconds*/
void delay_function(uint32_t delay_milliseconds)
{
    vTaskDelay(pdMS_TO_TICKS(delay_milliseconds));
}
```
Abaixo tem-se a primeira leitura usando o sensor: 
![WhatsApp Image 2025-07-13 at 18 58 47](https://github.com/user-attachments/assets/17d222b3-4216-4f3a-a998-583b35e1048d)



## 2. ReedSwitch (Sensor Magnético MC-38)

![image](https://github.com/user-attachments/assets/40ecc461-e3ac-400d-9f3b-049ae3264cb2)

[Datasheet - MC-38](https://blogmasterwalkershop.com.br/arquivos/datasheet/Datasheet%20MC-38.pdf)

O sensor magnético MC-38 é um componente eletrônico utilizado em sistemas de alarme para detectar a abertura ou fechamento de portas e janelas. Ele consiste em duas partes: um interruptor reed (que funciona como sensor) e um ímã. Quando o ímã se aproxima do interruptor, ele fecha o circuito, indicando que a porta ou janela está fechada. Quando o ímã se afasta, o circuito se abre, indicando que a porta ou janela foi aberta. 

Pino utilizado: 

* GPIO02


![WhatsApp Image 2025-07-13 at 19 01 34](https://github.com/user-attachments/assets/2343c9e5-ba9a-4989-83cd-ad87163d7b62)

### 2.1 Programando o Reed-Switch

Como o sensor é somente entrada digital fica mais simples de implementar, pois é somente preciso configurar o pino e elaborar as lógicas para uso como mostrado abaixo: 

```c
#define SAMPLES 32000

// GPIO02 - ReedSwitch
#define REED_SWITCH_INSTANCE 0               /**</ REED_SWITCH pin instance. */
#define REED_SWITCH_PIN 2                    /**</ REED_SWITCH pin number. */
#define REED_SWITCH_PAD_ID 13                /**</ REED_SWITCH Pad ID. */
#define REED_SWITCH_PAD_ALT_FUNC PAD_MuxAlt0 /**</ Button pin alternate function. */

void ReedSwitchInit(void)
{
    GPIO_InitType GPIO_InitStruct = {0};
    GPIO_InitStruct.af = REED_SWITCH_PAD_ALT_FUNC;
    GPIO_InitStruct.pad_id = REED_SWITCH_PAD_ID;
    GPIO_InitStruct.gpio_pin = REED_SWITCH_PIN;
    GPIO_InitStruct.pin_direction = GPIO_DirectionInput;
    GPIO_InitStruct.instance = REED_SWITCH_INSTANCE;

    HT_GPIO_Init(&GPIO_InitStruct);
}

ReadState ReedSwitchGetState(void)
{
    uint32_t filter = 0;
    for (int i = 0; i < SAMPLES; i++)
    {
        filter += HT_GPIO_PinRead(REED_SWITCH_INSTANCE, REED_SWITCH_PIN);
    }
    filter /= SAMPLES;
    if (filter == 1)
    {
        return kOpen;
    }
    return kClose;
}

uint8_t ChangeState(void)
{
    static uint8_t estadoAnterior = 0;
    uint8_t estadoAtual = ReedSwitchGetState();

    if (estadoAtual != estadoAnterior)
    {
        if (estadoAnterior == 1 && estadoAtual == 0)
        {
            HT_MQTT_Publish(&mqttClient, topic_door,(uint8_t*)"OPEN", strlen("OPEN"), QOS0, 0, 0, 0);
            printf("OPEN\n");
        }
        else if (estadoAnterior == 0 && estadoAtual == 1)
        {
            HT_MQTT_Publish(&mqttClient, topic_door,(uint8_t*)"CLOSE", strlen("CLOSE"), QOS0, 0, 0, 0);
            printf("CLOSE\n");
        }
        estadoAnterior = estadoAtual;
    }
    vTaskDelay(pdMS_TO_TICKS(500));
    return estadoAtual;
}
```
- Acima temos uma lógica para debounce e outra para detectar mudança de estado.

Aqui tem-se a leitura de exemplo de uso do Reed Switch:
<img width="954" height="506" alt="image" src="https://github.com/user-attachments/assets/c56190f1-e9f0-49f5-8044-a7ccdd22eef3" />


## 3. Modulo Buzzer Low Level Trigger

<img width="360" height="473.5" alt="image" src="https://github.com/user-attachments/assets/2d782eac-0847-45cb-80f7-ee0701588585" />

[Datasheet - Module Buzzer](https://www.handsontec.com/dataspecs/module/active%20buzzer%20module.pdf)

**Descrição:** Ele ativa (emite som) quando a entrada está em nível baixo (LOW / 0V) e desativa (fica silencioso) quando a entrada está em nível alto (HIGH / 3.3V ou 5V dependendo da alimentação).

Pinos utilizados: GPIO 10

### 3.1 Programando o Modulo Buzzer Low Level Trigger

O primeiro obstaculo para se usar esse componente foi a necessidade de usar PWM, porém foi superado com compartilhamento de um código base para comunicação de infra-vermelho por dos colegas do curso. Com essa base foi possivel entender e adptar o uso para o modulo que tem um buzzer passivo. 

No arquivo `ModuleBuzzerLLT.c` tem-se a configurações de pino e inicializão do PWM: 

```c
// GPIO04- Module_Buzzer_low_level_Triger
#define BUZZER_INSTANCE 0               /**</ BUZZER pin instance. */
#define BUZZER_PIN 10                   /**</ BUZZER pin number. */
#define BUZZER_PAD_ID 25                /**</ BUZZER Pad ID. */
#define BUZZER_PAD_ALT_FUNC PAD_MuxAlt5 /**</ BUZZER pin alternate function. */

#define PWM_CLOCK_ID (GPR_TIMER0FuncClk)        // PWM clock id for clock configuration
#define PWM_CLOCK_SOURCE (GPR_TIMER0ClkSel_26M) // PWM clock source select
#define DUTY_CYCLE_PERCENT (50)                 // PWM initial duty cycle percent

void BuzzerInit(void)
{
    // Configurações de pino
    GPIO_InitType GPIO_InitStruct = {0};
    GPIO_InitStruct.af = BUZZER_PAD_ALT_FUNC; // PWM
    GPIO_InitStruct.pad_id = BUZZER_PAD_ID;
    GPIO_InitStruct.gpio_pin = BUZZER_PIN;
    GPIO_InitStruct.init_output = 1;
    GPIO_InitStruct.pin_direction = GPIO_DirectionOutput;
    GPIO_InitStruct.instance = BUZZER_INSTANCE;

    HT_GPIO_Init(&GPIO_InitStruct);
}

void PWM_Init(void)
{
    // Clock do PWM
    CLOCK_SetClockSrc(PWM_CLOCK_ID, PWM_CLOCK_SOURCE); 
    CLOCK_SetClockDiv(PWM_CLOCK_ID, 1);

    TIMER_DriverInit();
}
```

Observação: 
Em `GPIO_InitStruct.init_output = 1;` é inicializado em nível alto devido o módulo ser ativo em 0.

Na task do buzzer no main as configurações de tom do buzzer foram escolhidas a gosto. A ideia foi gerar um ding dong tradicional, assim configurando as frequências em tons diferentes como apresentado abaixo: 

```c
if (buzzer_enabled == 1)
        {
            if (buzzer_enabled == 1)
            {
                timer_pwm_config_t pwmConfig;

                // DING - som mais agudo
                pwmConfig.pwmFreq_HZ = 440;
                pwmConfig.srcClock_HZ = GPR_GetClockFreq(GPR_TIMER0FuncClk);
                pwmConfig.dutyCyclePercent = 20;
                TIMER_SetupPwm(TIMER_INSTANCE, &pwmConfig);

                TIMER_Start(TIMER_INSTANCE);
                vTaskDelay(pdMS_TO_TICKS(250));
                TIMER_Stop(TIMER_INSTANCE);

                vTaskDelay(pdMS_TO_TICKS(100));

                // DONG - som mais grave
                pwmConfig.pwmFreq_HZ = 349;
                pwmConfig.srcClock_HZ = GPR_GetClockFreq(GPR_TIMER0FuncClk);
                pwmConfig.dutyCyclePercent = 20;
                TIMER_SetupPwm(TIMER_INSTANCE, &pwmConfig);

                TIMER_Start(TIMER_INSTANCE);
                vTaskDelay(pdMS_TO_TICKS(400));
                TIMER_Stop(TIMER_INSTANCE);

                vTaskDelay(pdMS_TO_TICKS(2000));
            }
``` 

## 4. Configurando e utilizando MQTT 

### 4.1 Organizando as funções:

1) O primeiro passo foi buscar as funções de inicialização da rede NB-IoT para depois configurar o protoloco MQTT. Portanto, o arquivo `HT_MQTT_API.c` está organizado dessa maneira.

2) Durante os teste de conectividade do MQTT, estava ocorrendo um conflito de verificação de recebimentdo da dados via MQTT. Esse conflito ocorria entre a task `void HT_Yield_Task(void *arg)` e uma condição de if dentro de `HT_MQTT_Connect()`. A função foi removida para resolver o problema. 

```c
if(mqtt_client->ping_outstanding == 0) {
    if ((MQTTStartRECVTask(mqtt_client)) != SUCCESS){
        return 1;
    }
}
```
3) Durante os testes de publishe e subscribe a conexão com o MQTT era encerrada em um tempo de 60s, inicialmente porém não existia reconexão automatica. A solução foi implementar dentro da função `static void HT_YieldThread(void *arg)` um lógica para manter ativo o MQTT. 
```c
void HT_Yield_Task(void *arg) {
    while (1) {
        int rc = MQTTYield(&mqttClient, 100); // 100ms para evitar uso excessivo da CPU

        if (rc != 0) {
            printf("MQTT Disconnected,Trying to reconnect...\n");
            // Tentar reconectar indefinidamente
             if (HT_FSM_MQTTConnect() == HT_NOT_CONNECTED) {
                vTaskDelay(pdMS_TO_TICKS(3000)); // espera 3s antes de tentar de novo
                printf("Retrying MQTT connection...\n");
            }

            HT_FSM_Topic_Subscribe(); // Reinscreve após reconectar
            printf("MQTT Reconnected!\n");
        }

        vTaskDelay(pdMS_TO_TICKS(100)); // um pequeno delay para não travar CPU
    }
}
```

4) Como o existe um TIME_OUT necessário dentro da função `HT_MQTT_Connect()` para conexão do broker, e esse tempo é inicialmente 60s, foi modificado esse valor para 5min (300000ms) dentro do arquivo `HT_MQTT_Api.h`. Portanto a cada 5 minutos a conexão com o MQTT é restabelecida.

```c
#define MQTT_GENERAL_TIMEOUT 300000

/* Defines  ------------------------------------------------------------------*/
#define HT_MQTT_KEEP_ALIVE_INTERVAL 240                   /**</ Keep alive interval in ms. */
#define HT_MQTT_VERSION 4                                 /**</ MQTT protocol version. */

#if MQTT_TLS_ENABLE == 1
#define HT_MQTT_PORT   8883                               /**</ MQTT TCP TLS port. */
#else
#define HT_MQTT_PORT   1883                               /**</ MQTT TCP port. */
#endif

#define HT_MQTT_SEND_TIMEOUT      300000                  /**</ MQTT TX timeout. */
#define HT_MQTT_RECEIVE_TIMEOUT   300000                  /**</ MQTT RX timeout. */
#define HT_MQTT_BUFFER_SIZE 1024                          /**</ Maximum MQTT buffer size. */
#define HT_SUBSCRIBE_BUFF_SIZE  6                         /**</ Maximum buffer size to received from MQTT subscribe. */
```

A utilização da função de _publish_ via MQTT aparece nos códigos mostrados assim nos componentes utilizados. Porém, a função de _subscribe_ que foi utilizada para receber fags de "ON" e "OFF" foi configurada dentro de `HT_MQTT_Api` dessa forma: 

```c
static void HT_FSM_Topic_Subscribe(void) {
    
    HT_MQTT_Subscribe(&mqttClient, topic_buzzer, QOS0);
    printf("Subscribe Done!\n");
}

void HT_MQTT_Subscribe(MQTTClient *mqtt_client, char *topic, enum QoS qos) {
    MQTTSubscribe(mqtt_client, (const char *)topic, qos, HT_MQTT_SubscribeCallback);
}

void HT_MQTT_SubscribeCallback(MessageData *msg) {
    printf("Subscribe recebido: %s\n", msg->message->payload);

    subscribe_callback = 1;
    HT_FSM_SetSubscribeBuff(msg);

    // 1º Verificar se é o tópico
    // 2º Verificar se a mensagem recebida é ON
    if (strncmp((char *)msg->topicName->lenstring.data, topic_buzzer, msg->topicName->lenstring.len) == 0) {

        if (strncmp((char *)msg->message->payload, "ON", msg->message->payloadlen) == 0) {
            comando = 1;
            xQueueSend(buzzerQueue, &comando, 0);
        } else if (strncmp((char *)msg->message->payload, "OFF", msg->message->payloadlen) == 0) {
            comando = 0;
            xQueueSend(buzzerQueue, &comando, 0);
        }
    }
    memset(msg->message->payload, 0, msg->message->payloadlen);
}


void HT_FSM_SetSubscribeBuff(MessageData *msg) {
    memset(subscribed_payload, 0, HT_SUBSCRIBE_BUFF_SIZE);
    memset(subscribed_topic, 0, strlen((char *)subscribed_topic));
    memcpy(subscribed_payload, msg->message->payload, msg->message->payloadlen);
    memcpy(subscribed_topic, msg->topicName->lenstring.data, msg->topicName->lenstring.len);
}
```

Aqui é mostrado um dos primeiros testes para subscrever no tópico especificado:
<img width="850" height="400" alt="teste_sub" src="https://github.com/user-attachments/assets/bd8e4d9c-7ca3-44fe-9653-12b36140f0b2" />

Teste de publicação do sensor de abertura de porta: 
<img width="850" height="400" alt="teste_pub_switch" src="https://github.com/user-attachments/assets/854c0943-3021-4ec9-bec1-81688a6fead5" />

## 5. Teste final do protótipo

Circuito completo com todos os componentes:
![CKT_FULL](https://github.com/user-attachments/assets/5b1ead44-a72e-4691-bb05-fb58cd45ad75)


Teste de publicação e subscribe dos acionamentos:   
<img width="1009" height="709" alt="teste_final" src="https://github.com/user-attachments/assets/269fc2a2-8098-4ccd-8e37-00155484154d" />


## 6. Dificuldades encontradas: 

1. Nas funções de de transmissão e leitura por polling do i2c. Não consegui usa-lás para implementação do sensor BH1750 porém, depois de várias tentativas optei usar por ISR, que veio a funcionar perfeitamente.
2. O entedimento das funções do uso do PWM por serem abstratas sem a visualização do sinal gerado. 
3. A estrutura da conexão do MQTT, desde das configurações de rede antes de acionar o mqtt.
4. A organização de funções em cada módulo separado, pois ainda não tenho tanta experiência em construções de projetos modulados.
5. As demais dificuldades foram apresentadas durante os tópicos anteriores.