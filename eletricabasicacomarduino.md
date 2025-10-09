# 🔌 Componentes da Placa Arduino UNO

## Conectores e Alimentação
- **Conector USB** → Alimentação externa e comunicação serial  
- **Conector fêmea 2.1 mm (centro positivo)** → Alimentação externa (7 a 12 V)  
- **Regulador de tensão (5V)** → Fornece tensão estável para os componentes  
- **Pinos de tensão e GND** → Distribuição de energia e aterramento  

---

## Controle e Programação
- **Microcontrolador ATmega328P** → Cérebro da placa, executa os programas  
- **Cristal de quartzo 16 MHz** → Clock que controla a velocidade do microcontrolador  
- **ATmega16U2** → Conversor USB/Serial para comunicação com o computador  
- **Porta ICSP** → Programação direta via protocolo serial  
- **Botão de Reset** → Reinicia o programa carregado na placa  

---

## Proteção e Segurança
- **Polyfuse** → Protege a porta USB do computador contra curtos e sobrecargas  

---

## Entradas e Saídas
- **Pinos digitais (0 a 13)** → Entradas/Saídas digitais (os com `~` podem ser usados como PWM)  
- **Pinos analógicos (A0 a A5)** → Entradas para sinais analógicos  
- **Pinos 0 e 1** → Comunicação serial (também usados com módulos Bluetooth)  

---

## LEDs Indicadores
- **LED Power** → Indica que a placa está ligada  
- **LED TX e RX** → Indicam transmissão e recepção de dados pela serial  
- **LED embutido (pino 13 / LED_BUILTIN)** → LED interno para testes rápidos  





<img width="544" height="336" alt="Capturar" src="https://github.com/user-attachments/assets/876dd075-28ae-4d65-b3b7-6fb0a0880b67" />