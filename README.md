# Agbaixo

Controlador MIDI do [Bongarbit](https://www.instagram.com/bongarbit/), feito com uma cabaça e 16 botões e inspirado na sanfona de oito baixos. Precisa de um computador para soar.

![O Agbaixo no tronco de uma árvore](docs/fotos/agbaixo-na-arvore.jpg)
*O Agbaixo no tronco de uma árvore do Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda (foto de João Tragtenberg, 20/08/2024)*

![Ninho Brown e Netinho](docs/fotos/ninho-brown-e-netinho-praca-do-arsenal.jpg)
*Ninho Brown Xambá e Netinho da Xambá com o Agbaixo e os Botões Falantes, na Praça do Arsenal, no Recife (foto de Miguel Mendes, 28/01/2024)*

![O Agbaixo, de frente e de lado](docs/fotos/agbaixo-frente-e-lado.jpg)
*O Agbaixo de frente e de lado (fotos de Tarta de Melo, 09/11/2024)*

Nasceu na oficina de 2023, em Olinda. Dele veio o [Agbau](https://github.com/bongarbit-org/agbau), que toca sem computador.

## Como funciona

```
16 botões (matriz 4×4) + repetição ──► Arduino Pro Micro ── MIDI por USB ──► computador (Ableton Live) ──► som
```

## Como tocar

O instrumento fica preso ao peito, com 8 baixos de um lado e 8 sons de percussão do outro.

- **Modo nota:** cada botão toca uma nota MIDI, no canal 9, enquanto está apertado. Os baixos são as notas 60 a 67, e a
  percussão, de 68 a 75. A intensidade é fixa (velocity 100).
- **Modo repetição:** dois toques no botão de repetição marcam o andamento. O botão de percussão apertado passa a se repetir, e
  o último botão de baixo escolhe a divisão do compasso: 2, 3, 4, 6, 8, 12, 16 ou 32. Segure o botão por mais de 1 segundo para voltar ao modo nota.
- **Looper:** o 1º toque grava, o 2º para de gravar e toca, o 3º grava por cima, o 4º para de gravar por cima. Segurar por mais
  de 1 segundo apaga. São até três camadas, de 64 mensagens cada.

Para usar o looper, ligue um pedal ou botão ao pino A3.

## Materiais

| Item | Quantidade | Observação |
|---|---|---|
| Cabaça cortada ao meio | 1 | 34 cm de altura, 25,7 cm de largura e 13 cm de profundidade |
| Tampo de compensado | 1 | preso por suportes de madeira |
| EVA | 1 folha | reveste a parte de trás |
| Botão de arcade, padrão Sanwa | 16 | baixos e percussão |
| Botão com LED | 1 | repetição |
| Arduino Pro Micro (ATmega32U4, 5 V, 16 MHz) | 1 | |
| Placa de ilha, diodos e resistores | 1 | ver o layout abaixo |
| Computador com Ableton Live | 1 | |

## Eletrônica

A placa oficial é a **placa de ilha**, soldada à mão. O layout abre no [DIY Layout Creator](https://github.com/bancika/diy-layout-creator):
[arquivo .diy](Circuito/placa-de-ilha/agbaixo.diy)

![Layout da placa de ilha](Circuito/placa-de-ilha/agbaixo.png)

Os resistores R2, R3, R4 e R5 foram trocados por jumpers, porque a biblioteca usa os resistores internos do Arduino. O espaço
do encoder nunca foi usado.

| Pino do Pro Micro | Ligação |
|---|---|
| D6 a D9 | linhas da matriz 4×4 |
| D2 a D5 | colunas da matriz 4×4 |
| D15 | botão de repetição, para o GND (pull-up interno) |
| A1 | LED da repetição, com resistor de 220 Ω |
| A2 | LED do loop, com resistor de 220 Ω |
| A3 | botão ou pedal do loop, para o GND (pull-up interno) |

![Circuito de controle](docs/desenhos/circuito-de-controle.png)

O tracejado mostra o que foi testado e deixado de lado, ou previsto e não feito.

## Experimento guardado aqui

A pasta [`Arduino/PaperPad`](Arduino/PaperPad) tem o código e os dados de um teste com um botão de papel condutivo, sensível à força do toque.
Ele não está nos instrumentos, que usam botões de arcade.

## Propostas de fabricação digital

O ramo [`propostas-de-fabricação-digital`](../../tree/propostas-de-fabrica%C3%A7%C3%A3o-digital) guarda a placa em KiCad e as peças
para impressão 3D, propostas por Giordano Gatti. Nenhuma das duas foi usada nos instrumentos: as placas são de ilha, feitas à mão,
e os suportes são de madeira.

## Como gravar o firmware no Arduino

1. Instale o **Arduino IDE 1.8.x** (versão legado): <https://www.arduino.cc/en/software>.
2. Copie as pastas de `Arduino/libraries/` para a pasta `libraries` do Arduino.
3. Em `File > Preferences`, no campo *Additional Board Manager URLs*, ponha:
   `https://raw.githubusercontent.com/sparkfun/Arduino_Boards/main/IDE_Board_Manager/package_sparkfun_index.json`
4. Em `Tools > Board > Boards Manager`, instale **SparkFun AVR Boards**.
5. Escolha a placa **Arduino Pro Micro** e o processador **ATmega32U4 (5V, 16MHz)**.
6. Conecte o Arduino pela USB, escolha a porta em `Tools > Port` e abra `Arduino/agbaixo/agbaixo.ino`.
7. Clique em **Upload**.

## Som

A sessão do Ableton Live, de autoria de Miguel Mendes, está com os samples em [`Ableton Live/Agbaixo Project.zip`](Ableton%20Live/Agbaixo%20Project.zip): canal 9, com a percussão nas notas 68 a 75 e os baixos de 60 a 67.

1. Baixe o zip e descompacte. Não tire o arquivo `.als` da pasta, para o Live achar os samples.
2. Abra `Agbaixo.als` no **Ableton Live 12 Suite**. A sessão foi salva na versão 12.2.7 e usa o Sampler e o LFO do Max for Live.
3. A entrada MIDI está apontada para o "SparkFun Pro Micro": se o seu Arduino aparecer com outro nome, escolha-o em `MIDI From`, nas duas faixas.

Sem o Ableton, use qualquer programa que receba MIDI: canal 9, notas 60 a 75.
O [sample pack do Bongarbit](https://github.com/bongarbit-org/sample-pack-bongarbit) traz sons de percussão da Xambá.

## Quem fez

| O quê | Quem |
|---|---|
| Ideia, forma e nome | Ninho Brown Xambá, a partir de um desenho em dupla com Jota |
| Som e sessão do Ableton Live | Miguel Mendes, com os baixos escolhidos por Ninho Brown Xambá |
| Repetição | ideia de Ninho Brown Xambá |
| Trilhas da placa | soldadas pelo grupo da oficina |
| Eletrônica e programação | João Tragtenberg |

![Protótipos de papelão](docs/fotos/prototipos-de-papelao.jpg)
*Protótipos de papelão do Agbaixo e dos Botões Falantes (23/09/2023)*

![Agbaixo e Botões Falantes na Feira das Mulheres Pretas](docs/fotos/feira-das-mulheres-pretas.jpg)
*O Agbaixo e os Botões Falantes no encerramento da oficina, na Feira das Mulheres Pretas (14/10/2023)*

![Iran Silva experimenta o Agbaixo](docs/fotos/iran-silva-experimenta-o-agbaixo.jpg)
*Iran Silva experimenta o Agbaixo (19/10/2023)*

## Licença

Licença própria do Bongarbit, em [LICENSE](LICENSE). O instrumento nasceu dos conhecimentos do Quilombo Urbano da Xambá.
Quer usar ou se inspirar nele? Fale com a gente. Se ele te trouxer ganho financeiro, contribua com uma parte para o
Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda/PE.
