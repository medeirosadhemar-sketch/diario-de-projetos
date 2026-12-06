# Fundos que pesavam a GPU: só o ativo visível e nenhuma animação contínua

**Projeto:** Launcher para Smart TV · **Data:** 06/12/2026 · **Série:** parte 12

[▶ Ver a animação](../../../videos/launcher-tv-012-fundos-que-pesavam-a-gpu-so-o-ativo-visivel-e-nenhuma-animac.mp4)

![Um dos planetas fotografados pela NASA que viram fundo do launcher](../../../imagens/ilustracao-launcher-tv-012-fundos-que-pesavam-a-gpu-so-o-ativo-visivel-e-nenhuma-animac.png)

*Imagem: NASA/STSCI (S.T.A.R.S), Public domain, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:Jupiter_OPAL_2024.png)).*

![Estrutura do projeto com a parte deste post em destaque: Fundos que pesavam a GPU: só o ativo visível e nenhuma animação contínua](../../../imagens/launcher-tv-012-fundos-que-pesavam-a-gpu-so-o-ativo-visivel-e-nenhuma-animac.png)

Este post é da série sobre o launcher que escrevi para a minha TV Samsung (Tizen 8.0, modelo de 2024), um app web empacotado como `.wgt` e instalado pelo modo desenvolvedor. O fundo mostra 5 fotos da NASA (Júpiter, Saturno, Terra, Sol e Plutão) montadas sobre céu estrelado. As imagens ficam em `fundos/`, as camadas ficam no `#fundo` do `index.html`, os pontinhos da foto atual em `#pontos`, e a troca automática a cada 30 s é feita pela função `ligaFotos()` em `main.js`. Na v1 a tela de Início rodava a 46 fps, com travadas de até 133 ms ao navegar com o controle, e o fundo aparecia duas vezes na lista do que travava: as 5 camadas eram compostas ao mesmo tempo, mesmo com só uma foto na tela, e havia uma animação contínua que mexia o fundo com ou sem tecla apertada.\
O que segue é teoria de como navegadores renderizam, não uma medição do motor da TV. A 60 fps o orçamento de cada quadro é $t_{quadro} = 1000/60 \approx 16{,}7$ ms. Cada camada visível entra no passo de composição de cada quadro, então com várias imagens de 1920×1080 empilhadas o compositor mistura várias superfícies grandes, mesmo que só a de cima apareça. Com uma animação que nunca para, esse custo se repete em todo quadro, e quando foco, brilho e anel entram por cima o quadro estoura. Uma travada de 133 ms dá $133/16{,}7 \approx 8$ quadros perdidos. Na v2 deixei visível só o fundo ativo, e as outras 4 camadas saem da composição. Removi a animação, e o movimento do fundo (o parallax da v1) passou a ser disparado só pela troca de foco entre os cartões. A troca a cada 30 s também para quando o launcher não está em primeiro plano.\
Medi na própria TV pelo DevTools remoto: `sdb shell 0 debug` com o ID do app abre a sessão e mostra a porta, encaminho com `sdb forward tcp:P tcp:P` e rodo `ferramentas/medir-fps.py P` enquanto navego. O Início foi de 46 para 58 fps, o menu e a grade de 30–37 para 52 fps, e a resposta por tecla caiu de até 233 ms para 17–50 ms. O problema é que a v2 trouxe cinco mudanças juntas (menu sem animar largura, telas trocadas por opacidade, anel de foco em camada própria e as duas do fundo), então esses números são do conjunto e não tenho o ganho isolado do fundo. O `ablacao.py` desliga um efeito por vez justamente para isso, mas esse resultado ainda não está registrado. Os números também são só da Samsung; o mesmo código roda numa LG com webOS 25, onde não medi. E o fundo ficou mais estático, foi a troca que fiz por fluidez.

---
`#Tizen` `#WebPerformance` `#CSS` `#SmartTV` `#Frontend`
