# RASPBERRY PI 5 KiCad Module

Projeto KiCad para usar a Raspberry Pi 5 como módulo mecânico/elétrico em carrier boards.

## Bibliotecas KiCad

Símbolo:

- `RASPBERRY_PI5_SYM:RASPBERRY_PI5`

Footprint:

- `RASPBERRY_PI5_FP:RASPBERRY_PI5`

## Arquivos principais

- `RASPBERRY_PI5_Module.kicad_pro`
- `RASPBERRY_PI5_Module.kicad_sch`
- `RASPBERRY_PI5_Module.kicad_pcb`
- `RASPBERRY_PI5_Symbols.kicad_sym`
- `RASPBERRY_PI5.pretty/RASPBERRY_PI5.kicad_mod`
- `3dmodels/raspberry_pi_5.stp`
- `docs/MEASUREMENTS.md`
- `docs/PINOUT.md`

## Footprint

Inclui:

- contorno da placa 85,00 x 56,00 mm
- cantos arredondados com raio 1,25 mm
- furos NPTH de 2,50 mm
- header GPIO 2x20
- USB-C power
- Ethernet
- USB 3.0
- USB 2.0
- modelo 3D STEP

## Ligações internas representadas no footprint

- 3V3: pinos físicos 1 e 17
- 5V: pinos físicos 2 e 4
- GND: pinos físicos 6, 9, 14, 20, 25, 30, 34 e 39

Esses grupos usam o mesmo número de pad no footprint para representar o mesmo ponto elétrico.

## Status

Footprint e símbolo iniciais criados para integração em carrier board.

Antes de fabricar, conferir posição final do GPIO, furos, conectores e encaixe mecânico com a Raspberry Pi 5 real.
