# Potência no alto-falante: 0,593 W medidos contra 0,83 W simulados

**Projeto:** Amplificador classe AB com equalizador de três bandas (banca) · **Data:** 17/12/2026 · **Série:** parte 6

[▶ Ver a animação](../../../videos/banca-11-eletronica-006-potencia-medida-no-alto-falante-0-593-w-contra-0-83-w-simula.mp4)

![Potência no alto-falante de 8 Ω com a mesma senoide de 4 V de pico](../../../imagens/ilustracao-banca-11-eletronica-006-potencia-medida-no-alto-falante-0-593-w-contra-0-83-w-simula.png)

![Estrutura do projeto com a parte deste post em destaque: Potência no alto-falante: 0,593 W medidos contra 0,83 W simulados](../../../imagens/banca-11-eletronica-006-potencia-medida-no-alto-falante-0-593-w-contra-0-83-w-simula.png)

![Figura do projeto](../../../imagens/banca-11-eletronica-006-potencia-medida-no-alto-falante-0-593-w-contra-0-83-w-simula.png)

O projeto é um amplificador classe B/AB com equalizador de três bandas, feito em grupo no módulo de dispositivos eletrônicos discretos. A primeira versão do estágio de saída, sem excitador, usa os Darlington complementares TIP122 e TIP127, $V_{CC}$ = +12 V em fonte simples e polarização com 4 × 1N4001 e $R_1 = R_2$ = 2,3 kΩ. Tem 100 µF na entrada, 1000 µF na saída e carga de 8 Ω. Na protoboard, o alto-falante recebeu 2,178 V eficazes, então $P = 2{,}178^2/8 \approx 0{,}593$ W. No Multisim, com os modelos SPICE dos três componentes e a mesma senoide de 4 V de pico, a saída chegou a 7,23 Vpp sem distorção de cruzamento visível. A conta $7{,}23/(2\sqrt{2}) \approx 2{,}56$ V bate com os 2,57 V do simulador, o que dá uns 0,83 W. A razão entre as tensões é $2{,}178/2{,}57 \approx 0{,}85$, ou $20\log(0{,}85) \approx -1{,}4$ dB, e na potência isso vira $0{,}85^2 \approx 0{,}71$.\
No relatório atribuímos a diferença a dois fatores. O primeiro está na entrada. Nessa versão, o sinal entra pelo ponto médio da cadeia de diodos, cuja resistência dinâmica é pequena, então a entrada fica perto de $R_1 \parallel R_2 = 1{,}15$ kΩ (1,07 kΩ na simulação). O gerador real é $V_g$ em série com $R_g$, e chega ao amplificador $V_{in} = V_g Z_{in}/(R_g + Z_{in})$. No Multisim, o gerador é ideal e entrega os 4 V inteiros. O segundo fator é a diferença entre os componentes reais e os modelos. O problema é que não medimos $R_g$ nem a tensão na entrada durante o ensaio. Fiz a conta inversa supondo que tudo viesse do divisor, $R_g = Z_{in}(1/0{,}85 - 1) \approx 190$ Ω, mas isso é o limite, não um valor medido. Se o gerador tiver saída de 50 Ω, o divisor explica uns 4 % de queda. O resto ficaria com a dispersão dos componentes, o ganho real dos Darlington e a queda real dos diodos, e com esses dados não consigo separar a contribuição de cada um.\
O número também não é a capacidade do circuito. A máxima teórica para 12 V e 8 Ω é 2,25 W, e os 0,593 W ficam em uns 26 % disso, o que explicamos pela amplitude aplicada, que não levou a saída à excursão máxima. O ensaio mostra que o estágio amplifica e entrega potência a um alto-falante real, mas num único ponto de frequência e amplitude. Medir a tensão na entrada e no alto-falante no mesmo ensaio separaria as duas perdas. Medir os componentes montados e a distorção pela FFT do osciloscópio ficou para os trabalhos futuros. Essa entrada de 1 kΩ é um dos motivos do excitador BC548 em emissor comum, que em simulação elevou a impedância de entrada de 1,07 kΩ para 24,5 kΩ e diminui bastante o efeito de carga sobre o gerador ou sobre o equalizador da versão final.

---
`#EletronicaAnalogica` `#AmplificadorDePotencia` `#Multisim` `#SPICE` `#Audio`
