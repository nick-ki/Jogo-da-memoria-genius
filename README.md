Jogo da memória **Genius** feito com uma **ESP32**.

## Trabalho final da matéria de **Princípios de Eletrônica** (Engenharia de Computação, UFOP).

O jogo foi escrito como se fosse um **circuito digital**: o código usa operações booleanas bit a bit para imitar codificador, decodificador, multiplexador, comparador, somador, flip-flops, registradores, contadores, LFSR, máquina de estados e memória.

## Como o jogo funciona

1. O jogador aperta **Iniciar**.
2. O jogo sorteia uma cor e mostra a sequência (LED + som).
3. O jogador repete a sequência apertando os botões na mesma ordem.
4. A cada rodada certa, a sequência ganha mais uma cor.
5. Se errar, o jogo termina. Se completar o último nível, o jogador vence.

O potenciômetro controla a velocidade com que as cores são mostradas (vale a partir da próxima rodada).

## Materiais

- 1 ESP32 DevKit de 30 pinos
- 2 protoboards de 400 pontos
- 4 LEDs (vermelho, verde, azul e amarelo)
- 5 botões táteis (4 cores + Iniciar)
- 1 buzzer passivo
- 1 potenciômetro de 10 kΩ
- 5 resistores de 220 Ω (4 LEDs + buzzer)
- 14 jumpers macho-fêmea e 6 macho-macho

## Autores

- Heleana Nogueira Damasceno

## Professor auxiliar

-  Igor Dias Neto de Souza

## Instituição

Universidade Federal de Ouro Preto, campus João Monlevade.
João Monlevade, MG, 35931-008, Brasil
