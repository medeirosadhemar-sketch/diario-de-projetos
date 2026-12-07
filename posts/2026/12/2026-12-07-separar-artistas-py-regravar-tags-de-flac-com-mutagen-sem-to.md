# separar-artistas.py: regravar tags de FLAC com mutagen sem tocar no áudio

**Projeto:** Dragon · **Data:** 07/12/2026 · **Série:** parte 16

[▶ Ver a animação](../../../videos/dragon-016-separar-artistas-py-regravar-tags-de-flac-com-mutagen-sem-to.mp4)

![Regravar ARTIST e ALBUMARTIST e conferir o áudio pelo MD5 das amostras](../../../imagens/ilustracao-dragon-016-separar-artistas-py-regravar-tags-de-flac-com-mutagen-sem-to.png)

![Estrutura do projeto com a parte deste post em destaque: separar-artistas.py: regravar tags de FLAC com mutagen sem tocar no áudio](../../../imagens/dragon-016-separar-artistas-py-regravar-tags-de-flac-com-mutagen-sem-to.png)

Uma faixa tinha `ARTIST` e `album_artist` iguais a `Mc Livinho; Rennan da Penha` e aparecia no Dragon, meu app de música montado sobre o Jellyfin, como um artista só. O `;` já estava em `CustomTagDelimiters`, junto com `/`, `|` e `\`, e um refresh completo dos metadados não separou os nomes. Esse diagnóstico fica para outro post. Aí resolvi regravar as tags na origem. Eu tinha anotado fazer isso com `metaflac`, mas acabei escrevendo o `Ferramentas/separar-artistas.py` em Python com o `mutagen`, instalado num venv com `python3 -m venv venv && venv/bin/pip install mutagen`.\
A verificação se apoia no formato. Esta parte é teoria do FLAC e não depende do script. O arquivo começa com a assinatura `fLaC`, segue com uma sequência de blocos de metadados e só depois vêm os quadros de áudio. As tags ficam no bloco `VORBIS_COMMENT` como pares `CAMPO=valor`, e o mesmo campo pode aparecer mais de uma vez. É assim que o formato representa vários artistas. A troca que o script faz é passar de `ARTIST=Mc Livinho; Rennan da Penha` para duas entradas, `ARTIST=Mc Livinho` e `ARTIST=Rennan da Penha`, e o mesmo em `ALBUMARTIST`. O bloco `STREAMINFO` guarda um MD5 de 128 bits das amostras decodificadas. Então, se o áudio não mudou, vale $\mathrm{MD5}(\text{amostras}_{\text{antes}}) = \mathrm{MD5}(\text{amostras}_{\text{depois}})$. Já o hash do arquivo inteiro muda, porque o bloco de comentários muda de tamanho e de conteúdo, e por isso ele não serve para essa conferência.\
Na prática, `venv/bin/python separar-artistas.py ~/Música` só lista o que seria trocado, e com `--gravar` ele escreve nos arquivos. Antes de gravar, as tags antigas ficam em `~/Música/tags-antigas.json`, o que permite restaurar os valores sem depender de outra cópia dos arquivos. O script roda na cópia local, não no servidor, cuja pasta está montada no Jellyfin como somente leitura. Depois mando os arquivos alterados para o servidor e atualizo os metadados com substituir todos, para o Jellyfin reler as tags em vez de manter o que já tinha. Na faixa Hoje Eu Vou Parar Na Gaiola deu certo: dois artistas no Jellyfin e o MD5 do áudio idêntico ao de antes. Só que foi uma faixa de uma biblioteca de 915. A comparação em lote, usando o JSON como lista dos arquivos alterados, eu ainda não fiz. O script também só trata FLAC, então as faixas em Opus gravadas pelo Dragon Busca ficam de fora. E ele depende do `;`, sem cobrir formatos como feat. ou &.

---
`#Python` `#FLAC` `#mutagen` `#Jellyfin` `#Metadata`
