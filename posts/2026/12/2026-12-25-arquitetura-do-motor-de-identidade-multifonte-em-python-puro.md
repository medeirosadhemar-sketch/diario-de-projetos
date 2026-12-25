# Motor de identidade multifonte em Python puro: módulos, evidências e catálogo intocado

**Projeto:** Sukuna · **Data:** 25/12/2026 · **Série:** parte 14

[▶ Ver a animação](../../../videos/sukuna-014-arquitetura-do-motor-de-identidade-multifonte-em-python-puro.mp4)

![Coletar, decidir sem rede e só gravar com confirmação](../../../imagens/ilustracao-sukuna-014-arquitetura-do-motor-de-identidade-multifonte-em-python-puro.png)

![Estrutura do projeto com a parte deste post em destaque: Motor de identidade multifonte em Python puro: módulos, evidências e catálogo intocado](../../../imagens/sukuna-014-arquitetura-do-motor-de-identidade-multifonte-em-python-puro.png)

O Sukuna é meu catálogo pessoal de filmes e séries: 2212 registros em `catalogo.json`, `series.json` e `novos.json` e 9131 referências, montados com os datasets públicos do IMDb e enriquecidos com Wikidata, Wikipédia e TVmaze. Juntar fontes trouxe erros de identidade, como registro ligado ao item errado ou ID de outra versão. Para auditar isso escrevi um motor em `Ferramentas/identidade/` só com a biblioteca padrão do Python 3. A cadeia vai de `metadatasources` e `normalize` até `evidence`, `identityresolution`, `confidencescore` (nota de 0 a 1, separada do estado) e `validation`, e só no fim chega ao `catalogapply`. Cada fonte implementa o `SourceAdapter` (`keys_for`, `fetch`, `progress`, `check`), e as fontes ativas vêm do `config.json`. O `TmdbAdapter` entrou depois por esse caminho, sem mexer no núcleo.\
O `httpclient` controla o ritmo por domínio, inclusive entre processos, respeita `Retry-After` e pausa o domínio depois de 3 bloqueios seguidos. Cada resposta vira uma linha em JSONL por fonte, com data, método, URL e código HTTP, num arquivo que só recebe acréscimo. Uma linha cortada no fim não faz perder as anteriores, e cada etapa continua de onde parou. Com a trava por etapa e o `--deadline HH:MM`, o servidor pode rodar de madrugada e parar sozinho de manhã. No `engine.py`, `resolver` coleta e `validar` decide sem rede, usando só as evidências guardadas, então mudar um limiar é só rodar `validar` de novo. O `aplicar` sem `--confirmar` só mostra o plano. Com `--confirmar`, grava as linhas aprovadas, faz backup e preserva o formato de cada arquivo e o tipo de cada campo.\
Na entrega da arquitetura eram 66 testes em 4,9 s. Hoje são 87, todos passando sem rede, contra um servidor HTTP falso local. O teste de ponta a ponta roda `duplicatas → validar → investigar → relatorio → aplicar` em processos separados e confere que o catálogo não muda. Os testes também acharam um defeito: duas execuções no mesmo segundo gravavam o histórico no mesmo arquivo, e corrigi. No fim, os três arquivos e o `approvals.csv` mantiveram o mesmo md5. A validação está em 935 confirmed, 54 probable, 2 review, 0 conflict e 1221 not_checked. A maior parte do not_checked vem da coleta lenta: o Wikidata devolve 429 a clientes automáticos e só foi buscado para 436 de 2193 itens, e bloqueio nunca conta como divergência. O `investigar` ainda chama Wikidata e TVmaze direto, fora do contrato de fontes.

---
`#Python` `#DataQuality` `#EntityResolution` `#SoftwareArchitecture` `#Testing`
