# App Android em WebView com a mesma origem dentro e fora de casa

**Projeto:** Sukuna · **Data:** 13/12/2026 · **Série:** parte 12

[▶ Ver a animação](../../../videos/sukuna-012-app-android-em-webview-que-mantem-a-mesma-origem-dentro-e-fo.mp4)

![O app do Sukuna é uma WebView Android que nunca troca de origem](../../../imagens/ilustracao-sukuna-012-app-android-em-webview-que-mantem-a-mesma-origem-dentro-e-fo.png)

*Imagem: Joydeep, CC BY-SA 3.0, via Wikimedia Commons ([fonte](https://commons.wikimedia.org/wiki/File:Samsung_galaxy_young.jpg)).*

![Estrutura do projeto com a parte deste post em destaque: App Android em WebView com a mesma origem dentro e fora de casa](../../../imagens/sukuna-012-app-android-em-webview-que-mantem-a-mesma-origem-dentro-e-fo.png)

O Sukuna é o meu catálogo pessoal de 1000 títulos (650 filmes e 350 séries), com a interface servida por um container no meu servidor e sem servidor de contas. Minha lista, Já vi, notas em estrelas, diário, anotações, os links pessoais em `eu.links` e o estado das séries ficam no `localStorage`. Só que eu abro o site por dois endereços, o de casa e o do servidor no Tailscale, e o `localStorage` é isolado por origem, que é a tripla $(\text{esquema}, \text{host}, \text{porta})$. Pela teoria, se $o_{\text{casa}} \neq o_{\text{remoto}}$, os dois armazenamentos não têm nada em comum, e o que eu marcasse em casa não aparecia quando abrisse o site de fora.\
O app fica em `App/` e é uma cópia enxuta do app do Dragon (o Jellyfin do servidor), só com a WebView e sem o player. A WebView carrega a página sempre pelo endereço de casa, então para o JavaScript do Sukuna a origem é sempre essa. Quando esse endereço não está acessível, o app busca cada arquivo pelo endereço do servidor no Tailscale e entrega a resposta à WebView como se fosse a do endereço de casa. Com a origem fixa, a lista, os links e o diário no `localStorage` são os mesmos dentro e fora de casa. Endereços externos, como IMDb e Letterboxd, não abrem dentro do app e vão para o navegador do sistema. O ícone é o `static/icone-512.png` do site sobre o vermelho do ícone.\
O APK fica na pasta que o container já serve direto do disco, e o QR code em `App/QR Sukuna.png` aponta para ele. Para atualizar, edito `App/src`, subo o `versionCode` no `App/AndroidManifest.xml`, rodo `sh App/compilar.sh` e copio o `App/Sukuna.apk` com `scp` para a pasta servida, sem reiniciar o container. O Android só oferece a atualização se o `versionCode` subir, e o APK tem de ser assinado sempre com a mesma keystore, que fica fora do repositório. Na parte web o ciclo é parecido: quando mudo `app.js` ou `estilo.css`, troco a versão `CACHE` do `sw.js` para o navegador buscar os arquivos novos. Ficaram duas limitações. O Exportar gera o JSON e o CSV do Letterboxd como download de blob, que a WebView não salva, então a exportação ainda é feita pelo navegador. E os dados continuam só no aparelho: o app resolve a diferença de origem entre casa e rua, mas para levar tudo a outro dispositivo eu dependo do Exportar/Importar no navegador.

---
`#Android` `#WebView` `#localStorage` `#Tailscale` `#WebDev`
