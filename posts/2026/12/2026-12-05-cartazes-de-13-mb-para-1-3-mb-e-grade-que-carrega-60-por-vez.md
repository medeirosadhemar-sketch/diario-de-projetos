# Cartazes de 13 MB para 1,3 MB e grade que carrega 60 por vez

**Projeto:** Sukuna · **Data:** 05/12/2026 · **Série:** parte 4

[▶ Ver a animação](../../../videos/sukuna-004-cartazes-de-13-mb-para-1-3-mb-e-grade-que-carrega-60-por-vez.mp4)

![Peso do conjunto de cartazes antes e depois das miniaturas WebP](../../../imagens/ilustracao-sukuna-004-cartazes-de-13-mb-para-1-3-mb-e-grade-que-carrega-60-por-vez.png)

![Estrutura do projeto com a parte deste post em destaque: Cartazes de 13 MB para 1,3 MB e grade que carrega 60 por vez](../../../imagens/sukuna-004-cartazes-de-13-mb-para-1-3-mb-e-grade-que-carrega-60-por-vez.png)

O Sukuna é meu catálogo pessoal de filmes e séries. É uma interface de streaming que roda inteira no navegador, com início em fileiras, grade com filtros, ficha de cada título, busca e mapa, e quase toda tela mostra cartaz. Quando o catálogo passou de 51 filmes para 1000 títulos (650 filmes e 350 séries), apareceram dois custos. Um era de bytes, com cartaz em tamanho cheio numa célula que não precisa disso. O outro era de DOM, com 1000 cartões montados de uma vez, cada um com imagem, selo e título, disparando muitas requisições de imagem logo na abertura. As duas correções entraram como itens 19 e 20 do lote de 20 melhorias de 06/11/2026.\
Os originais ficam separados por origem: `static/capas` com cartazes de 600 px, `static/cenas` com fotos de cena e `static/series` com cartaz e fundo das séries. O `Ferramentas/miniaturas.py` lê essas imagens e grava as miniaturas em `static/mini/`, que a grade e as fileiras usam. Na ampliação para 1000, o `enriquecer-1000.py` já gravou as imagens novas direto em WebP em `static/mini/novos/`. O conjunto foi de 13 MB para 1,3 MB, um fator de 10. Esse número é do lote de 06/11, antes da ampliação, e não refiz a medida com o catálogo completo. Na teoria, o WebP com perda vem da codificação intra-quadro do VP8: cada bloco é previsto a partir dos vizinhos já codificados, e o resíduo passa por transformada e quantização. O passo é manual. Depois de entrar imagem nova eu rodo `python3 Ferramentas/miniaturas.py` e então `Ferramentas/publicar.sh`, e se esquecer o título fica sem versão leve.\
Na grade, os filtros atuam sobre a lista inteira e os lotes só controlam quantos cartões vão para a página. Ela começa com 60 e acrescenta mais 60 a cada etapa, o que dá $\lceil 1000/60 \rceil = 17$ lotes, 16 cheios e um último de $1000 - 16 \cdot 60 = 40$. Enquanto a imagem não chega, o espaço do cartaz mostra um brilho animado, e ela aparece no mesmo lugar sem mover o que está em volta. Minhas anotações registram esse resultado, mas não o detalhe de CSS. Pela teoria, uma imagem sem espaço reservado tem altura zero até carregar e depois empurra o resto. O Google mede isso como CLS, com pontuação $f_{\text{impacto}} \times f_{\text{distância}}$ por mudança, que vai a zero se o espaço já existe. Só que não medi CLS nem tempo de carga, e escolhi o 60 sem comparar outros valores. Um próximo passo é fazer o `publicar.sh` conferir se toda imagem tem miniatura.

---
`#WebPerformance` `#WebP` `#JavaScript` `#Python` `#Frontend`
