![image](https://github.com/rodrigonogueira/guia_steam_deck/assets/1234167/94b244ab-863e-4449-a297-9fbcff0c0148)

Você pode seguir meus guias para instalar hacks e ajustes ao pé da letra e ainda assim ficar insatisfeito com o resultado. Seja porque você não gostou do que um ajuste fez no seu Deck, ou não teve sorte e algo deu errado. (Ou porque você instalou o Windows e não está se arrependendo.)

Felizmente, restaurar o steamOS e redefinir o Steam Deck não é muito complicado. Obviamente, este guia também é para você, se decidir atualizar seu SSD.

Antes de iniciar o processo de recuperação, você precisa de algumas coisas: uma chave USB com no mínimo 8 GB (de preferência uma com USB-C e USB-A [como este](https://amzn.to/3K4SnDY)) e um dock USB-C se você tiver USB-A thumb drives ([este é o que usei com sucesso com o Deck](https://amzn.to/3QCGPKJ)).

Agora vamos ao guia:

1. Baixe a imagem de recuperação [deste link](https://store.steampowered.com/steamos/download/?ver=steamdeck&%3Bsnr) (inicia o download imediatamente).
2. Prepare a chave USB. Dependendo do sistema operacional, siga um dos guias abaixo:
- ```Windows:``` baixe e execute o [Rufus](https://rufus.ie/en/). Selecione o arquivo de recuperação e grave-o em sua unidade. Você não precisa alterar nenhuma das configurações. Lembre-se de que o Rufus formatará o pen drive.
- ```macOS:``` baixe e execute o [Balena Etcher](https://www.balena.io/etcher/). Selecione o arquivo de recuperação e grave-o em sua unidade. Lembre-se de que o Etcher formatará o pen drive.
- ```Linux:``` No Linux, você também pode usar o [Balena Etcher](https://www.balena.io/etcher/). Selecione o arquivo de recuperação e grave-o em sua unidade. Lembre-se de que o Etcher formatará o pen drive.
3. Conecte seu pen drive ao Steam Deck.
4. Desligue o Steam Deck. Clique no ```botão Steam```, vá até ```Power``` e depois ```Desligar```. Se estiver congelado, segure o ```botão Power``` até que o deck esteja desligado.
5. Com o Deck desligado, mantenha pressionado o ```botão Diminuir volume``` e clique no ```botão Liga/Desliga```. Quando ouvir o toque, solte o ```botão Diminuir volume```.
6. Agora você está no ```gerenciador de inicialização```. Aqui, ```escolha EFI USB Device```.
7. O Steam Deck inicializará em um ambiente de área de trabalho - isso pode levar até um minuto. Você pode navegar aqui usando os trackpads e o gatilho R2.
8. Você tem várias opções agora, dependendo do que deseja fazer:
- ```Refazer a imagem do Steam Deck:``` Isso é equivalente a uma redefinição de fábrica. Todos, e repito todos os dados, serão apagados e substituídos pelo SteamOS padrão. Novamente, todos os dados serão apagados! Este é o que você deseja usar ao substituir os SSDs.
- ```Limpar dados do usuário local:``` esta opção remove todos os dados do usuário, sejam jogos, configurações do sistema ou conteúdo pessoal. O SteamOS não será tocado, mas seus arquivos desapareceram de qualquer maneira.
- ```Reinstalar o Steam OS:``` Isso reinstalará o SteamOS sem tocar em seus jogos ou conteúdo pessoal. No entanto, nem sempre é certo que seus dados pessoais permaneçam, eles podem ser perdidos de qualquer maneira.
- ```Ferramentas de recuperação:``` As ferramentas de recuperação permitem que você faça alterações na partição de inicialização do Steam Deck.

**É isso.** Se você seguiu este guia e dependendo da opção escolhida na etapa 8, seu Steam Deck deve estar totalmente funcional novamente.