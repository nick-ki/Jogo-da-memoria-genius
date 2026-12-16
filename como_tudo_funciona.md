# Genius com ESP32: matéria aplicada, máquina de estados e código

Trabalho de Princípios de Eletrônica · Engenharia de Computação · UFOP

Versão de 15 níveis, com contadores de 4 bits

## 1. A matéria aplicada no projeto

Com a ESP32, a lógica roda em código. Para que a matéria apareça, cada bloco do código corresponde a um circuito estudado em aula, escrito só com operações booleanas bit a bit: `&` (AND), `|` (OR), `^` (XOR) e `~` (NOT).

### 1.1 Álgebra booleana

As decisões do jogo são **expressões booleanas**, e não cadeias de *if/else*. Por exemplo, o sinal "algum botão foi apertado" é V = B3 + B2 + B1 + B0, e o código das cores (2 bits) sai do codificador de prioridade com as equações mínimas Y1 = B3 + B2 e Y0 = B3 + B2'·B1, as mesmas que saem de um mapa de Karnaugh.

### 1.2 Circuitos combinacionais

- **Codificador de prioridade 4:2:** converte os 4 botões em uma cor de 2 bits (B3 tem a maior prioridade) e gera o sinal V (algum botão apertado).
- **Decodificador 2:4 com enable:** transforma a cor de 2 bits em uma linha ativa, ou seja, o LED da cor certa.
- **Multiplexador 4:1:** escolhe, com 2 bits de seleção, o tom do buzzer de cada cor.
- **Comparadores:** a igualdade de 2 bits (XNOR e AND) confere se a cor apertada é a da memória. A de 4 bits (NOR dos XOR) é usada no fim da sequência e no nível máximo.
- **Somador e subtrator:** somador completo (S = A ⊕ B ⊕ Cin; Cout = A·B + Cin·(A ⊕ B)) em cascata de 4 bits para incrementar o nível e a posição. O subtrator usa o complemento de 2 (A + B' + 1) para calcular quantas cores faltam.

### 1.3 Circuitos sequenciais

- **Flip-flops e latch:** JK nos 3 bits de estado da máquina (Q+ = J·Q' + K'·Q), T na fase aceso/apagado (Q+ = T ⊕ Q), D no detector de borda dos botões (Q+ = D) e latch SR no debounce (Q+ = S + R'·Q).
- **Registradores:** o registrador de 2 bits guarda a cor apertada. O registrador de deslocamento de 8 amostras faz o debounce de cada botão.
- **Contadores:** nível e posição são contadores síncronos de 4 bits (0 a 15). Um contador de 16 bits conta o tempo, em passos de 1 ms.
- **LFSR de 4 bits:** registrador de deslocamento com realimentação XOR (Q3 ⊕ Q2). Percorre 15 estados diferentes antes de repetir e nunca fica preso no 0000. Dois bits da saída viram a cor sorteada. A cor é "congelada" no instante do sorteio, que depende do tempo do jogador.

### 1.4 Memória e conversor A/D

- **Memória:** a sequência de cores fica guardada em um vetor de 16 posições de 2 bits (uma RAM 16×2). Há escrita quando o jogo sorteia uma cor e leitura quando mostra a sequência e quando confere as jogadas.
- **Conversor A/D:** o ADC de 12 bits da ESP32 lê o potenciômetro (0 a 4095). O código transforma o valor no tempo de exibição de cada cor, entre cerca de 150 e 660 ms.

## 2. Máquina de estados do jogo

Modelo de Moore com **8 estados**, codificados em 3 flip-flops:

- **S0 · INÍCIO (000):** o LFSR roda livre e os contadores ficam zerados. Sai quando Iniciar é apertado.
- **S1 · SORTEIA (001):** grava a cor do LFSR na memória e incrementa o nível.
- **S2 · MOSTRA (010):** percorre a memória acendendo LED e som de cada cor. Ao terminar, zera a posição.
- **S3 · ESPERA (011):** aguarda o jogador apertar um botão.
- **S4 · COMPARA (100):** compara a cor apertada com a cor da memória na posição atual.
- **S5 · ACERTO (101):** incrementa a posição. Se chegou ao fim da sequência, volta para S1. Se o nível chegou a 15, vai para S7. Senão volta para S3.
- **S6 · ERRO (110):** pisca os LEDs com som grave e volta para S0.
- **S7 · VITÓRIA (111):** animação de LEDs e volta para S0.

Entradas: Iniciar, V (algum botão), IGUAL (comparador), FIM (posição = nível) e MAX (nível = 15). Saídas: escrita na memória, incremento do nível e da posição, LEDs, som e modo mostrar/jogar.

## 3. Explicação do código

O programa está no arquivo `genius_esp32_15niveis.ino` (Arduino IDE, placa ESP32 Dev Module). É C++ do Arduino, escrito como um **circuito digital**: quase tudo é guardado e calculado em bits.

### 3.1 Binário e operadores bit a bit

Um `uint8_t` é um número de 8 bits. O prefixo `0b` diz ao C++ que o valor está escrito em binário: `0b1001` é o número 9. Os operadores bit a bit são as portas lógicas da aula, aplicadas a cada bit ao mesmo tempo:

- `&` é a porta AND: `0b1100 & 0b1010 = 0b1000`.
- `|` é a porta OR: `0b1100 | 0b1010 = 0b1110`.
- `^` é a porta XOR: `0b1100 ^ 0b1010 = 0b0110`.
- `~` é a porta NOT: inverte cada bit.
- `<<` e `>>` deslocam os bits para a esquerda ou para a direita.

Dois usos que aparecem em todo o código: a **máscara** (`x & 0b1111` mantém só 4 bits de `x`) e a **leitura de um bit** (`bitv(x, i)` desloca o bit `i` para a posição 0 e corta o resto).

### 3.2 O que é guardado em binário

- **Cores, 2 bits:** `00` vermelho, `01` verde, `10` azul, `11` amarelo.
- **Estado da máquina, 3 bits:** de `0b000` (INÍCIO) a `0b111` (VITÓRIA), guardados em 3 flip-flops JK.
- **Nível e posição, 4 bits:** contadores de `0b0000` a `0b1111` (0 a 15).
- **Memória `mem[16]`:** 16 posições, cada uma com uma cor de 2 bits.
- **LEDs, 4 bits:** `0b0100` acende só o LED azul.
- **LFSR, 4 bits:** o registrador que sorteia as cores.

### 3.3 O ciclo do circuito

A cada 1 ms, a função `tick()` faz sempre a mesma sequência, como um circuito síncrono:

1. Lê as entradas (botões, com debounce) e passa pelo codificador.
2. Calcula os sinais combinacionais (comparadores, subtrator, fim do tempo).
3. Calcula o próximo estado.
4. Calcula os próximos valores dos registradores (nível, posição, cor, timer).
5. Atualiza todos os registradores ao mesmo tempo, como na borda de subida do clock.
6. Atualiza as saídas: LEDs (decodificador) e buzzer (MUX).

A função `loop()` chama o `tick()` uma vez por milissegundo.

### 3.4 O contador de 4 bits e o fim do jogo

O contador de nível conta em binário: `0000, 0001, 0010, 0011, ..., 1110, 1111`. Depois de `1111` (15) ele voltaria a `0000`. O jogo evita isso porque, ao chegar a 15, o comparador manda a máquina de estados para VITÓRIA.

O subtrator `nível − posição` diz quantas cores faltam. Quando dá 1, a posição atual é a última da sequência.

### 3.5 O LFSR passo a passo

Partindo da semente `1001`, a cada tick o novo valor é `(l << 1) | (Q3 ^ Q2)`, mantendo só 4 bits:

- `1001` → Q3=1, Q2=0, XOR=1 → `0011`
- `0011` → XOR=0 → `0110`
- `0110` → XOR=1 → `1101`
- `1101` → XOR=0 → `1010`
- `1010` → XOR=1 → `0101`

A sequência passa por 15 valores diferentes e volta ao início, sem nunca chegar a `0000`. A cor sorteada é `lfsr & 0b11`: por exemplo, `0011` dá `11`, que é amarelo.

### 3.6 Exemplo de partida

1. **INÍCIO:** o LFSR roda e os contadores ficam em 0. O jogador aperta Iniciar.
2. **SORTEIA:** a cor atual do LFSR vai para `mem[0]` e o nível vira 1.
3. **MOSTRA:** lê `mem[0]`, o decodificador acende o LED e o MUX escolhe o tom.
4. **ESPERA, COMPARA, ACERTO:** o botão apertado passa pelo codificador e é comparado com `mem[posição]`. Se for igual, a posição sobe.
5. Ao completar a sequência, volta ao SORTEIA com o nível 2, e assim até o nível 15. Se errar, vai para ERRO e depois volta ao INÍCIO.
