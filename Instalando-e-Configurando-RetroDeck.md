![image](https://github.com/rodrigonogueira/guia_steam_deck/assets/1234167/8c282866-a0f4-4a32-9a1b-f4284765ea84)

Um dos encantos dos dispositivos de jogos modernos é sua capacidade de emular dispositivos de jogos antigos e jogar jogos antigos - geralmente com uma qualidade melhor do que era possível no passado.

E para muitos - inclusive eu - o Steam Deck é o dispositivo de emulação perfeito para emular jogos antigos como Nintendo, Sony, Sega e Co. Diferentes testes da comunidade mostraram que o Steam Deck pode emular a maioria dos jogos de PlayStation 3 e até PlayStation 4(embora com algum problema).

Para tornar isso possível, você precisa instalar diferentes aplicativos de emulação como RetroArch, Cemu, Yuzu e mais por plataforma que deseja jogar. Porem existe um método para executar todos os vários emuladores com um único "programa" que é o RetroDeck.

# Como Instalar RetroDeck

## Etapa 1: vá para o modo de área de trabalho
- Colocar o Steam Deck no Modo Desktop ```Botão Steam``` > ```Power``` > ```Switch to Desktop Mode```

## Etapa 2: instalar a partir do Discover

- Abra o aplicativo ```Discover```.
*NOTA: Dependendo do idioma que você definiu no modo Desktop, seu aplicativo Discover pode ter um nome diferente.*
- Dentro do ```Discover```, procure por ```RetroDECK``` e pressione o botão de instalação.
- Após a conclusão da instalação, inicie o ```RetroDECK``` no Discover ou no menu do programa em ```Jogos > RetroDECK```.
- Siga as instruções de configuração inicial e ```escolha``` onde o RetroDECK deve criar as pastas roms ```Internal``` ou ```SDCard```.
```Abra o Steam``` ainda no modo desktop.
- Dentro do Steam, vá para a guia Jogos, ```pressione Adicionar jogo não Steam à minha biblioteca``` e selecione ```RetroDECK``` para adicioná-lo à sua biblioteca.
- Depois disso, você pode ver o RetroDECK no ```modo de jogo``` do Steam Deck depois de retornar a ele do modo de área de trabalho.

## Etapa 3: configurar o layout oficial do controlador
- Volte para o ```modo de jogo``` pressionando o ícone de retorno ao modo de jogo na área de trabalho.
- Vá para ```RetroDECK``` no Steam Grid em Library > Non-Steam
- Pressione o ```ícone do controle```
- Vá para ```Controller Layouts e pressione Templates```
- Adicione o layout para RetroDECK chamado ```RetroDECK: Layout oficial``` com um número de versão.
- Agora você pode usar o RetroDECK e está pronto para preencher com ROMS.
*NOTA: Para alguns emuladores você precisa adicionar as BIOS ao RetroDECK.

# Nintendo Switch: Yuzu

## Onde colocar os jogos?
Os jogos do switch devem ser colocados no diretório ```retrodeck/roms/switch/```.
Os jogos podem vir em vários formatos diferentes: ```XCI``` ```NSP``` ```NCA``` ```NSO``` ```NRO```.

## Onde eu coloco os arquivos do BIOS?
Yuzu precisa dos arquivos de chave ```prod.keys```, ```title.keys``` e os ```arquivos de firmware``` nos seguintes diretórios:

Baixe as Keys(chaves) no link criptografado abaixo:

Keys: 16.0.3 ```aHR0cHM6Ly9hbm9uZmlsZXMuY29tL0cxczVoM3Q1ejkvS2V5c18xNl8wXzNfN3o=```

Coloque os arquivos na pasta Keys: ```~/retrodeck/bios/switch/keys```

Baixe o Firmware no link criptografado abaixo:

Firmware: ```aHR0cHM6Ly9kYXJ0aHN0ZXJuaWUubmV0L3N3aXRjaC1maXJtd2FyZXMv```

Extraia todo conteúdo do Firmware dentro da pasta registered: ```~/retrodeck/bios/switch/registered```

*Nota: Os links estão criptografado então utilize algum site ou programa para mostrar o link real como por exemplo https://www.base64decode.org/ *

# Playstation 3: RPCS3

## Onde colocar os jogos?
Os jogos PS3 vêm como um diretório rip Blu-ray (pasta) com vários arquivos diferentes.

Os jogos PS3 devem ser colocados no diretório ```retrodeck/roms/ps3/.```

## Como: Instalar o firmware PS3UPDAT.PUP

- Baixe o firmware PS3 mais recente ```PS3UPDAT.PUP``` da Sony [aqui](https://www.playstation.com/en-us/support/hardware/ps3/system-software/)
- Abra o ```RetroDECK``` -> ```Tools``` -> ```Advanced``` -> ```RPCS3```.
- Na interface RPCS3, navegue até ```File``` -> ```Install firmware```.
- No navegador de arquivos, navegue e selecione o arquivo ```PS3UPDAT.PUP```.
- O firmware agora deve ser instalado.