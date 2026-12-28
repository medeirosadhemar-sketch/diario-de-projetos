# Por que um histórico da área de transferência no Wayland precisa rodar dentro do GNOME Shell

**Projeto:** Extensão GNOME de área de transferência · **Data:** 28/12/2026 · **Série:** parte 1

[▶ Ver a animação](../../../videos/area-transferencia-001-por-que-um-historico-da-area-de-transferencia-no-wayland-pre.mp4)

![O caminho de uma cópia no Wayland e por que o histórico virou extensão](../../../imagens/ilustracao-area-transferencia-001-por-que-um-historico-da-area-de-transferencia-no-wayland-pre.png)

![Estrutura do projeto com a parte deste post em destaque: Por que um histórico da área de transferência no Wayland precisa rodar dentro do GNOME Shell](../../../imagens/area-transferencia-001-por-que-um-historico-da-area-de-transferencia-no-wayland-pre.png)

![Figura do projeto](../../../imagens/area-transferencia-001-por-que-um-historico-da-area-de-transferencia-no-wayland-pre.png)

Fiz uma extensão de área de transferência para o GNOME Shell 46 (Zorin OS 18, sessão Wayland) que copia a ideia do Win+V do Windows: o Super+V abre um painel perto do ponteiro do mouse com o que foi copiado antes. O painel era a parte fácil. O difícil era ver cada cópia na hora em que ela acontece, em qualquer janela. No X11 a seleção `CLIPBOARD` pertence a uma janela, e qualquer cliente conectado ao servidor X pode pedir o conteúdo dela a qualquer momento. Por isso um gerenciador de área de transferência podia ser um processo comum. No Wayland quem faz a mediação é o compositor. O cliente oferece os dados por um `wl_data_source`, e o compositor anuncia a seleção por `wl_data_device.selection` só ao cliente com foco do teclado. Um aplicativo em segundo plano não recebe esse anúncio e não serve como histórico. Isso é proposital, para impedir que programas leiam senhas em silêncio.\
No GNOME o compositor é o próprio Shell (Mutter mais a camada em JavaScript). As extensões são carregadas no mesmo processo e têm o mesmo acesso, por isso acabei fazendo uma extensão. O `extensao/extension.js` concentra tudo o que precisa desse acesso: capturar a cópia, manter a lista e desenhar o painel. O `prefs.js` roda separado, na janela de preferências, e só mexe nas configurações: atalho, quantidade, colar direto e guardar ao reiniciar. Essas configurações ficam em `extensao/schemas/`, e o visual escuro com cartões fica no `stylesheet.css`. O `instalar.sh` copia a extensão para a pasta de extensões do usuário e a liga, e o histórico fica salvo em `~/.local/share/area-transferencia/`.\
Isso tem preço. Uma exceção mal tratada ou um laço pesado no `extension.js` afeta o Shell inteiro, porque tudo roda no mesmo processo da área de trabalho. No X11 dava para reiniciar o Shell sem fechar a sessão. No Wayland o Shell é o compositor, e reiniciá-lo derruba a sessão. A extensão só carrega no login, então meu ciclo virou rodar `./instalar.sh`, sair e entrar de novo. Como ela vê tudo, ignora o que o KeePassXC e outros gerenciadores marcam como senha. Em 07/11/2026 testei a extensão num GNOME 46 isolado, sem tela. Funcionaram a captura de texto, imagem e arquivos, os repetidos, fixar, buscar, limpar, copiar de volta, salvar fixados e devolver o atalho. Ainda falta confirmar o carregamento no login de uma sessão real e testar o colar direto num programa de verdade, porque no teste não havia janela aberta. A extensão também depende da API interna do GNOME Shell 46, e versões novas podem exigir ajustes.

---
`#Wayland` `#GNOME` `#Linux` `#GJS` `#JavaScript`
