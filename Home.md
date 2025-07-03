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

### 1.1 Programando o BH1750


