# Custo médio ponderado no momento da entrada

**Projeto:** Sistema de estoque e cardápio · **Data:** 24/12/2026 · **Série:** parte 4

[▶ Ver a animação](../../../videos/estoque-codigo-004-custo-medio-ponderado-no-momento-da-entrada.mp4)

![O custo médio só muda numa entrada com custo informado](../../../imagens/ilustracao-estoque-codigo-004-custo-medio-ponderado-no-momento-da-entrada.png)

![Estrutura do projeto com a parte deste post em destaque: Custo médio ponderado no momento da entrada](../../../imagens/estoque-codigo-004-custo-medio-ponderado-no-momento-da-entrada.png)

Neste sistema de estoque e cardápio para uma lanchonete, a coluna `custo_medio` da tabela `produtos` valoriza o estoque e dá o custo dos pratos pela ficha técnica. Também dá o valor das perdas e das diferenças de inventário. Todo lançamento (entrada, saída, perda, ajuste, venda, contagem, estorno) passa por `mover()` no `app.py`. A função lê saldo e custo médio, calcula o novo saldo, faz o `UPDATE` em `produtos` e grava uma linha em `movimentos`. O recálculo só acontece com três condições: tipo `entrada`, `qtd > 0` e `custo_unit` verdadeiro. Aí, com saldo $S > 0$, o custo vira a média ponderada móvel $\bar c' = (S\bar c + qc)/(S+q)$, que é o valor total depois da compra dividido pela quantidade total. Com $S \le 0$ o código faz $\bar c' = c$. Com $S<0$ a fórmula daria peso negativo ao custo antigo, e com $S=-q$ o denominador seria zero, e esse ramo evita os dois casos. O resultado vai para o banco com `round(cm, 4)`, a mesma precisão do saldo.\
Os outros tipos mexem só no saldo. A linha em `movimentos` recebe `custo_unit if custo_unit else cm`, então cada saída fica registrada com o custo médio da hora. O painel soma as perdas da semana com `SUM(-qtd*custo_unit)` sobre os movimentos `perda`. No `app.js`, o `formularioMovimento` preenche o campo de custo com `preco_ref`, a média dos preços das lojas, e envia `parseFloat(...) || null`. Vazio ou zero vira `null`, e nada é recalculado. O `/api/lote` da bipagem repassa o `custo_unit` de cada item para `mover()`, então a regra vale em lote. Na leitura, painel ($\max(S,0)\cdot\bar c$), ficha técnica (`qtd / conteudo` vezes o custo, com CMV $= 100\cdot$ custo / preço de venda) e contagem usam `custo_medio or preco_ref or 0`.\
Algumas coisas ficaram mal resolvidas. `estornar()` chama `mover()` com tipo `estorno` e `-qtd`, sem custo. A quantidade volta, mas a média mantém o peso da compra estornada. Para corrigir, eu teria que guardar o custo anterior no movimento de entrada ou refazer a média pelo histórico. O teste `if custo_unit` trata um item recebido de graça como item sem custo, e uma sobra de contagem entra como `contagem`, valorizada pelo custo atual. Se o saldo ficou negativo porque as vendas foram lançadas antes da entrada, a próxima compra define o custo sozinha, mesmo que parte dela só cubra o buraco. O arredondamento a 4 casas acumula um erro pequeno, bem abaixo do centavo por unidade.

---
`#Python` `#FastAPI` `#SQLite` `#ControleDeEstoque` `#BackendDevelopment`
