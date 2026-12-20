# 9 títulos que viraram a palavra título e foram fixados pelo IMDb

**Projeto:** Sukuna · **Data:** 20/12/2026 · **Série:** parte 13

[▶ Ver a animação](../../../videos/sukuna-013-9-titulos-que-viraram-a-palavra-titulo-e-foram-fixados-pelo-.mp4)

![As 9 obras que viraram a palavra “título” e como foram corrigidas](../../../imagens/ilustracao-sukuna-013-9-titulos-que-viraram-a-palavra-titulo-e-foram-fixados-pelo-.png)

![Estrutura do projeto com a parte deste post em destaque: 9 títulos que viraram a palavra título e foram fixados pelo IMDb](../../../imagens/sukuna-013-9-titulos-que-viraram-a-palavra-titulo-e-foram-fixados-pelo-.png)

Em 08/11 encontrei 9 registros de `dados/novos.json` com o texto título no campo do nome, e a interface do Sukuna mostrava essa palavra no lugar da obra. O Sukuna é meu catálogo pessoal de 1000 títulos (650 filmes e 350 séries), montado em etapas. Primeiro o `selecionar-1000.py` escolhe as obras a partir dos datasets públicos do IMDb e grava `dados/selecao.json`. Depois o `enriquecer-1000.py` busca dados no Wikidata, na Wikipédia pt/en e no TVmaze, salva imagens WebP em `static/mini/novos/` e grava `dados/novos.json`. Essa rodada leva cerca de 1 h porque a Wikimedia responde 429 a pedidos automáticos, e se for interrompida retoma pelo `dados/cache-novos.json`. No fim vêm os ajustes (`ajustar-novos.py`, `cartazes-faltando.py`, `notas-imdb.py`). Os afetados eram Guerreiro, Feitiço do Tempo, Sussurros do Coração, Porco Rosso, O Mundo dos Pequeninos, Sherlock Holmes: O Jogo de Sombras, Waking Life, As Memórias de Marnie e a série True Blood. Não anotei a causa no enriquecimento, então não vou chutar uma.\
Antes de alterar, copiei o arquivo para `dados/identidade/novos-antes-titulos.json`, o que permite comparar o antes e o depois ou voltar atrás. Aí fixei os 9 nomes no `ajustar-novos.py`, chaveados pelo `tconst` do IMDb. Pela estrutura dos datasets, o `tconst` (`tt` seguido de dígitos) é a chave que liga `title.basics`, `title.ratings` e `title.crew`. Já o texto do título muda com o idioma, se repete em remakes e homônimos e, aqui, era o mesmo valor genérico em 9 linhas. Como o ajuste roda depois do `enriquecer-1000.py`, a correção fica numa etapa separada do código que gerou os valores. Para publicar, subi a constante `CACHE` do `sw.js` para `sukuna-v12`, para o navegador da PWA buscar os arquivos novos, e rodei `Ferramentas/publicar.sh`. A pasta `dados/identidade` não vai para o servidor.\
No mesmo dia comecei o motor de identidade em `Ferramentas/identidade/`, que segue uma regra parecida: semelhança de título sozinha nunca confirma uma obra. Um registro só chega a `confirmed` com ID em comum, título compatível, mesmo ano e mesmo tipo. Na primeira rodada da versão 2 saíram 936 `confirmed`, 53 `probable` e 2 `conflict`. O que ficou em aberto é que a correção é pontual. Não tenho uma checagem na saída do `enriquecer-1000.py` que barre o valor título. Também não sei se outro campo sofreu a mesma falha de um jeito menos visível, e cada obra nova com o problema teria que entrar à mão no `ajustar-novos.py`.

---
`#Python` `#DataQuality` `#IMDb` `#ETL` `#DataEngineering`
