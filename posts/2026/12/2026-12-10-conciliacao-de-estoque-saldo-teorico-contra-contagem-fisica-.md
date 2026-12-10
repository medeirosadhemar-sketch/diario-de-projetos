# Conciliação de estoque: saldo teórico contra contagem física, com desvio em % e em R$

**Projeto:** Sistema de estoque e cardápio · **Data:** 10/12/2026 · **Série:** parte 13

[▶ Ver a animação](../../../videos/estoque-013-conciliacao-de-estoque-saldo-teorico-contra-contagem-fisica-.mp4)

![A contagem física na prateleira é o lado real da conciliação](../../../imagens/ilustracao-estoque-013-conciliacao-de-estoque-saldo-teorico-contra-contagem-fisica-.png)

*Imagem: Shixart1985, CC BY 2.0, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:Warehouse_filled_with_stacked_pallets_showcasing_efficient_space_usage_during_daytime_operations.jpg)).*

![Estrutura do projeto com a parte deste post em destaque: Conciliação de estoque: saldo teórico contra contagem física, com desvio em % e em R$](../../../imagens/estoque-013-conciliacao-de-estoque-saldo-teorico-contra-contagem-fisica-.png)

A tela de Conciliação fecha o ciclo do sistema de estoque que fiz para uma lanchonete. O sistema roda num container com SQLite e controla 1000 produtos de estoque e 133 itens de cardápio em 12 seções. Para cada produto $i$ a tela calcula o saldo que deveria existir com o balanço de massa aplicado ao estoque, $S_{teo,i} = S_{0,i} + E_i - V_i - X_i - P_i$ (inicial, entradas, vendas, saídas que não são venda e perdas). Depois coloca esse saldo ao lado da contagem física $C_i$, que vem do inventário bipando item por item. Entradas, saídas e perdas entram pela tela Bipar, por câmera, leitor USB ou código digitado. Nos produtos por kg o preço vira R$/kg e bipar uma embalagem soma o peso dela. Uma linguiça de 700 g entra como +0,7 kg, e o saldo fica na mesma unidade da ficha e da contagem.\
O termo $V_i$ não vem direto da maquininha. Ela registra itens do cardápio pelo código PDV, que chegam por CSV importado ou por webhook. Cada item tem ficha técnica ligada ao estoque, e o X-Bacon baixa pão de hambúrguer, hambúrguer, queijo, bacon e maionese a cada venda. Como teoria, $V_i = \sum_j q_j f_{ij}$, com $q_j$ a quantidade vendida do item $j$ e $f_{ij}$ a quantidade do insumo $i$ na ficha de $j$. Código sem ficha fica pendente na tela Vendas até ser ligado a um item. O desvio em quantidade, também como teoria, é $\Delta_i = C_i - S_{teo,i}$, e a tela mostra isso em % e em R$. A documentação não registra o denominador da porcentagem nem a convenção de sinal, então não vou cravar a fórmula. Passar de quantidade para dinheiro é multiplicar pelo custo unitário, e cada produto tem custo médio na tela Estoque.\
O problema é que a conciliação mostra onde está a diferença, mas não por quê: pode ser perda não bipada, entrada esquecida, saída sem registro ou ficha errada. As fichas usam porções-padrão (hambúrguer 100 g, queijo 30 g, massa de pastel 60 g, meia porção = 60% da inteira). Ainda tenho suposição aberta, como lanches no prato sem pão e com 150 g de batata frita. Uma ficha errada vira desvio sistemático em todos os insumos daquele item. Por isso ainda não tenho número de desvio. O banco começa com saldo zero e a primeira contagem real, que define $S_0$, está pendente. A maquininha real também não foi escolhida, então $V_i$ depende de importar CSV à mão. Por fim, muitos custos médios vêm de preços coletados online que ainda preciso conferir, e o desvio em reais herda essa incerteza.

---
`#Python` `#SQLite` `#ControleDeEstoque` `#EngenhariaDeSoftware` `#Inventario`
