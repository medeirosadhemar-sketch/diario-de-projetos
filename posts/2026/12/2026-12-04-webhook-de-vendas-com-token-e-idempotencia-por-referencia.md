# Webhook de vendas com X-Token e idempotência por ref

**Projeto:** Sistema de estoque e cardápio · **Data:** 04/12/2026 · **Série:** parte 12

[▶ Ver a animação](../../../videos/estoque-012-webhook-de-vendas-com-token-e-idempotencia-por-referencia.mp4)

![Caminho de cada venda no webhook, com a ref barrando a baixa em dobro](../../../imagens/ilustracao-estoque-012-webhook-de-vendas-com-token-e-idempotencia-por-referencia.png)

![Estrutura do projeto com a parte deste post em destaque: Webhook de vendas com X-Token e idempotência por ref](../../../imagens/estoque-012-webhook-de-vendas-com-token-e-idempotencia-por-referencia.png)

As vendas são o que movimenta o estoque no sistema que fiz para uma lanchonete. O cardápio tem 133 itens, cada um com código PDV em faixas por seção (`2001–2013` para os pastéis, `4001–4008` para os espetinhos), e cada item vendido baixa seus insumos pela ficha técnica. A entrada automática é um único endpoint, `POST /api/integracao/vendas`, que confere o cabeçalho `X-Token` contra a chave gerada na tela Ajustes. Ele recebe um JSON com a lista `vendas`, em que cada venda tem 5 campos: `ref`, `codigo_pdv`, `qtd`, `valor` e `ts`. Para cada venda do lote o fluxo é checar o token, ver se a `ref` já foi lançada, achar o item pelo `codigo_pdv` e baixar os insumos da ficha multiplicados por `qtd`.\
O ponto delicado é o reenvio. Integrações por webhook costumam ter entrega pelo menos uma vez: se quem envia não recebe confirmação, por timeout ou queda de rede, manda de novo. A baixa de um insumo $i$ com quantidade $q_i$ na ficha, numa venda de $n$ unidades, é $S_i \leftarrow S_i - n q_i$. Pela teoria, uma operação é idempotente quando $f(f(x)) = f(x)$, e essa não é: aplicada duas vezes, subtrai $2 n q_i$. Aí a `ref` virou a chave de deduplicação. A primeira chegada aplica a baixa, as seguintes são ignoradas, e reenviar o lote inteiro deixa o saldo igual. Isso pesa também na conciliação, que calcula o teórico como inicial + entradas − vendas − saídas − perdas e compara com a contagem física. Uma venda duplicada apareceria como sobra falsa, e o desvio em R$ sairia errado. Quando chega um `codigo_pdv` sem ficha, a tela Vendas permite ligar essa venda a um item.\
O estado real é que nenhuma maquininha está ligada e o webhook nunca recebeu tráfego de um equipamento real. Hoje o caminho é exportar o relatório de vendas da maquininha em CSV e importar na tela Vendas. Quando o PDV for escolhido, falta configurar o envio do lado dele para esse contrato ou montar um adaptador. Também falta conferir se ele manda a mesma `ref` ao reenviar uma transação, porque a deduplicação depende disso. A chave é única e compartilhada, sem escopo por dispositivo, então trocá-la exige atualizar quem envia. Ficam ainda dois problemas que a idempotência não resolve. O banco começa com saldo zero até a primeira contagem real, e as fichas usam porções-padrão que ainda precisam ser conferidas na cozinha, então uma venda lançada uma vez só ainda pode baixar a quantidade errada.

---
`#Webhook` `#Idempotencia` `#API` `#Python` `#ControleDeEstoque`
