# PWM de velocidade com NE555 astável e potenciômetro de 10 kΩ

**Projeto:** Carrinho seguidor de linha sem microcontrolador (banca) · **Data:** 09/12/2026 · **Série:** parte 4

[▶ Ver a animação](../../../videos/banca-10-sistemas-digitais-004-pwm-de-velocidade-com-ne555-astavel-e-potenciometro-de-10-k.mp4)

![O CI que gera o PWM dos motores em modo astável](../../../imagens/ilustracao-banca-10-sistemas-digitais-004-pwm-de-velocidade-com-ne555-astavel-e-potenciometro-de-10-k.png)

*Imagem: Swift.Hg, CC BY-SA 3.0, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:NE555_DIP_%26_SOIC.jpg)).*

![Estrutura do projeto com a parte deste post em destaque: PWM de velocidade com NE555 astável e potenciômetro de 10 kΩ](../../../imagens/banca-10-sistemas-digitais-004-pwm-de-velocidade-com-ne555-astavel-e-potenciometro-de-10-k.png)

O Circuito 4 do carrinho seguidor de linha que montamos no grupo, sem microcontrolador, é o gerador de PWM que define a velocidade dos motores. Ele usa um NE555 em modo astável no barramento de 5 V, com $R_a = 1$ kΩ, um potenciômetro linear de 10 kΩ como $R_b$ e um cerâmico de 10 nF na temporização. Tem ainda outro 10 nF no pino 5 (CONTROL), que desacopla a referência interna de 2/3 de $V_{CC}$ e consta nos cuidados de montagem como necessário para a estabilidade. Pela teoria do 555, o capacitor oscila entre 1/3 e 2/3 de $V_{CC}$. Com a saída em alto, ele carrega por $R_a + R_b$. Ao chegar em 2/3, o pino de descarga conduz e ele descarrega só por $R_b$, com a saída em baixo. Daí vêm $t_H = 0{,}693(R_a+R_b)C$, $t_L = 0{,}693R_bC$ e $D = (R_a+R_b)/(R_a+2R_b)$.\
Fiz a conta supondo que o potenciômetro varre de 0 a 10 kΩ como $R_b$, porque a documentação não detalha como os terminais foram ligados. Com $R_b = 0$ o duty vai ao limite de 100%. Com 1 kΩ fica em 2/3 ≈ 66,7%, com 5 kΩ em 6/11 ≈ 54,5% e com 10 kΩ em 11/21 ≈ 52,4%. O problema é que nessa topologia $t_H \ge t_L$ sempre, então abaixo de 50% não dá. Precisaria de um diodo em paralelo com $R_b$ para separar carga e descarga, e isso não implementamos. Como o período depende de $(R_a + 2R_b)C$, girar o potenciômetro muda o duty e a frequência juntos. Não coloco número de frequência porque não medimos nem registramos esse valor.\
A saída do pino 3 entra nas portas AND do 74HC08 e segue para os drivers com TIP120. Pela teoria, no corte $I_C \approx 0$ e na saturação $P_Q \approx V_{CE(sat)} I_C$. Desprezando a comutação, a média fica $\overline{P_Q} \approx D\,V_{CE(sat)} I_C$, enquanto no controle linear o produto $V_{CE} I_C$ fica alto o tempo todo. No TIP120 o ganho é menor, porque o Darlington tem $V_{CE(sat)} = 2{,}0$ V a 3 A pelo datasheet. No Multisim 14, o `PWM_LC.ms14` mostrou a onda estável modulando as saídas sem alterar a função lógica. O `Thanos.ms14` mostrou o duty estável sob a carga do Circuito 5. No cenário 9 dos testes, a velocidade variou proporcionalmente ao duty, e na bancada olhamos a forma de onda no osciloscópio. Na versão final, o PWM entra depois da combinação dos dois modos, $Y_{motor} = (Y_{lc} + Y_{fsm}) \cdot PWM$. Assim, o mesmo potenciômetro ajusta a velocidade no seguidor de linha e na máquina de estados.

---
`#NE555` `#PWM` `#EletronicaAnalogica` `#Multisim` `#SistemasCiberFisicos`
