# Medidor Visual de Condutividade e Resistência – BitDogLab

## 📌 Descrição do Projeto

Este projeto utiliza a placa **BitDogLab** para medir de forma qualitativa a **condutividade e a resistência elétrica** de diferentes materiais (incluindo metais, grafite, líquidos e o próprio corpo humano) por meio de garras jacaré.

O sistema realiza leituras analógicas contínuas pelo pino **GPIO 28 (`ANA-IN`)**, calcula a média de 10 amostras para estabilizar o sinal e aciona progressivamente os 25 LEDs da **matriz NeoPixel 5×5** de acordo com 24 limiares predefinidos: quanto menor a resistência do material testado, maior a tensão lida e mais LEDs se acendem.

## 🛠️ Hardware utilizado

- BitDogLab (com matriz de LEDs NeoPixel 5×5 integrada)
- Cabos com garras jacaré
- Materiais variados para teste (metais, grafite, água pura/salgada, frutas, corpo humano etc.)
- *(Opcional)* Resistor de *pull-down* (10 kΩ a 100 kΩ) entre `GP28` e `GND`, caso não seja utilizado o *pull-down* interno via software

## 🔌 Ligações

| Componente / Terminal | Pino BitDogLab |
|---|---|
| Garra jacaré 1 (Alimentação do teste) | 3V3 |
| Garra jacaré 2 (Leitura analógica) | GPIO 28 (`ANA-IN`) |
| Referência *(opcional / pull-down)* | GND (ou `AGND`) |
| Matriz de LEDs NeoPixel (5×5) | GPIO 7 (ligação interna na placa) |

**Atenção:**
- Utilize apenas o pino **3V3** (nunca conecte as garras ao pino **5V**), pois o ADC do RP2040 opera em nível máximo de 3,3 V.
- Na BitDogLab, o **GPIO 28** é compartilhado com o microfone de eletreto integrado através do *solder jumper* **JP1**. Para evitar interferência da tensão de repouso do microfone (~1,65 V) na leitura das garras jacaré, certifique-se de que o **JP1** esteja configurado para isolar o microfone e direcionar o `GP28` ao terminal `ANA-IN`.

## 💻 Software e bibliotecas

O projeto foi desenvolvido em **MicroPython**, utilizando bibliotecas nativas:

- `machine` (`ADC`, `Pin`): leitura analógica de 16 bits e configuração dos pinos GPIO.
- `time`: temporização entre amostras (`time.sleep`).
- `neopixel`: controle da matriz endereçável de 25 LEDs RGB.

- Interpretador: [Thonny IDE](https://thonny.org/)

## ⚙️ Funcionamento

O programa executa continuamente as seguintes etapas:

1. Inicializa a matriz de 25 LEDs NeoPixel no **GPIO 7** e a entrada analógica `ADC(28)` no **GPIO 28**.
2. Realiza **10 leituras consecutivas** (`adc.read_u16()`) com intervalo de `0,01 s` (10 ms) entre elas.
3. Calcula a média aritmética das 10 amostras para suavizar ruídos elétricos:

   $$\text{média} = \frac{\sum_{j=0}^{9} \text{valor}_j}{10}$$

4. Exibe o valor médio no terminal serial (REPL) para acompanhamento numérico.
5. Compara a média obtida com 24 limiares crescentes (`Thd1 = 800` até `Thd24 = 65000`).
6. Atualiza a matriz 5×5 acendendo de **1 a 25 LEDs** na cor vermelha `(10, 0, 0)` coluna por coluna, funcionando como uma barra de intensidade proporcional à condutividade do material.

### Leitura em aberto e calibração

Com as garras jacaré abertas (sem resistor de *pull-down* físico), o pino pode captar ruído elétrico ambiente ou apresentar um pequeno *offset* de repouso. Caso necessário, é possível ativar o resistor de *pull-down* interno logo após inicializar o ADC:

```python
adc = ADC(28)
Pin(28, Pin.IN, Pin.PULL_DOWN)
```

## 📂 Estrutura do projeto

```
MetalDogLab/
│
├── README.md
└── main.py
```

- `main.py`: código principal de aquisição analógica, cálculo da média e acionamento da matriz NeoPixel.
- `README.md`: documentação do projeto.

## 🚀 Como executar

1. Conecte as garras jacaré aos terminais **3V3** e **GP28 (`ANA-IN`)** da BitDogLab.
2. Abra o arquivo `main.py` no **Thonny IDE** e salve/transfira para a placa.
3. Execute o programa e acompanhe os valores impressos no Shell do Thonny.
4. Encoste as duas garras em diferentes objetos, líquidos ou entre as mãos para observar a resposta na matriz de LEDs 5×5.

## 🎯 Objetivo educacional

O projeto permite explorar conceitos de **Física/Ciências** e **Sistemas Embarcados**, incluindo:

- Condutividade e resistência elétrica em diferentes materiais (condutores, isolantes e corpo humano).
- Conversão Analógico-Digital (ADC de 16 bits: escala de `0` a `65535` para `0` a `3,3 V`).
- Amostragem e filtragem de sinal por média simples.
- Estruturas condicionais baseadas em limiares (*thresholds*).
- Controle de LEDs RGB endereçáveis (NeoPixel) em matriz.

---

**Plataforma:** BitDogLab  
**Linguagem:** MicroPython  
**Entrada:** ADC (`GPIO 28` / `ANA-IN`)  
**Saída:** Matriz NeoPixel 5×5 (`GPIO 7`)

## 🎓 Sugestão de modelo de aplicação

Para replicar a oficina em sala de aula, um modelo sugerido de oficina que pode ser utilizado consiste nos seguintes passos:

1. **Preparação e organização dos grupos:** separe uma BitDogLab previamente configurada e dois cabos com pontas jacaré para cada grupo de até **5 alunos**, além de uma seleção de materiais variados para teste.
2. **Explicação inicial:** apresente brevemente os conceitos de **resistência** e **condutividade elétrica**, diferenciando materiais condutores e isolantes.
3. **Demonstração do dispositivo:** mostre o medidor em funcionamento na BitDogLab, explicando como a matriz de LEDs responde de acordo com a facilidade com que a corrente elétrica atravessa o material.
4. **Experimentação prática:** deixe os alunos testarem livremente diferentes materiais (como metais, grafite, água, frutas e o próprio corpo humano) e observarem as variações no número de LEDs acesos.
5. **Quiz de fixação:** finalize a oficina aplicando um pequeno quiz para revisar e consolidar os conceitos observados durante os testes.
