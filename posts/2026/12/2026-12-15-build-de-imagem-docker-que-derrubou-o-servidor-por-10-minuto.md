# Build de imagem Docker que derrubou o servidor por 10 minutos

**Projeto:** Dragon · **Data:** 15/12/2026 · **Série:** parte 18

[▶ Ver a animação](../../../videos/dragon-018-build-de-imagem-docker-que-derrubou-o-servidor-por-10-minuto.mp4)

![A memória que um docker build esgotou no servidor de casa](../../../imagens/ilustracao-dragon-018-build-de-imagem-docker-que-derrubou-o-servidor-por-10-minuto.png)

*Imagem: ElooKoN, CC BY-SA 4.0, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:RAM_Module_(SDRAM-DDR4).jpg)).*

![Estrutura do projeto com a parte deste post em destaque: Build de imagem Docker que derrubou o servidor por 10 minutos](../../../imagens/dragon-018-build-de-imagem-docker-que-derrubou-o-servidor-por-10-minuto.png)

No dia 04/11 rodei o `Busca/atualizar.sh`, que reconstrói a imagem Docker do Dragon Busca no próprio servidor de casa, o mesmo que roda o Jellyfin, e com ele em uso normal. O Dragon Busca é um serviço à parte do Dragon: o `Busca/app.py` é um servidor FastAPI que conversa com a API do Jellyfin e com o Deezer e grava tags com `mutagen`, e a pasta `Busca/static/` tem o `index.html`, `partes.js`, `blocos.js` e os arquivos de acabamento e submenus. Ele roda no container `dragon-busca`, com um container auxiliar ao lado. A RAM acabou, a swap foi a 100%, o load average chegou a 54 e SSH e Jellyfin ficaram uns 10 minutos sem responder. Não medi qual etapa do build segurou mais memória, então não aponto causa dentro dele. A carga alta se explica pela teoria: no Linux o load conta tarefas executáveis e também as em espera não interrompível (estado `D`), que é quem aguarda página voltar da swap. Para a janela de 1 minuto, amostrada a cada 5 s, $L_t = L_{t-5s}e^{-5/60} + n_t(1-e^{-5/60})$, e com a memória esgotada $n_t$ cresce mesmo com a CPU parada. Uma carga de 54 aí indica fila de I/O de swap, o que combina com o SSH travado.\
Aí mudei o fluxo. Se a mudança é só em `app.py` ou em `static/`, faço `docker cp` dos arquivos para dentro do container e `docker restart dragon-busca`, que só para e sobe o processo no mesmo container, sem baixar camada nem instalar dependência. Mais tarde o `Busca/publicar-flutter.sh` passou a fazer isso sozinho. O `atualizar.sh` ficou para quando a imagem precisa mudar, e só sem varredura da biblioteca do Jellyfin e sem envio de músicas em andamento. Anotei também uma regra: nada de `pkill -f` com o padrão escrito no próprio comando. Com `-f` o padrão é comparado com a linha de comando inteira, e num `bash -c 'pkill -f app.py'` o próprio shell casa com o padrão e pode ser morto.\
O problema é que o `docker cp` grava na camada gravável do container, não na imagem. Se o container for recriado, volta o código antigo. Já tive imagem e container divergindo por um plugin instalado com `pip` no container rodando; ele está no `requirements.txt` e entra no próximo rebuild, mas até lá a imagem não reflete o que roda. E o build ainda acontece no servidor. Ainda quero medir o pico de memória de um rebuild com o servidor ocioso e avaliar construir a imagem fora dele.

---
`#Docker` `#Linux` `#SelfHosting` `#DevOps` `#Jellyfin`
