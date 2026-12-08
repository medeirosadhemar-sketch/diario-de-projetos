# Orçamento de potência do push-pull em 12 V e 8 Ω

**Projeto:** Amplificador classe AB com equalizador de três bandas (banca) · **Data:** 08/12/2026 · **Série:** parte 4

[▶ Ver a animação](../../../videos/banca-11-eletronica-004-orcamento-de-potencia-do-push-pull-em-12-v-e-8.mp4)

![Transistor Darlington de potência como o TIP122 do estágio de saída](../../../imagens/ilustracao-banca-11-eletronica-004-orcamento-de-potencia-do-push-pull-em-12-v-e-8.png)

*Imagem: Ashkananisi7, CC BY-SA 4.0, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:TIP122_Darlington_transistor.jpg)).*

![Estrutura do projeto com a parte deste post em destaque: Orçamento de potência do push-pull em 12 V e 8 Ω](../../../imagens/banca-11-eletronica-004-orcamento-de-potencia-do-push-pull-em-12-v-e-8.png)

Este é o orçamento de potência do estágio de saída do amplificador classe B/AB que montamos no grupo para a banca final do módulo de dispositivos eletrônicos discretos. O estágio é um push-pull com os Darlington complementares TIP122 (NPN) e TIP127 (PNP), polarizado por quatro diodos 1N4001. Ele usa +12 V simples, capacitor de saída de 1000 µF e alto-falante de 8 Ω. Partimos do Exemplo 10-10 de Malvino e Bates (2016) e trocamos pelos nossos valores. A corrente de polarização de 2 mA vem de outro post da série e aqui só entra como parcela do dreno da fonte.\
Para a excursão ser simétrica, o ponto quiescente fica no meio da reta de carga CA, $V_{CEQ} = 12/2 = 6$ V. O pico de corrente na carga, que também é o máximo que cada transistor conduz, vale $I_{C(sat)} = 6/8 = 0{,}75$ A. Com alimentação simples e capacitor de saída, a fonte só fornece corrente pelo transistor de cima, como uma senoide retificada em meia onda. Pela teoria, a média dessa forma de onda é o pico sobre $\pi$, o que dá $I_{av} \approx 0{,}239$ A. Somando os 2 mA, $I_{CC} \approx 0{,}241$ A e $P_{CC} \approx 2{,}89$ W. Com $\mathrm{MPP} = V_{CC} = 12$ V, a potência máxima na carga é $\mathrm{MPP}^2/(8R_L) = 144/64 = 2{,}25$ W. O rendimento fica em $2{,}25/2{,}89 \approx 77{,}8\,\%$, 0,7 ponto abaixo do limite $\pi/4 \approx 78{,}5\,\%$. Quase toda essa diferença é a polarização: 2 mA × 12 V dão uns 24 mW, contra quase 2,9 W de sinal. A dissipação por transistor não é máxima em plena excursão. Pela teoria, ela é máxima com o pico em cerca de $2/\pi \approx 64\,\%$ do máximo, onde vale $\mathrm{MPP}^2/(40R_L) = 144/320 = 0{,}45$ W. Nesse sinal intermediário o transistor conduz bastante corrente e ainda segura uma $V_{CE}$ alta. Em plena excursão, a tensão sobre ele cai perto de zero nos picos. Para TIP122 e TIP127 isso é pouco, e na protoboard usamos só dissipadores pequenos.\
Esses números são limites superiores. Cada Darlington tem duas junções base-emissor em série, e essa queda é maior que a de um transistor simples e reduz a excursão. Por isso a saída não chega aos 12 V de pico a pico, e potência e rendimento reais ficam abaixo do calculado. Na simulação do Multisim com os modelos SPICE, o que bateu foi o ponto de operação: 6,01 V no ponto médio da saída e 2,1 mA de polarização. Potência, rendimento e dissipação não foram simulados e ficaram só com o valor calculado na tabela de síntese. A distorção também não foi medida. O próximo passo listado no relatório é usar a FFT do osciloscópio para ver se os 2 mA eliminam a distorção de cruzamento em toda a excursão.

---
`#EletronicaAnalogica` `#AmplificadorDePotencia` `#PushPull` `#Darlington` `#EngenhariaEletronica`
