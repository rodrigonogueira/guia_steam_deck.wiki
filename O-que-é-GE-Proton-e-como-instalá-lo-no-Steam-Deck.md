![image](https://github.com/rodrigonogueira/guia_steam_deck/assets/1234167/b6eeb52a-866a-47f2-9583-a95f8cdf64ad)
O Steam Deck é um PC Linux e provavelmente sua primeira incursão no mundo deste sistema operacional.

Como muitos jogos são desenvolvidos primeiro para PCs com Windows, às vezes você encontra um jogo que não possui uma versão nativa do Linux. Nesses casos, o Steam Deck usa algo chamado Proton.

O Proton é uma camada de compatibilidade incorporada ao Steam Deck que faz com que os jogos somente para Windows sejam executados no Linux. Ele diz ao seu jogo: “ei, este é um PC com Windows” e falsifica o que for necessário para fazer os jogos rodarem. A Valve, com a ajuda do Codeweavers, pode até fazer ajustes específicos no Proton para fazer com que os jogos [às vezes funcionem melhor no Linux do que nativamente no Windows](https://www.techradar.com/news/steam-deck-plays-elden-ring-better-than-a-dollar5000-pc-thanks-to-valve).

Mas, às vezes, a Valve não pode mexer em certas partes de um jogo devido a acordos de licenciamento. É aqui que o GE-Proton (GE significa Glorious Eggroll) entra em jogo.

O GE-Proton (também conhecido como Proton-GE, [seu nome antigo](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton7-1)) é basicamente a vanguarda do desenvolvimento do Proton e, usando as correções mencionadas acima, a Valve pode não ser capaz de incluir. O uso do GE-Proton pode corrigir isso se um jogo não for executado com nenhuma das versões oficiais do Proton.

Veja como instalá-lo (você pode encontrar o [guia oficial aqui](https://github.com/AUNaseef/protonup)):

## Como instalar o GE-Proton

1. No Steam Deck, vá para o modo desktop. Clique no ```botão Steam```, vá para ```Power``` e depois em ```Switch to Desktop```. Aguarde o Deck reiniciar.
2. No modo de área de trabalho, abra o ```Discover```. Você o encontra clicando no ```botão de menu```.
3. Procure por um aplicativo chamado ```ProtonUp Qt```. (Se o teclado não aparecer, clique no ```botão Steam + botão X```) Instale o aplicativo.
4. Abra o ```ProtonUp Qt```. Aqui, clique em ```Add version``` e escolha a versão mais recente do Proton-GE. Clique em instalar.
5. Volte para o ```gaming mode/modo de jogo```.
6. Aqui, procure o jogo com o qual você está tendo problemas. Clique no pequeno ```ícone de engrenagem```, navegue até ```Propriedades...``` e, em seguida, ```Compatibilidade```.
7. Marque ```Forçar o uso de uma ferramenta de compatibilidade específica do Steam Play``` e escolha ```GE-Proton```.

E é isso.

Volte ocasionalmente para o modo de área de trabalho para instalar versões mais recentes do ```GE-Proton``` por meio do ```ProtonUp QT```. Cinco novas versões foram lançadas desde a última vez que o instalei até escrever este tutorial.