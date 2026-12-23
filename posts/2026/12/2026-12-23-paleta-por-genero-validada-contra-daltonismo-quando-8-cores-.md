# Paleta por gênero contra daltonismo: quando 8 cores são demais

**Projeto:** Dragon · **Data:** 23/12/2026 · **Série:** parte 21

[▶ Ver a animação](../../../videos/dragon-021-paleta-por-genero-validada-contra-daltonismo-quando-8-cores-.mp4)

![Exemplo clássico de cores que se confundem para quem tem daltonismo](../../../imagens/ilustracao-dragon-021-paleta-por-genero-validada-contra-daltonismo-quando-8-cores-.png)

*Imagem: Shinobu Ishihara, Public domain, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:Ishihara_23.PNG)).*

![Estrutura do projeto com a parte deste post em destaque: Paleta por gênero contra daltonismo: quando 8 cores são demais](../../../imagens/dragon-021-paleta-por-genero-validada-contra-daltonismo-quando-8-cores-.png)

A regra visual do Dragon é preto e branco, com destaque em branco e nunca em azul, mas em 04/11 abri uma exceção e os mapas da biblioteca passaram a ter cor por gênero. Busquei no Deezer o gênero dos 528 artistas e, com 429 músicas, ficou assim: Rock 24,0% (`#3987e5`), Funk 17,7% (`#d95926`), Rap/Hip Hop 12,6% (`#199e70`), Eletrônica 11,0% (`#c98500`), Alternativo 10,3% (`#d55181`), Pop 9,8% (`#008300`), Sertanejo 2,3% (`#9085e9`) e MPB 1,9% (`#e66767`), mais 10,3% em Outros, num cinza `#8a8a87` que não disputa com as 8 cores. Validei a paleta para modo escuro, contra o fundo preto, e os pares vizinhos passaram. Com as 8 juntas, rosa `#d55181` e verde-água `#199e70` se confundem para daltonismo, e vermelho `#e66767` com laranja `#d95926`, lilás `#9085e9` com azul `#3987e5`, ficam parecidos até para visão normal. A validação par a par só garante duas cores lado a lado, e no mapa geral qualquer par pode acabar perto.\
Pela teoria de visualização (não é medição minha), a distância entre cores no CIELAB é $\Delta E_{ab}^{*} = \sqrt{(\Delta L^{*})^{2} + (\Delta a^{*})^{2} + (\Delta b^{*})^{2}}$, com $L^{*}$ luminosidade, $a^{*}$ eixo verde–vermelho e $b^{*}$ eixo azul–amarelo. No fundo preto as cores precisam de luminosidade para aparecer, a faixa útil de $L^{*}$ estreita e sobra pouco espaço para 8 matizes. Na protanopia e na deuteranopia o eixo $a^{*}$ fica comprimido, então rosa e verde-água de luminosidade parecida se aproximam. Acabei mudando o mapa em vez da paleta: em `#mapa` cada gênero fica agrupado numa região com o nome escrito, e os pares que se confundem ficam em lados opostos, então a comparação direta é sempre entre vizinhos que passaram. Cada gênero também tem sua rota, como `#mapa/rock`, que mostra só `#3987e5`, sem confusão entre categorias. Fora dos mapas o app segue preto e branco, e o azul do Rock é o único azul do Dragon.\
Ficaram limitações. A separação depende do layout, e arrastar nós para perto de outra região pode juntar duas cores que se confundem. O Outros junta Clássica, Trilhas, Axé/Forró, Metal e Folk num cinza só para não passar de 8 cores, e esconde esses gêneros no mapa geral. O gênero vem do artista no Deezer, não da faixa, então quem transita entre estilos cai num gênero só. O Dragon Busca ainda não foi testado num celular de verdade, e anotei a ideia de gravar o gênero nas tags dos arquivos para o Jellyfin mostrar a mesma classificação.

---
`#DataViz` `#Acessibilidade` `#Daltonismo` `#Frontend` `#Jellyfin`
