# Renovação automática da sessão de Developer Mode na LG (webOS)

**Projeto:** Launcher para Smart TV · **Data:** 22/12/2026 · **Série:** parte 20

[▶ Ver a animação](../../../videos/launcher-tv-020-renovacao-automatica-da-sessao-de-developer-mode-da-lg.mp4)

![Dois limiares, 720 h e 72 h, decidem quando renovar sem interromper a TV](../../../imagens/ilustracao-launcher-tv-020-renovacao-automatica-da-sessao-de-developer-mode-da-lg.png)

![Estrutura do projeto com a parte deste post em destaque: Renovação automática da sessão de Developer Mode na LG (webOS)](../../../imagens/launcher-tv-020-renovacao-automatica-da-sessao-de-developer-mode-da-lg.png)

O launcher que fiz para Smart TV é um app web em HTML/JavaScript. Ele foi feito primeiro para uma Samsung com Tizen e depois empacotado como `.ipk` para a LG, com o mesmo código. Na Samsung o limite é o certificado, que vale 1 ano. Na LG 75QNED73ASA (webOS 25) o limite é a sessão de Developer Mode, que tem prazo. Quando instalei o launcher, ela estava em 999 h, e ao renovar volta a 1000 h, o que dá $1000\ \text{h} \approx 41{,}7$ dias. Se ninguém renova, o prazo acaba e o launcher instalado em modo desenvolvedor deixa de estar disponível.\
Aí escrevi o `renovar-dev-lg.sh`, que roda de hora em hora e compara o tempo restante com dois limiares: 30 dias ($720$ h) e 3 dias ($72$ h). Com 720 h ou mais, ele não faz nada. Entre 720 h e 72 h, só renova se a TV estiver no launcher ou no Home, e a sessão volta a 1000 h sem interromper o uso. Abaixo de 72 h, ele guarda qual app está na frente, renova de qualquer jeito e reabre esse app. Cada execução fica registrada em `renovar-dev-lg.log`. A renovação forçada é o último recurso. Com uma verificação por hora, a janela sem interrupção tem $N = 720 - 72 = 648$ verificações, e a forçada só acontece se nenhuma dessas 648 pegou a TV no launcher ou no Home. Depois de renovar, a sessão precisa cair 280 h, cerca de 11,7 dias, até entrar de novo na janela de 30 dias.\
No começo o script ficou só no notebook, em `~/LauncherTV/servidor/`, agendado pelo `renovar-dev-lg.timer` do systemd. O problema é que, com o notebook desligado, a renovação não acontecia. Então rodei `instalar-renovar-lg.sh` para colocar a mesma renovação no servidor CasaOS que fica ligado em casa. Lá ela roda por cron no minuto 17 de cada hora e grava em `~/.local/state/renovar-dev-lg.log`. O vigia que abre o launcher quando a TV liga roda no mesmo servidor, com log próprio. Ainda fica coisa em aberto. O notebook e o servidor rodam o mesmo script, e não registrei se há coordenação quando os dois encontram a sessão abaixo do limiar na mesma hora. A renovação forçada troca de app durante o uso. E o ciclo ainda não fechou: instalei com a sessão perto de 1000 h, e a regra de 3 dias nunca rodou na TV. Se o servidor e o notebook ficarem desligados por mais tempo que o prazo restante, a sessão expira e preciso ligar o Developer Mode de novo. O próximo passo é acompanhar os dois logs na primeira passagem pela janela de 30 dias.

---
`#webOS` `#SmartTV` `#Automacao` `#cron` `#systemd`
