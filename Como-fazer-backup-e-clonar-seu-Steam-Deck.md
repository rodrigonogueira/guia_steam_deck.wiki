![image](https://github.com/rodrigonogueira/guia_steam_deck/assets/1234167/31a8a8df-afac-490e-a3b0-6bfebae54de9)

Se você gasta tanto tempo experimentando coisas e mexendo em seu Steam Deck quanto nós, você pode se deparar com um problema ocasional e, mais cedo ou mais tarde, precisar restaurar todo o seu sistema. Embora o SteamOS com Linux proponha várias maneiras de reparar seu sistema, algumas perderão seus dados. Ou talvez você tenha instalado um novo SSD em seu Steam Deck e queira mover os arquivos do antigo.

Para esses casos, e geralmente, para uso adequado, **você deseja fazer backup de seu Steam Deck**. Como está executando o Linux, fazer backup é muito fácil e existem vários métodos para diferentes necessidades. Mostraremos duas maneiras hoje.

Antes de começar, pegue uma unidade externa grande, [como SSD preferido](https://amzn.to/3SIgETa) (no momento em que escrevo, a opção de 1 TB está à venda). Um ponto óbvio a se fazer, talvez, mas se você quiser fazer backup de todo o sistema, ele precisa ser pelo menos tão grande quanto a unidade interna do Steam Deck.

# Duas maneiras de fazer backup do Steam Deck

## Fazendo backup dos dados do Steam Deck usando rsync

Usar o rysnc para fazer backup do seu Steam Deck é provavelmente a maneira mais rápida, mas você precisará usar o terminal. Mas não se preocupe; você só precisa copiar algumas linhas para executá-lo.

![image](https://github.com/rodrigonogueira/guia_steam_deck/assets/1234167/3db390c7-49ec-4cde-ad6f-0bb749e83ce1)

Antes de começar, precisamos preparar um disco rígido externo para o processo — usamos o drive integrado em nosso [dock JSAUX M.2](https://jsaux.com/products/m-2-docking-station-for-steam-deck-hb0604?sca_ref=2694999.xOQN5JlGM9).

1. No Steam Deck, vá para o modo desktop. Clique no ```botão Steam```, vá para ```Power``` e depois em ```Switch to Desktop```. Aguarde o Deck reiniciar.
2. No ```modo de área de trabalho```, clique no ```botão de menu``` e abra o ```KDE Partition Manager```. Conecte sua unidade externa e encontre-a na barra lateral.
3. Em nosso caso, a unidade estava visível como ```/dev/sda```. Aqui, clique na partição e exclua-a. Se isso não funcionar, porque o ponto de montagem tem um bloqueio, clique com o botão direito do mouse e desmonte a unidade primeiro.
4. Em seguida, clique em ```Nova tabela de partição```, escolha ```GPT``` e salve.
5. Clique na partição, depois em ```Novo``` e em ```Sistema de arquivos```, escolha ```ext4``` e dê um rótulo a ela, chamamos de ```jsaux```. Salve e, finalmente, clique em ```Aplicar```.
6. Agora, clique no botão de menu novamente e abra o ```Konsole```. Aqui, digite ```sudo chown deck /run/media/deck/jsaux``` e pressione enter. Substitua ```jsaux``` pelo nome que você deu à sua unidade, é claro.

Agora, você deve ter preparado sua unidade e montado adequadamente. Criamos uma pasta no local da unidade chamada ```backup```. Hora de fazer backup!

1. Se você fechou o terminal, abra o ```Konsole``` novamente. Em seguida, queremos fazer backup da ```pasta inicial```, pois tudo o que você precisa deve estar aqui.
2. Agora, digite ```sudo rsync -aAXv /home/deck /run/media/deck/jsaux/backup```. Substitua ```jsaux/backup``` pelo caminho para sua unidade e pasta. Aperte enter e deixe rodar.

Para restaurar seu sistema, você deve inverter as pastas de origem e destino: ```sudo rsync -aAXv /run/media/deck/jsaux/backup/deck /home/deck```.

(Com a opção ```-aAXv```, os arquivos são transferidos no modo de arquivamento para garantir que links simbólicos, permissões, dispositivos, propriedades, tempos de modificação, atributos estendidos e [ACLs](https://www.redhat.com/sysadmin/linux-access-control-lists) sejam preservados.)

Como o rsync é uma ferramenta incremental de cópia de arquivos, ele verificará apenas os dados que ainda não foram copiados. Portanto, é uma excelente ferramenta para sincronizar pastas. Você poderia, por exemplo, usá-lo para criar um backup em nuvem sincronizado com um serviço de armazenamento em nuvem como o [Backblaze B2](https://www.backblaze.com/b2/cloud-storage.html), que é um dos nossos serviços favoritos.