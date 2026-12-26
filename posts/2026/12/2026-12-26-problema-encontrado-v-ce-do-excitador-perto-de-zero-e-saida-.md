# Excitador BC548 com V_CE perto de zero: saída ceifando a 0,2 V de pico

**Projeto:** Amplificador classe AB com equalizador de três bandas (banca) · **Data:** 26/12/2026 · **Série:** parte 8

[▶ Ver a animação](../../../videos/banca-11-eletronica-008-problema-encontrado-v-ce-do-excitador-perto-de-zero-e-saida-.mp4)

![Excitador BC548 com os resistores originais e com a correção avaliada](../../../imagens/ilustracao-banca-11-eletronica-008-problema-encontrado-v-ce-do-excitador-perto-de-zero-e-saida-.png)

![Estrutura do projeto com a parte deste post em destaque: Excitador BC548 com V_CE perto de zero: saída ceifando a 0,2 V de pico](../../../imagens/banca-11-eletronica-008-problema-encontrado-v-ce-do-excitador-perto-de-zero-e-saida-.png)

![Figura do projeto](../../../imagens/banca-11-eletronica-008-problema-encontrado-v-ce-do-excitador-perto-de-zero-e-saida-.png)

No projeto de banca do módulo de eletrônica, que fizemos em grupo, a versão do estágio de potência com excitador põe um BC548 em emissor comum no lugar do resistor inferior de 2,3 kΩ da cadeia de polarização do push-pull TIP122/TIP127. A malha vai de +12 V por R5 (2,3 kΩ) e pelos quatro 1N4001, passa pelo coletor-emissor do BC548 e desce por R4 (2,3 kΩ) até a terra. A base fica num divisor com R7 = 56 kΩ e R8 = 47 kΩ. Em CC o BC548 é uma fonte de corrente: $V_B = 12\times 47/103 \approx 5{,}48$ V e $I_E = (5{,}48-0{,}7)/2300 \approx 2{,}08$ mA. É o mesmo nível dos 2,0 mA da versão sem excitador, então o ponto de operação dos Darlington se mantém. Em CA o emissor fica sem desvio, e o ganho projetado era $-R_5/R_4 = -1$.\
O problema apareceu em $V_{CE} = V_{CC} - (R_5+R_4)I_C - 4V_D$. Com 0,7 V por diodo deu $12 - 4600\times 0{,}00208 - 2{,}8 \approx -0{,}37$ V, o que é impossível com o transistor conduzindo e põe o BC548 no limiar da saturação. Refiz com 0,57 V, que é a queda do modelo do 1N4001 nessa corrente, e deu +0,15 V. O Multisim, com $I_C$ = 2,01 mA, mostrou uns 0,5 V. A diferença de 0,13 V por junção vira mais de 0,5 V nas quatro em série, que é da ordem da margem que sobra. O ganho simulado do conjunto ficou em 0,71, inversor. Quando a entrada sobe, o BC548 conduz mais, o coletor desce e $V_{CE}$ vai a zero, por isso é o semiciclo negativo da saída que ceifa. Com senoide de 1 kHz isso começa com uns 0,2 V de pico na entrada, cerca de 0,14 V de pico na carga, ou $(0{,}14/\sqrt{2})^2/8 \approx 1{,}3$ mW em 8 Ω. O memorial calcula 2,25 W para o push-pull. Em troca, a impedância de entrada simulada subiu de 1,07 kΩ para 24,5 kΩ.\
A correção proposta baixa R4 para 1 kΩ e R8 para 15 kΩ. Na simulação, $V_{CE}$ vai para cerca de 3,8 V, $I_C$ para 1,8 mA e o ganho para uns 1,5. Conferi à mão trocando só os dois resistores: $V_B = 12\times 15/71 \approx 2{,}54$ V e $I_E \approx 1{,}8$ mA. Com 0,57 V por diodo, $V_{CE} \approx 12 - 3300\times 0{,}0018 - 2{,}28 \approx 3{,}8$ V, igual à simulação. Essa versão não foi montada. Também não ficou registrado se a protoboard dos ensaios dos filtros tinha o excitador, então o ceifamento e os 1,3 mW são números de simulação. Falta montar com os valores novos e medir $V_{CE}$, $I_C$ e o nível de entrada em que a saída ceifa. Depois quero olhar a FFT do osciloscópio para ver se os cerca de 2 mA eliminam a distorção de cruzamento em toda a excursão.

---
`#Eletronica` `#AnalogDesign` `#AmplificadorDePotencia` `#Multisim` `#CircuitDesign`
