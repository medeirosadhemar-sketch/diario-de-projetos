# Engrenagem de acrílico cortada a laser para o eixo achatado do micromotor

**Projeto:** Braço de papelão com motores CC (banca do 2º módulo) · **Data:** 27/12/2026 · **Série:** parte 7

[▶ Ver a animação](../../../videos/banca-2-eletrificacao-007-engrenagem-sob-medida-em-acrilico-cortado-a-laser-para-o-eix.mp4)

![Do kit que não servia até a engrenagem própria e a falha que ficou](../../../imagens/ilustracao-banca-2-eletrificacao-007-engrenagem-sob-medida-em-acrilico-cortado-a-laser-para-o-eix.png)

![Estrutura do projeto com a parte deste post em destaque: Engrenagem de acrílico cortada a laser para o eixo achatado do micromotor](../../../imagens/banca-2-eletrificacao-007-engrenagem-sob-medida-em-acrilico-cortado-a-laser-para-o-eix.png)

A base do braço de papelão do 2º módulo de Engenharia de Sistemas Ciber-Físicos (PUC-SP) era hidráulica, e o grupo passou a girá-la com um micromotor CC de 12 V ligado a um par de engrenagens de dentes retos. As do kit da disciplina não atendiam ao projeto, então usamos o kit só para estimar as dimensões e tiramos o resto de um calculador de engrenagens (Engineers Edge, com saída em DXF/SVG). A engrenagem do motor (EM) tem módulo 1 e 15 dentes, e a da base (EB) tem módulo 1 e 84 dentes, para ficar maior que a base do braço e a base não tocar no eixo do motor. Com $d_p = m\,z$ e $d_e = d_p + 2m$, a EM fica com 15 mm de primitivo e 17 mm externo, e a EB com 84 mm e 86 mm. Os diâmetros internos deram 12,6 mm e 81,6 mm, com altura do dente de 2,2 mm. Nas duas, o passo é $p = \pi m = 3{,}14$ mm e a espessura do dente $e_d = \pi m/2 = 1{,}57$ mm; o memorial do relatório traz 1,47 mm, mas é erro de digitação.\
No CAD, o furo da EM é um círculo de 3 mm com um lado achatado em 0,5 mm, acompanhando o relevo do eixo do motor. Na EB, o furo central de 21,50 mm recebe um rolamento, que era para deixar o atrito com a caixa perto de zero. O rolamento vai num pino de madeira que não tinha a medida do furo interno dele, então raspamos à mão até ajustar, sem tolerância especificada. As duas foram cortadas a laser em acrílico. O acrílico também entrou no cálculo do centro de massa: como a EB já estava colada na base quando fomos pesar, medimos uma amostra, $\rho_A = 42{,}4/9425 \approx 0{,}0045$ g/mm². Com a área da EB descontando os furos (4900 mm², de 5281 mm² sem furos), a massa estimada deu cerca de 22,04 g, com referência em $(42, 2)$ mm no sistema do braço.\
O que ainda falha: depois de muito tempo girando, às vezes a EM perde contato com a EB quando ela não está bem encaixada. Pela teoria, com o mesmo módulo a distância entre centros nominal é $a = m(z_1+z_2)/2 = 49{,}5$ mm (valor de livro, não medido no protótipo), e ela depende de onde o motor está preso na caixa. Se o motor se desloca, essa distância muda e os dentes desengrenam. Refixar resolve na hora, e uma fixação mais firme foi a melhoria que o grupo considerou mais importante. O relatório também sugere um braço mais leve numa próxima versão, para reduzir o risco de o peso fazer peças como a EB penderem.

---
`#Engrenagens` `#CorteALaser` `#CAD` `#MotorCC` `#Mecatronica`
