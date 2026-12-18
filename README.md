# LED com Botão

Prática de **IoT** com Arduino: um botão funciona como interruptor eletrônico. Cada clique liga ou desliga um LED.

- **Discente:** Rafael Pellegrini Fodi
- **Docente:** Amanda Paul Dull

![Circuito](image.png)

## Funcionamento

- O Arduino lê o estado do botão no **pino 7**.
- O LED é controlado pelo **pino 10**.
- A cada aperto, o estado do LED é invertido (ligado ↔ desligado).

## Materiais

| Qtd | Componente |
|---|---|
| 1 | Placa Arduino UNO |
| 1 | Cabo USB |
| 1 | Protoboard |
| 1 | Resistor de 200 Ω ou 220 Ω (LED) |
| 1 | Resistor de 10 kΩ (botão) |
| 1 | Botão tipo push button |
| 1 | LED vermelho difuso de 5 mm |
| — | Fios de jumper macho-macho |

## Como rodar

**No Tinkercad (sem hardware):**

1. Abra a simulação: https://www.tinkercad.com/things/4vB5AIgVJZ9-amazing-amberis-turing/
2. Clique em **Iniciar simulação** e aperte o botão do circuito.

**Em um Arduino de verdade:**

1. Monte o circuito como na imagem acima.
2. Abra `amazing_amberis_turing1.ino` na [Arduino IDE](https://www.arduino.cc/en/software).
3. Selecione a placa **Arduino Uno** e a porta USB em *Ferramentas*.
4. Clique em **Carregar**.

## Arquivos

| Arquivo | O que é |
|---|---|
| `amazing_amberis_turing1.ino` | Código do Arduino |
| `image.png` | Imagem do circuito montado |
