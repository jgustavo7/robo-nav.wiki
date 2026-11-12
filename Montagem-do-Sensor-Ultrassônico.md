# Montagem do Sensor Ultrassônico HC - SR04 

## O sensor HC-SR04 mede distâncias usando ondas sonoras, exatamente como um morcego se orienta no escuro.

<img width="725" height="453" alt="Robozão" src="https://github.com/user-attachments/assets/eb0064ad-836f-43f5-bb09-c9a0e0af4dcf" />

O funcionamento se resume em 3 etapas rápidas:

Emissão: O microcontrolador envia um pulso para o pino Trig, fazendo o sensor disparar um som inaudível (40 kHz).
Reflexão: Esse som bate no obstáculo à frente e volta como um eco, sendo captado pelo sensor, que avisa o pino Echo.
Cálculo: O sistema mede o tempo total que o som levou para ir e voltar e aplica a fórmula da velocidade:

$$Distância = \frac{Tempo \times Velocidade\ do\ Som}{2}$$

(Dividimos por 2 para considerar apenas o trajeto de ida até o objeto).

Na prática, ele tem apenas 4 conexões essenciais: VCC (energia 5V), GND (terra), Trig (envia o som) e Echo (recebe o eco).