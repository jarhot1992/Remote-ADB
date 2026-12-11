<a id="faq"></a>

# Perguntas frequentes

[README](../../../README.md) · [Centro de ajuda](README.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Categorias de perguntas frequentes

- [Ligação e emparelhamento](#faq-group-connection-and-pairing)
- [Problemas de ligação](#faq-group-connection-troubleshooting)
- [Problemas com a aplicação e as ferramentas](#faq-group-app-and-tool-troubleshooting)
- [Comandos e permissões](#faq-group-commands-and-permissions)
- [Recuperação de dados](#faq-group-data-recovery)
- [Funções e aprendizagem](#faq-group-features-and-learning)
- [Privacidade e segurança](#faq-group-privacy-and-security)

[Restrições de depuração por dispositivo](device-debugging-restrictions.md)

Encontre os passos para resolver problemas de depuração pelo modelo Android ou pelo aviso apresentado: depuração USB ou sem fios ausente, emparelhamento sem ligação, interrupções e falta de permissão.

<a id="faq-group-connection-and-pairing"></a>

## Ligação e emparelhamento

<a id="faq-connection-methods"></a>

### A que dispositivo pretende ligar?

No adb toolbox, abra «Dispositivos → Adicionar novo dispositivo». Para ligar ao telemóvel onde está a executar o adb toolbox, escolha «Ligação local». Para outro dispositivo, escolha «Ligação remota». Se optar por ativar a depuração sem fios pelo computador, prepare um computador e um cabo USB que transfira ficheiros.

#### Ligar o próprio telemóvel · Ligação local

Abra o adb toolbox e escolha «Ligação local» em «Adicionar novo dispositivo».

[Ligar o próprio telemóvel](local-connection.md#section-1)

##### Shizuku · Recomendado

Para telemóveis com Android 11 ou posterior que suportam depuração sem fios. Abra a janela de emparelhamento, puxe o painel de notificações e introduza o código, sem utilizar um computador.

[Vídeo de emparelhamento sem fios no próprio telemóvel](https://youtube.com/shorts/5k7PbHxuu_8)

##### Método universal

Introduza o endereço e a porta deste telemóvel. Para emparelhar manualmente, utilize o ecrã dividido para manter a janela do código aberta.

[Vídeo de ligação local pelo método universal](https://youtube.com/shorts/ePioznkFEVg)

##### Método pelo terminal

Introduza um comando ADB no terminal do toolbox para ligar ao próprio telemóvel.

[Vídeo de ligação local pelo terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Ligar outro dispositivo · Ligação remota

Para ligar outro telemóvel, tablet ou uma Android TV, coloque primeiro os dois dispositivos na mesma rede Wi-Fi. Para um sistema de automóvel que suporte depuração pela rede, siga o tutorial do automóvel para o ligar ao ponto de acesso do telemóvel.

[Ligar outro telemóvel ou tablet](remote-connection.md#section-1)

[Ligar uma Android TV ou TV box](android-tv.md#section-1)

[Ligar um sistema Android de automóvel](automotive.md#section-1)

##### Método universal · Recomendado

Introduza primeiro o endereço e a porta de ligação do outro dispositivo. Se precisar de emparelhar, preencha também a porta e o código de emparelhamento.

[Vídeo de ligação remota pelo método universal](https://youtube.com/shorts/zF-EuqXL35c)

##### Método pelo terminal

Introduza um comando ADB no terminal do toolbox para ligar a outro dispositivo.

[Vídeo de ligação remota pelo terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Ativar a depuração sem fios pelo computador

Se o telemóvel suporta ADB e permite ativar a depuração USB, pode utilizar o computador para ativar a depuração sem fios no Android 5.0 ou posterior. Isto também se aplica ao Android 11 ou posterior. Ative a depuração USB e ligue ao computador com um cabo USB que transfira ficheiros. Toque em «Permitir» quando o telemóvel pedir autorização. Espere que o computador confirme a ativação, retire o cabo e ligue pelo «Método universal» do adb toolbox. Para ligar um telemóvel com Android 5 ou 6, utilize o adb toolbox noutro telemóvel com Android 7.0 ou posterior.

[Passos para ativar a depuração sem fios pelo computador](open-wireless-debugging.md#download)

**Porta de emparelhamento e porta de ligação**: a porta e o código de emparelhamento estão na janela «Emparelhar dispositivo com código de emparelhamento». Ao utilizar a depuração sem fios do sistema, o IP e a porta de ligação estão na página principal de «Depuração sem fios». Preencha os campos correspondentes a cada operação; não introduza a porta de emparelhamento no campo da porta de ligação.

**Não encontra a depuração sem fios**: procure a opção em «Opções de programador». Se o telemóvel não tiver a opção, pode ativar pelo computador. Para uma televisão, confirme no tutorial de Android TV se suporta depuração pela rede.

**Emparelhado, mas sem ligação**: na depuração sem fios do sistema, confirme que a opção continua ativa e consulte novamente a porta de ligação na página principal. Para outro dispositivo, ligue ambos à mesma rede Wi-Fi. Se uma rede de convidados impedir a comunicação, experimente uma rede Wi-Fi normal.

<a id="faq-connection-setup"></a>

### O que é necessário preparar antes de ligar um dispositivo?

Procure primeiro «Depuração sem fios» no dispositivo de destino. Para outro telemóvel, tablet ou uma televisão, ligue ambos à mesma rede Wi-Fi. Se o sistema do automóvel utilizar o ponto de acesso do telemóvel, siga o tutorial do automóvel.

**Emparelhar sem computador**: o telemóvel precisa de Android 11 ou posterior e da opção «Depuração sem fios». Ligue primeiro ao Wi-Fi e depois ative a depuração sem fios.

Para o próprio telemóvel, consulte os [passos para ativar a depuração sem fios](local-connection.md#section-1).

Para outro telemóvel ou tablet, consulte as [definições de depuração do outro telemóvel](remote-connection.md#section-1).

**Ativar pelo computador**: prepare um computador e um cabo USB que transfira ficheiros. Pode experimentar este método em telemóveis com Android 5.0 ou posterior que suportam ADB.

Siga primeiro os [passos de ativação da depuração USB no telemóvel](open-wireless-debugging.md#prepare-phone) para ligar e autorizar o computador. Depois, ative a depuração sem fios pela aplicação do computador. Quando a ativação for concluída, introduza o endereço e a porta conforme os [passos de ligação no adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Televisão ou sistema de automóvel**: confirme primeiro que o dispositivo disponibiliza depuração ADB e siga os passos para esse tipo de dispositivo. Ter uma opção de depuração USB não significa que já pode ligar sem fios.

[Ligar uma Android TV](android-tv.md#section-1)

[Ligar um dispositivo Android de automóvel](automotive.md)

<a id="faq-local-connection"></a>

### Como ligar o próprio telemóvel?

Num telemóvel com Android 5.0 ou posterior que suporta ADB, pode utilizar o computador para ativar a porta fixa 5555 e ligar sem código de emparelhamento. Este método também funciona no Android 11 ou posterior. Se o telemóvel tiver «Depuração sem fios» nas definições, também pode emparelhar diretamente nele.

#### Sem computador: se o telemóvel suporta depuração sem fios

1. Abra a página «Dispositivos» do adb toolbox e toque em «Adicionar novo dispositivo».
2. Escolha «Ligação local → Shizuku» e toque em «Continuar».

Para ativar a depuração, autorizar e introduzir o código, siga os passos completos de [ligação ao próprio telemóvel](local-connection.md).

**Ativar pelo computador**: siga primeiro os [passos de ativação pelo computador](open-wireless-debugging.md#download). Depois de ativar, no Android 7.0 ou posterior pode seguir os [passos de ligação local](open-wireless-debugging.md#connect-own-phone). Os telemóveis com Android 5 ou 6 exigem uma [ligação remota a partir de outro telemóvel](open-wireless-debugging.md#connect-another-phone).

Se o telemóvel já está emparelhado, mas não liga, consulte «Modo de emparelhamento» ou «Modo sem fios TCP/IP» abaixo do nome em «Dispositivos» e siga os [passos para voltar a ligar o próprio telemóvel](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Como ligar o próprio telemóvel sem computador?

Os telemóveis com Android 11 ou posterior e depuração sem fios podem ligar sem computador.

1. Ligue primeiro o telemóvel ao Wi-Fi.
2. Conclua o emparelhamento seguindo [Ligar o próprio telemóvel](local-connection.md).

No Android 10 ou anterior, ou se as definições não tiverem «Depuração sem fios», a primeira ativação costuma exigir um computador. Siga os [passos para ativar a depuração sem fios pelo computador](open-wireless-debugging.md#prepare-phone). Quando surgir a confirmação de ativação, pode retirar o cabo e ligar pelo telemóvel.

Se a porta fixa 5555 continuar ativa, pode [introduzir o endereço e a porta no adb toolbox](open-wireless-debugging.md#connect-own-phone) e ligar diretamente. Normalmente precisa de reativar a porta fixa após reiniciar o telemóvel.

<a id="faq-wireless-pairing-code"></a>

### Onde está o código de emparelhamento sem fios e como o introduzo?

No dispositivo de destino, abra «Opções de programador → Depuração sem fios → Emparelhar dispositivo com código de emparelhamento» para ver o código de seis dígitos. Para o próprio telemóvel com Shizuku, abra o painel de notificações, expanda «Emparelhamento sem fios» e toque em «Introduzir código de emparelhamento». Para outro telemóvel ou tablet, mantenha a janela aberta no outro dispositivo e preencha os dados no adb toolbox do seu telemóvel.

Depois de o computador confirmar a ativação da depuração sem fios, desative «Código de emparelhamento» no adb toolbox. Introduza o endereço e a porta de acordo com os [passos de ligação](open-wireless-debugging.md#connect-in-adb-toolbox).

[Introduzir o código no painel de notificações](local-connection.md#section-2)

Para outro telemóvel ou tablet: [introduzir manualmente os dados de emparelhamento](remote-connection.md#section-2).

Para ligar manualmente o próprio telemóvel, mantenha as definições e o adb toolbox em ecrã dividido. Se não existir ecrã dividido, utilize o emparelhamento pela notificação.

Para outro telemóvel, mantenha o código de emparelhamento visível nesse telemóvel e preencha os dados no seu. Não precisa de dividir o ecrã.

#### Ligar o próprio telemóvel em ecrã dividido

1. No adb toolbox, escolha «Ligação local → Método universal» e toque em «Continuar».
2. Ative «Código de emparelhamento» e desative «Ativar TCP/IP 5555 (recomendado)». Nesta ligação, utilize a porta apresentada na página de depuração sem fios.
3. Coloque as definições do telemóvel e o adb toolbox em ecrã dividido, mantendo ambas as aplicações visíveis.
4. Anote o IP e a porta de ligação na página principal de depuração sem fios do telemóvel.
5. Abra a janela do código de emparelhamento, anote a porta e o código e mantenha a janela aberta.
6. No adb toolbox em ecrã dividido, introduza o IP, a porta de ligação, a porta de emparelhamento e o código. Mantenha a janela do código aberta nas definições.
7. Toque em «Emparelhar». Quando aparecer «Dispositivo emparelhado. Agora pode ligar.», toque em «Ligar».

O código e a porta podem mudar ao reabrir a janela de emparelhamento. Introduza os valores que o telemóvel apresenta agora.

<a id="faq-wireless-pairing-port"></a>

### Que porta devo introduzir para o emparelhamento sem fios?

A porta de ligação está na página principal de «Depuração sem fios» e a porta de emparelhamento está na janela «Emparelhar dispositivo com código de emparelhamento». Em cada endereço, a porta é o número à direita dos dois pontos.

A porta de ligação pode mudar ao desativar e reativar a depuração sem fios. Ao voltar a ligar, utilize a porta atual da página principal.

**Se a porta fixa 5555 já estiver ativa**: introduza `5555` na porta de ligação e desative «Código de emparelhamento». Não precisa de introduzir a porta nem o código de emparelhamento. Consulte o [exemplo de preenchimento do endereço](open-wireless-debugging.md#connect-in-adb-toolbox).

Para outro telemóvel ou tablet, consulte o [exemplo dos dados de emparelhamento](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problemas de ligação

<a id="faq-connection-troubleshooting"></a>

### O emparelhamento sem fios foi concluído, mas não é possível ligar, ou o computador não reconhece o telemóvel. O que fazer?

Se o emparelhamento estiver concluído mas não conseguir ligar, abra a página principal de «Depuração sem fios» no dispositivo de destino e consulte o endereço IP e a porta de ligação atuais. Introduza ambos no adb toolbox e toque em «Ligar». Enquanto o emparelhamento anterior for válido, não precisa de voltar a emparelhar.

**Se o computador não reconhecer o telemóvel**: desbloqueie-o, ative a «Depuração USB» e toque em «Permitir» quando surgir o pedido de autorização. Volte a ligar o telemóvel ao computador com um cabo USB que permita transferir ficheiros. Se continuar ausente da lista, siga os [passos de verificação do cabo, controlador e permissões](open-wireless-debugging.md#computer-usb-problems).

#### Continua sem conseguir ligar

1. Se utiliza a depuração sem fios do sistema, confirme que continua ativada. Se utilizava a porta fixa 5555, normalmente terá de a reativar depois de reiniciar o telemóvel.
2. Para ligar outro telemóvel, tablet ou uma televisão, coloque os dois dispositivos na mesma rede Wi-Fi. Se a rede de convidados impedir a comunicação entre dispositivos, utilize outra rede.
3. Se utiliza a depuração sem fios do sistema, confirme o IP e a porta de ligação na página principal de «Depuração sem fios» do dispositivo de destino. Se utiliza a porta fixa 5555, confirme os dados nos [passos de ligação com porta fixa](open-wireless-debugging.md#connect-in-adb-toolbox).

**Para utilizar um computador**: se o telemóvel tiver Android 5.0 ou posterior e suportar ADB, siga os passos para [ativar a depuração sem fios pelo computador](open-wireless-debugging.md#prepare-phone). Este método também se aplica ao Android 11 e versões posteriores.

**Se o computador já confirmou a ativação**: não precisa de emparelhar. Verifique o tipo de ligação, o IP e a porta nos [passos para ligar no adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Se a depuração se desativar sozinha ou a depuração USB parar no modo de apenas carregamento**: consulte as [definições do dispositivo para interrupções da depuração USB](device-debugging-restrictions.md#usb-debugging), de acordo com o modelo.

Se precisar de emparelhar novamente, siga os passos correspondentes ao dispositivo de destino.

O próprio telemóvel: [emparelhamento pela notificação](local-connection.md#section-2).

Outro telemóvel ou tablet: [emparelhamento manual](remote-connection.md#section-2).

Se o próprio telemóvel já está emparelhado, mas não liga: [voltar a estabelecer a ligação local](local-connection.md#connection-check).

#### Ligado, mas a ferramenta apresenta um erro

1. Na página «Dispositivos» do adb toolbox, toque na roda dentada à direita do dispositivo e selecione «Desligar».
2. Volte a ligar o dispositivo e escolha «Selecionar este dispositivo» no menu da roda dentada à direita.
3. Volte a abrir a ferramenta que apresentou o erro.

Se o erro persistir, procure atualizações no local onde obteve a aplicação e volte a abri-la. Se a instalou pelo Google Play, consulte a [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) para saber se existe uma atualização.

A desinstalação pode apagar os dados da aplicação. Antes de reinstalar, guarde os ficheiros e as definições e confirme que a aplicação continua disponível na origem de onde a descarregou.

<a id="faq-unauthorized-device"></a>

### O que fazer quando o ADB indica `unauthorized`?

Se aparecer `unauthorized` ou `$ADB_VENDOR_KEYS`, isso costuma indicar que o telemóvel de destino ainda não autorizou a depuração. Numa ligação USB ou por porta fixa, desbloqueie esse telemóvel e autorize a ligação. Se utiliza um código de emparelhamento, elimine o emparelhamento antigo nesse telemóvel e volte a emparelhar.

1. Desbloqueie primeiro o telemóvel de destino. Para ligar por USB, abra o Open Wireless Debugging no computador. Para ligar por porta fixa, toque em «Ligar» no adb toolbox.
2. Quando o telemóvel pedir autorização de depuração, toque em «Permitir». Depois de autorizar uma ligação por porta fixa, confirme que o dispositivo aparece como «Ligado» na página «Dispositivos» do adb toolbox.

Se continuar a surgir um aviso de falta de autorização após o emparelhamento sem fios, abra «Depuração sem fios» no telemóvel de destino, elimine o registo do adb toolbox e volte a emparelhar.

O próprio telemóvel: [emparelhamento pela notificação](local-connection.md#section-2).

Outro telemóvel ou tablet: [emparelhamento manual](remote-connection.md#section-2).

Se a falta de autorização persistir, pode repor a chave ADB do adb toolbox. Os outros dispositivos que autorizaram esta aplicação também poderão precisar de um novo emparelhamento ou de uma nova autorização de ligação.

#### Repor a chave

1. Nas definições do adb toolbox, toque em «Repor chave ADB».
2. Volte a emparelhar ou permita a ligação no telemóvel.

<a id="faq-pairing-client-error"></a>

### O que fazer quando não é possível iniciar o cliente de emparelhamento?

Quando surgir este aviso, abra «Depuração sem fios» no telemóvel de destino, mostre o código de emparelhamento e mantenha a janela aberta.

1. Para ligar outro telemóvel, ligue primeiro ambos à mesma rede Wi-Fi.
2. No telemóvel de destino, desative e reative «Depuração sem fios» e toque em «Emparelhar dispositivo com código de emparelhamento».
3. Mantenha a janela aberta e tente novamente com a porta e o código de emparelhamento que aparecem agora.

#### A notificação de emparelhamento não aparece ao ligar o próprio telemóvel

1. Nas definições do sistema, permita que o adb toolbox envie notificações.
2. Volte ao ecrã de configuração e toque em «Ligar».

Também pode escolher «Método universal» e [introduzir os dados de emparelhamento manualmente](#faq-wireless-pairing-code).

Se o emparelhamento continuar a falhar, procure atualizações no local onde obteve a aplicação e volte a abri-la para tentar novamente. Se a instalou pelo Google Play, consulte as atualizações na [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Guia de emparelhamento sem fios do Android](https://developer.android.com/tools/adb#wireless)

O próprio telemóvel: [emparelhamento local pela notificação](local-connection.md#section-2).

Outro telemóvel ou tablet: [emparelhamento manual de outro telemóvel ou tablet](remote-connection.md#section-2).

Se falhar assim que introduzir o código ou se a procura pelo serviço de emparelhamento não terminar, siga os [passos para resolver falhas de emparelhamento sem fios](device-debugging-restrictions.md#wireless-pairing).

Se tiver um computador disponível, também pode [ativar a depuração sem fios pelo computador](open-wireless-debugging.md#prepare-phone) em telemóveis com Android 5.0 ou posterior. A ativação é feita por USB. Depois, volte ao adb toolbox para ligar, sem ter de repetir as tentativas de emparelhamento sem fios.

<a id="faq-adb-server"></a>

### O que fazer quando o serviço ADB não inicia ou não responde?

1. Abra a página «Dispositivos» do adb toolbox e toque em «Reiniciar» no cartão «Serviço ADB».
2. Espere que o serviço mostre «Em execução» e ligue o dispositivo.
3. Toque na roda dentada à direita do dispositivo e escolha «Selecionar este dispositivo».
4. Altere a «Porta do serviço ADB» nas definições apenas se o erro indicar que a porta está ocupada.

A «Porta do serviço ADB» é utilizada pelo próprio toolbox.

Para ligar um telemóvel ou uma televisão, introduza a porta de ligação apresentada nesse dispositivo.

<a id="faq-unstable-connection"></a>

### O que fazer quando a ligação ADB é instável?

#### Ao utilizar a depuração sem fios normal

1. Confirme que o telemóvel continua ligado ao Wi-Fi e que a «Depuração sem fios» está ativada.
2. Depois de mudar de rede Wi-Fi ou reativar a depuração sem fios, consulte o IP e a porta de ligação na página principal e atualize os dados no adb toolbox.

**Se a porta fixa 5555 já estiver ativada**: para o próprio telemóvel, continue a utilizar `127.0.0.1:5555`. Para outro telemóvel, consulte o novo IP dele após mudar de rede e mantenha a porta `5555`.

#### A ligação cai apenas ao bloquear o ecrã ou deixar a aplicação em segundo plano

1. Nas definições do adb toolbox, toque em «Ignorar otimização da bateria» e permita a execução em segundo plano.
2. Se o sistema tiver definições próprias para gerir a execução em segundo plano, permita que o adb toolbox continue a funcionar em segundo plano e volte a ligar.

Ao ligar o próprio telemóvel, pode desligar o Wi-Fi depois de ativar TCP/IP 5555. [Ativar a porta fixa na ligação local](local-connection.md#tcpip-on-pairing).

Normalmente é necessário reativar a porta fixa após reiniciar o telemóvel. Se a ativou pelo computador, siga os [passos de reativação após reiniciar](open-wireless-debugging.md#after-restart). Se a ativou pelo emparelhamento na notificação, veja [como restabelecer a ligação após reiniciar](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### O que fazer quando não consegue ligar ou um comando demora a responder?

#### Fica sempre a indicar «A ligar»

1. Num dispositivo ligado por código de emparelhamento, confirme que a «Depuração sem fios» está ativada e verifique o IP e a porta de ligação na página principal. Se utiliza uma porta fixa, confirme que continua ativada. Normalmente terá de a reativar após reiniciar o telemóvel.
2. Para ligar outro telemóvel, confirme que ambos estão na mesma rede Wi-Fi e tente ligar novamente.

#### O dispositivo está ligado, mas o comando não devolve resultados

1. Abra o «Terminal» e encontre uma janela sem outro comando em execução.
2. Introduza `pwd` para ver o caminho da pasta atual.

**Se aparecer o caminho da pasta**: a ligação funciona. O comando anterior poderá ainda estar a processar ficheiros ou dados.

**Se não aparecer um resultado**: siga os passos para [dispositivo ligado que não executa comandos](#faq-command-not-working), volte a ligar e tente novamente.

Os comandos que percorrem muitos ficheiros ou apresentam muito conteúdo podem demorar. Os comandos que mostram registos em tempo real continuam em execução até serem interrompidos manualmente.

<a id="faq-multiple-devices"></a>

### Como escolher um dispositivo quando são detetados vários dispositivos ou emuladores?

Abra «Dispositivos» e toque em «Selecionar este dispositivo» junto do telemóvel, televisão ou emulador que pretende utilizar. Quando aparecer «Dispositivo selecionado», volte à ferramenta ou ao terminal.

1. Abra a página «Dispositivos» do adb toolbox. Se o dispositivo pretendido não estiver na lista, toque em «Atualizar lista de dispositivos».
2. Encontre o dispositivo pretendido, toque na roda dentada à direita e escolha «Selecionar este dispositivo».
3. Quando aparecer «Dispositivo selecionado», volte ao terminal para introduzir o comando.

Se introduzir comandos ADB diretamente, por exemplo no terminal do computador, utilize o número de série para indicar o dispositivo pretendido.

[Exemplos de comandos para escolher um dispositivo](#r7-adb-设备选择命令) · [Documentação do Android sobre ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Comandos ADB para selecionar um dispositivo

Se pretende apenas ativar TCP/IP 5555, utilize o [Open Wireless Debugging](open-wireless-debugging.md): abra a aplicação, selecione o telemóvel e clique em «Enable wireless debugging». Não precisa de instalar o ADB separadamente. Os exemplos abaixo mostram como selecionar um dispositivo manualmente.

Execute os comandos seguintes no computador. Se ainda não tiver o ADB, obtenha o pacote para o seu sistema na [página oficial do Platform-Tools](https://developer.android.com/tools/releases/platform-tools) e extraia os ficheiros.

Entre na pasta `platform-tools` extraída e abra um terminal nessa pasta.

No Windows PowerShell, substitua `adb` no início do comando por `.\adb`; no macOS/Linux, por `./adb`. Mantenha os restantes parâmetros.

1. Introduza o comando abaixo para listar os dispositivos.

   ```sh
   adb devices
   ```

   A lista abaixo contém um telemóvel, uma televisão e um emulador. Utilize os identificadores que aparecem no seu computador.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Encontre o dispositivo pretendido e copie o identificador da primeira coluna. `device`, na segunda coluna, indica que está ligado. No exemplo acima:

   `R58N123ABCD`: telemóvel ligado por cabo USB.

   `192.168.1.50:5555`: televisão ligada por Wi-Fi.

   `emulator-5554`: emulador Android no computador.

   Utilize o identificador e a porta apresentados na sua lista de dispositivos.

3. Seguem-se exemplos para um telemóvel e uma televisão. Substitua o identificador após `-s` pelo que copiou e execute o comando.

   Consultar a versão do Android do telemóvel

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Consultar a versão do Android da televisão

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Consulte a versão devolvida pelo comando.

   Exemplo de resultado (não introduzir):

   ```text
   14
   ```

   O resultado `14` indica que o dispositivo selecionado utiliza Android 14. O seu dispositivo pode mostrar outra versão.

`-s` seleciona o dispositivo apenas para esse comando. Os comandos seguintes também precisam de `-s DEVICE_ID`. Substitua DEVICE_ID pelo identificador real do dispositivo.

Se a lista indicar `unauthorized`, o dispositivo ainda não está autorizado. Siga os [passos para dispositivo não autorizado](#faq-unauthorized-device).

Se indicar `offline`, a ligação não está a funcionar corretamente. Siga a [resolução de problemas de ligação](#faq-connection-troubleshooting) para voltar a ligar.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemas com a aplicação e as ferramentas

<a id="faq-app-not-working"></a>

### O que fazer quando o adb toolbox não abre ou não funciona?

#### A aplicação não abre ou fecha inesperadamente

1. Procure atualizações no local onde obteve a aplicação. Se a instalou pelo Google Play, abra a [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Volte a abrir a aplicação.

Se continuar sem abrir após atualizar, tente reinstalar. A desinstalação pode apagar os dados da aplicação. Guarde primeiro os ficheiros e as definições necessários e confirme que ainda pode obter a aplicação no mesmo local.

#### A aplicação abre, mas as ferramentas não funcionam

1. Abra «Dispositivos» e confirme que o dispositivo pretendido aparece como «Ligado».
2. Se o dispositivo não estiver ligado, verifique a depuração, o IP e a porta nos [passos de preparação da ligação](#faq-connection-setup).
3. Toque na roda dentada à direita do dispositivo e escolha «Selecionar este dispositivo».
4. Se apenas uma ferramenta apresentar um erro, siga os [passos para erros numa ferramenta](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### O dispositivo aparece como «Ligado», mas as ferramentas não abrem. O que fazer?

Em «Dispositivos», abra o menu da roda dentada junto do telemóvel ou televisão ligados e toque em «Selecionar este dispositivo». Espere por «Dispositivo selecionado» antes de abrir a ferramenta. Se continuar sem abrir, volte a ligar e tente novamente.

1. Na página «Dispositivos» do adb toolbox, toque na roda dentada à direita do dispositivo e selecione «Desligar».
2. Volte a ligar o dispositivo e escolha «Selecionar este dispositivo» no menu da roda dentada à direita.
3. Volte a abrir a ferramenta.

Se o terminal executar comandos normalmente e só uma ferramenta não abrir, siga os [passos para erros numa ferramenta](#faq-tool-errors).

Algumas ferramentas precisam de ler informações do dispositivo ou aceder a funções do sistema. Conseguir ligar ao dispositivo não significa ter permissão para todas as operações.

Se surgir um aviso de permissões ADB limitadas, encontre o erro nas [instruções sobre permissões de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions) e siga os passos correspondentes. Algumas operações continuam limitadas pelo sistema.

<a id="faq-tool-errors"></a>

### O que fazer quando uma ferramenta apresenta um erro?

1. Na página «Dispositivos» do adb toolbox, encontre o dispositivo pretendido e confirme que aparece como «Ligado».
2. Toque na roda dentada à direita e escolha «Selecionar este dispositivo».
3. Volte a abrir a ferramenta, repita a operação e anote o erro completo ou faça uma captura de ecrã.
4. Se o erro persistir, anote o modelo do telemóvel, a versão do Android e a versão da aplicação. Ao comunicar o problema, inclua o erro completo e indique em que botões tocou antes de surgir.
5. Antes de enviar uma captura de ecrã, oculte os dados pessoais, como códigos de emparelhamento.
6. Comunique o problema em «Ideias de funcionalidades · Feedback» na aplicação ou envie um e-mail para `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### A aplicação abre sempre a página «Informações da aplicação» do Android. O que fazer?

Procure atualizações no local onde obteve a aplicação e volte a abri-la. Se a instalou pelo Google Play, consulte as atualizações na [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### A página abre ao aceder a um ficheiro ou guardar uma captura de ecrã

1. Encontre o adb toolbox em «Definições → Aplicações» no telemóvel e verifique a permissão de acesso a ficheiros.
2. No Android 11 ou posterior, pesquise «Acesso a todos os ficheiros» nas definições, encontre o adb toolbox e permita o acesso. Nas versões anteriores, permita o acesso ao armazenamento.
3. Volte ao adb toolbox e tente abrir o ficheiro ou guardar a captura de ecrã novamente.

Se a aplicação abrir «Informações da aplicação» sempre que inicia, sem indicar que permissão é necessária, utilize o feedback da aplicação para descrever o que fez antes de o problema surgir.

<a id="faq-libfs-error"></a>

### O que fazer quando não é possível aceder a `lib/arm/libfs.so` ou o ficheiro não é encontrado?

Leia a mensagem completa depois de `lib/arm/libfs.so`. Uma falha ao carregar um componente da aplicação e um ficheiro não encontrado num comando têm soluções diferentes.

1. Procure atualizações no local onde obteve a aplicação. Se a instalou pelo Google Play, abra a [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Depois de atualizar, volte a abrir a aplicação e tente novamente.
2. Se introduziu o comando manualmente, verifique se contém um caminho de ficheiro de uma versão antiga da aplicação e se o ficheiro ainda se encontra nesse local.
3. Se o mesmo erro persistir, envie pelo feedback da aplicação a mensagem completa, a versão da aplicação e os passos que antecederam o erro.

<a id="faq-storage-permission"></a>

### Porque é necessário aceder aos ficheiros do telemóvel?

Para consultar os ficheiros do telemóvel, guardar nele ficheiros de outro dispositivo ou guardar capturas de ecrã, é necessário permitir que o adb toolbox aceda ao armazenamento do telemóvel.

No Android 11 ou posterior, o sistema pede «Acesso a todos os ficheiros». Nas versões anteriores, pede a permissão de armazenamento.

Esta permissão aplica-se apenas ao armazenamento local. Ao ligar outro telemóvel, o acesso aos ficheiros depende das permissões do sistema desse telemóvel. As pastas privadas de outras aplicações continuam protegidas. [Permissões de armazenamento partilhado do Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Porque é que esta aplicação está no meu telemóvel?

1. Abra «Definições → Aplicações» no telemóvel, encontre o adb toolbox e abra «Informações da aplicação».
2. Consulte a origem da instalação ou os «Detalhes da aplicação». Se houver um acesso à loja, abra-o e confira o nome da aplicação e do programador.

A aplicação também pode ter sido instalada durante a migração do telemóvel ou o restauro de uma cópia de segurança. Só pelo nome não é possível saber quem a instalou. Se já não precisar dela, pode desinstalá-la nas definições do sistema.

<a id="faq-group-commands-and-permissions"></a>

## Comandos e permissões

<a id="faq-command-not-working"></a>

### O ADB está ligado, mas não executa comandos. O que fazer?

#### Verifique primeiro a ligação

1. Abra «Dispositivos» no adb toolbox e confirme que o dispositivo pretendido aparece como «Ligado».
2. Toque na roda dentada à direita do dispositivo e escolha «Selecionar este dispositivo».
3. Abra o «Terminal» e toque no cartão com o nome do dispositivo na «Lista de dispositivos». Se já tiver um terminal aberto para esse dispositivo, utilize o mesmo separador. Se não encontrar a lista, toque no ícone de casa para voltar. Introduza `pwd` e envie.

**Se aparecer o caminho da pasta**: a ligação funciona. Verifique a escrita do comando original, o caminho do ficheiro e as permissões.

#### Se não aparecer um resultado

1. Volte a «Dispositivos», toque na roda dentada à direita do dispositivo e escolha «Desligar».
2. Abra novamente o menu da roda dentada, toque em «Selecionar este dispositivo» e espere por «Dispositivo selecionado».
3. Volte ao terminal desse dispositivo e introduza `pwd` novamente.

Se o comando indicar permissões ADB limitadas, consulte as [permissões de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions). Se indicar que o ficheiro não existe, confirme primeiro que está no dispositivo ligado e verifique o caminho.

<a id="faq-command-errors"></a>

### O que fazer quando um comando falha ou devolve um resultado incorreto?

1. Confirme primeiro em «Dispositivos» qual está selecionado. O seu telemóvel e outro dispositivo podem ter localizações de ficheiros, versões do sistema e permissões diferentes.
2. Se o erro indicar que o ficheiro não foi encontrado, confirme que está no dispositivo ligado e verifique o nome e o caminho completo.
3. Se faltar permissão, verifique se o comando tenta ler ficheiros privados de outra aplicação ou alterar definições protegidas do sistema.

Utilize o caminho completo do ficheiro nesse dispositivo, por exemplo, `"/sdcard/Download/My File.txt"`. Substitua o exemplo pelo caminho real. Se o nome tiver espaços, coloque todo o caminho entre aspas.

Alguns comandos só se aplicam a determinadas versões do Android ou modelos. Antes de executar um comando que elimina ficheiros ou altera definições do sistema, confirme o que faz.

<a id="faq-permission-denied"></a>

### O que fazer quando um comando apresenta `Permission denied`?

`Permission denied` significa que o Android do dispositivo ligado bloqueou o comando. Verifique o que o comando pretende fazer e siga os passos para o caso correspondente abaixo.

#### Ao ler ficheiros privados de outra aplicação

1. Estes ficheiros são protegidos pelo sistema. No dispositivo onde se encontram, abra a aplicação original e procure uma opção de «Exportar» ou «Partilhar».
2. Se existir, guarde os ficheiros necessários numa pasta comum, como «Transferências», e volte ao adb toolbox para trabalhar com eles.

**Ao executar scripts**: o Android não permite executar ficheiros diretamente no armazenamento partilhado `/sdcard`. Siga os passos para [executar um script na pasta temporária do ADB](#faq-sdcard-execute-permission).

**Ao alterar definições do sistema**: algumas operações só podem ser executadas pelo sistema ou por aplicações com permissões específicas.

Se o erro estiver relacionado com definições ADB adicionais do telemóvel, consulte as [definições extra de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions) para o modelo. Mesmo alterando essas definições, o acesso a ficheiros privados de outras aplicações e a funções protegidas do sistema continua limitado.

<a id="faq-stdin-error"></a>

### O que fazer quando `sh: <stdin>` indica que não é possível aceder a algo ou que não foi encontrado?

1. Verifique a escrita do comando e o nome do ficheiro.
2. Confirme que o ficheiro está no dispositivo ligado.
3. Se apenas o nome não for encontrado, utilize o caminho completo, como `/sdcard/Download/FILE_NAME`. Substitua FILE_NAME pelo nome do seu ficheiro e ajuste o caminho para a localização real.
4. Se o ficheiro existir mas continuar inacessível, verifique se o comando tem permissão para o ler.

`<stdin>` é a entrada padrão da shell; neste caso, refere-se ao que foi introduzido no terminal. Leia o resto do erro para distinguir um ficheiro não encontrado de uma falta de permissão de leitura.

<a id="faq-sdcard-execute-permission"></a>

### Porque não consigo dar permissão de execução a um script em `/sdcard`?

`/sdcard` é o armazenamento partilhado do telemóvel. O Android não permite executar scripts ou programas diretamente a partir deste local, e `chmod +x` não altera essa restrição.

#### Executar um script de shell em que confia

1. No adb toolbox, abra o terminal do dispositivo onde está o script. O exemplo abaixo utiliza `example.sh` na pasta «Transferências» desse dispositivo.
2. Introduza `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` para copiar o script para a pasta temporária do ADB. Substitua pelo caminho real do script. Se já existir um ficheiro com esse nome na pasta temporária, escolha outro nome de destino antes de copiar.
3. Depois de copiar, introduza `sh "/data/local/tmp/example.sh"`. Se alterou o nome de destino no passo anterior, altere-o aqui também.

Se a cópia indicar falta de permissão, confirme que consegue ler o script e que o dispositivo permite ao ADB escrever na pasta temporária. Se o erro surgir apenas durante a execução, identifique o comando bloqueado pelo sistema.

<a id="faq-slow-commands"></a>

### O que fazer quando um comando é muito lento?

1. Abra o «Terminal» e, numa janela sem outro comando em execução, introduza `pwd` para ver o caminho da pasta atual.
2. Se `pwd` também for lento, desligue e volte a ligar. Para outro telemóvel ou uma televisão, confirme também a estabilidade do Wi-Fi nos dois dispositivos.
3. Se apenas um comando for lento, verifique se está a percorrer muitos ficheiros ou a mostrar muito conteúdo.

Os comandos de registos em tempo real continuam em execução e normalmente precisam de ser interrompidos manualmente.

<a id="faq-group-data-recovery"></a>

## Recuperação de dados

<a id="faq-deleted-files"></a>

### É possível recuperar ficheiros eliminados?

O adb toolbox não recupera ficheiros eliminados. «Extrair» apenas copia os ficheiros que ainda podem ser lidos no dispositivo.

Se eliminou algo por engano, consulte primeiro o lixo e as cópias de segurança anteriores. Se não souber onde estão as cópias, pergunte ao fabricante do telemóvel.

#### Fotografias e vídeos

1. Abra «Eliminados recentemente» ou o lixo na galeria do telemóvel. No Google Fotos, abra «Coleções → Lixo».
2. Selecione as fotografias ou os vídeos e toque em «Restaurar». [Guia de recuperação do Google Fotos](https://support.google.com/photos/answer/9343482)

#### Documentos e ficheiros transferidos

1. Abra a aplicação utilizada para eliminar o ficheiro e procure o lixo. No Files da Google, abra «Lixo» pelo menu no canto superior esquerdo.
2. Selecione o ficheiro e toque em «Restaurar». Os ficheiros eliminados pelo terminal normalmente não vão para o lixo destas aplicações. [Guia de recuperação do Files](https://support.google.com/files/answer/10607740)

Se não encontrar o ficheiro no lixo, procure cópias na nuvem, no computador ou num cartão de memória.

A reposição de fábrica apaga os dados locais existentes e não recupera ficheiros eliminados por engano.

<a id="faq-sms-and-chat-recovery"></a>

### É possível recuperar SMS ou conversas?

O adb toolbox não recupera SMS ou conversas eliminadas. Estes registos são guardados pelo sistema ou pela aplicação de mensagens; para os recuperar, é necessário consultar as cópias de segurança originais.

#### SMS

1. Pergunte primeiro ao fabricante onde está a cópia de segurança dos SMS desse modelo e como a restaurar.
2. Se utilizou a cópia de segurança da Google, pesquise «Cópia de segurança» nas definições do sistema e confirme se inclui SMS e MMS.
3. Antes de restaurar, confirme o conteúdo da cópia e o procedimento. [Cópia de segurança e restauro do Android](https://support.google.com/android/answer/2819582)

Se restaurar os SMS exigir repor o telemóvel, isso apagará os dados locais. Não faça uma reposição apenas para experimentar a recuperação.

#### Conversas

1. Na aplicação de mensagens original, procure «Cópia de segurança», «Migração» ou o guia oficial de recuperação.
2. Confirme a conta utilizada na cópia de segurança e a data em que foi feita.
3. Confirme se o restauro substitui as conversas atuais e guarde primeiro as mensagens recentes importantes.

<a id="faq-group-features-and-learning"></a>

## Funções e aprendizagem

<a id="faq-capabilities"></a>

### O que permite fazer o adb toolbox?

Depois de ligar e selecionar um telemóvel, tablet ou uma televisão, pode executar comandos, consultar registos, gerir aplicações e transferir ficheiros. Também dispõe de captura de ecrã, comando da televisão, introdução de texto e consulta do estado da CPU, memória e bateria.

As funções disponíveis dependem da versão do Android, do modelo e das permissões concedidas pelo sistema.

<a id="faq-photos-and-videos"></a>

### Posso ver imagens e vídeos de outro dispositivo?

Os vídeos podem ser reproduzidos diretamente no navegador, sem os descarregar primeiro.

1. Em «Dispositivos», ligue e selecione o dispositivo que contém as imagens ou os vídeos.
2. Abra «Ficheiros do dispositivo» e entre na pasta das imagens ou dos vídeos. A lista mostra miniaturas desses ficheiros.
3. Toque no nome do ficheiro para abrir a pré-visualização. Para um vídeo, toque em reproduzir no navegador.

Se a reprodução falhar, confirme que o navegador suporta o formato do vídeo. Para guardar imagens ou vídeos no telemóvel, utilize «Extrair do dispositivo» seguindo os passos abaixo.

#### Guardar imagens ou vídeos no telemóvel

1. Abra «Definições → Ficheiros locais → Diretório de pull padrão». Entre na pasta de destino e toque em «Definir como diretório pull predefinido».
2. Volte a «Ficheiros do dispositivo», encontre o ficheiro, toque nos três pontos à direita e em «Extrair do dispositivo».
3. Quando surgir «Guardado com sucesso», abra a pasta escolhida no gestor de ficheiros do telemóvel.

<a id="faq-scheduled-screenshots"></a>

### Posso fazer capturas de ecrã com atraso ou em intervalos regulares?

Sim. Selecione o dispositivo e abra «Captura de ecrã». Para uma única captura, escolha «Captura de ecrã com atraso»; para repetir a intervalos regulares, escolha «Captura de ecrã em ciclo». As imagens ficam na pasta definida para capturas de ecrã.

#### Captura de ecrã com atraso

1. Escolha a «Pasta de capturas de ecrã» nas «Definições» do adb toolbox.
2. Selecione o dispositivo, abra «Captura de ecrã» e escolha «Captura de ecrã com atraso» no menu de ações. Se o sistema pedir acesso aos ficheiros, toque em «Permitir».
3. Introduza um atraso de 1 a 60 segundos e toque na marca de confirmação no canto superior direito para iniciar a contagem. Quando terminar, procure a captura na pasta escolhida.
4. Ao ligar o próprio telemóvel, pode mudar para a aplicação que pretende capturar, mas mantenha a ferramenta de captura aberta.

#### Captura de ecrã em ciclo

1. No menu de ações de «Captura de ecrã», toque em «Captura de ecrã em ciclo», introduza um intervalo de 1 a 60 segundos e toque na marca de confirmação no canto superior direito. Cada imagem fica na «Pasta de capturas de ecrã».
2. Mantenha o dispositivo ligado. Para terminar, toque no ícone de parar no canto inferior direito da ferramenta.

Se a ferramenta pedir primeiro uma pasta, escolha-a e volte a tocar em «Captura de ecrã com atraso» ou «Captura de ecrã em ciclo». Mantenha o dispositivo ligado e não mude o dispositivo selecionado durante a contagem. A contagem continua ao abrir outras páginas. Para a terminar, toque em parar ou feche a ferramenta de captura.

<a id="faq-shell-profiles"></a>

### Como utilizar o histórico de comandos e as configurações da shell?

#### Executar novamente um comando anterior

1. Na barra do «Terminal», toque no ícone do histórico, em forma de relógio, para consultar os comandos anteriores.
2. Toque num comando do histórico para o colocar no campo de entrada. O comando não é executado nesse momento.
3. Antes de executar, confirme o dispositivo selecionado, os caminhos e os parâmetros do comando.

#### Utilizar uma configuração guardada

1. Em «Definições → Variáveis de ambiente» do adb toolbox, guarde as variáveis, os aliases de comandos ou o `PATH` que utiliza habitualmente. O `PATH` indica as pastas onde procurar comandos.
2. Volte ao terminal, expanda a barra de ferramentas e toque no ícone de configuração em forma de terminal para abrir «Aplicar variáveis de ambiente».
3. Escolha a configuração local ou remota pretendida. Quando surgir «Variáveis de ambiente aplicadas», introduza o comando.

Depois de mudar de dispositivo, confirme que os caminhos do comando existem nesse dispositivo.

<a id="faq-apk-backup-and-installation"></a>

### Onde posso guardar ou instalar um APK?

Para guardar o pacote de uma aplicação instalada, toque em «Extrair esta aplicação» na página de detalhes. Se obtiver um APK que pode ser instalado sozinho, abra-o no gestor de ficheiros do sistema.

Ao tocar num APK nas ferramentas de ficheiros do adb toolbox, surge um aviso e depois o menu de ações do ficheiro. [Permissão de instalação do Google Play](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Guardar o pacote de instalação

1. Em «Dispositivos», selecione o dispositivo onde está instalada a aplicação, abra «Aplicações» e entre nos detalhes dessa aplicação.
2. Toque em «Extrair esta aplicação». Se o telemóvel pedir acesso aos ficheiros, autorize. Se ainda não definiu uma pasta de destino, escolha uma quando for solicitado.
3. Quando surgir «Guardado com sucesso», abra o caminho indicado no gestor de ficheiros do telemóvel.

O pacote contém apenas os ficheiros necessários para instalar a aplicação, sem conversas, contas ou definições. Guarde esses dados separadamente pela aplicação original ou pela cópia de segurança do Android. [Cópia de segurança e restauro do Android](https://support.google.com/android/answer/2819582)

Algumas aplicações são compostas por vários APKs. Guardar apenas um deles pode não chegar para reinstalar. Nesse caso, instale pela loja original ou peça ao responsável pela aplicação um pacote completo para o seu dispositivo. [Pacotes de aplicações Android](https://developer.android.com/guide/app-bundle/)

#### Instalar um APK independente

1. Confirme que o pacote é de uma origem de confiança e abra o APK no gestor de ficheiros do sistema, no dispositivo onde pretende instalar a aplicação.
2. Conclua a instalação com o instalador do sistema. Se a aplicação estiver no Google Play, também pode instalá-la diretamente pela loja.

<a id="faq-battery-simulation"></a>

### Para que serve a simulação de bateria?

A simulação altera temporariamente o nível de bateria ou o estado de carregamento apresentado pelo sistema. Por exemplo, pode reduzir o nível indicado para verificar se surge um aviso de bateria fraca. A simulação não altera a carga real nem inicia ou interrompe o carregamento.

1. Selecione o dispositivo, abra «Bateria» e toque em «Ativar modo de simulação de bateria».
2. Defina o nível que pretende testar ou altere o estado de carregamento e consulte os avisos no telemóvel.
3. Para terminar, toque em «Restaurar para bateria real». A página volta a mostrar a carga e o estado de carregamento reais.

<a id="faq-learn-adb"></a>

### Onde posso aprender ADB?

Pode começar pelo [guia oficial do Android sobre ADB](https://developer.android.com/tools/adb).

O guia explica como ligar por Wi-Fi, listar e selecionar dispositivos e executar comandos de shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacidade e segurança

<a id="faq-suspicious-device"></a>

### O que fazer se suspeitar de uma intrusão, software malicioso ou vigilância no telemóvel?

1. Contacte primeiro o fabricante do telemóvel. Indique o modelo e os comportamentos anormais e peça ajuda para verificar o dispositivo.
2. Se o telemóvel tiver Google Play, toque na sua imagem de perfil na loja, abra «Play Protect → Definições» e ative a análise de aplicações. [Verificações de segurança do Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Procure atualizações de segurança nas definições do sistema.
4. Se encontrar um início de sessão desconhecido, utilize outro dispositivo de confiança para verificar os eventos de segurança e os dispositivos com sessão iniciada na conta afetada. Numa Conta Google, estas informações estão nas definições de segurança da conta.

Se não conseguir iniciar sessão, utilize o processo oficial de recuperação do fornecedor da conta. [Guia de segurança da Conta Google](https://support.google.com/accounts/answer/6294825)

Se for realmente necessário repor as definições de fábrica, guarde os dados importantes e confirme que consegue abrir a cópia de segurança e iniciar sessão na conta original antes de avançar.

A reposição apaga os dados locais do telemóvel. [Preparação para a reposição de fábrica](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Esqueci-me do código de bloqueio. O adb toolbox pode desbloquear o telemóvel?

O adb toolbox não recupera nem contorna o PIN, o padrão ou a palavra-passe de bloqueio do ecrã. A autenticação é feita pelo Android, e a opção «Desbloquear ecrã» da aplicação também exige essa verificação.

Contacte primeiro o fabricante e consulte o procedimento oficial para o modelo. [Guia de desbloqueio do Android](https://support.google.com/android/answer/7663172)

Se o fabricante recomendar uma reposição, faça primeiro as verificações abaixo. A reposição apaga os dados locais e pode exigir a verificação da conta original depois.

#### Antes de repor

1. Verifique se existem cópias de segurança anteriores. Algumas também exigem o código de bloqueio original para serem restauradas.
2. Noutro dispositivo, confirme que consegue iniciar sessão na conta original do telemóvel.
3. Se alterou recentemente a palavra-passe da Conta Google, a Google recomenda esperar 24 horas antes de repor o telemóvel.
4. Depois de verificar a cópia de segurança e o acesso à conta, decida se vai seguir o procedimento de reposição do fabricante. [Preparação para a reposição de fábrica](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Que dados recolhe o adb toolbox?

A aplicação regista informações de utilização, como visitas a páginas, e recolhe relatórios de falhas ou de falta de resposta para ajudar a investigar problemas.

Os serviços envolvidos também podem tratar o endereço IP, o modelo do dispositivo, as versões do sistema e da aplicação, entre outras informações, ou estimar a região a partir do IP.

Quando envia feedback, o texto e os ficheiros anexados também são enviados.

Para saber que dados os serviços de publicidade e outros terceiros tratam, para que os utilizam e como nos contactar, consulte a [Política de Privacidade](https://nextaix.com/droidkit/privacy).

<a id="faq-tracking-components"></a>

### Porque é que as ferramentas de análise identificam «rastreadores»?

Estas ferramentas podem classificar os componentes de publicidade, estatísticas de utilização e diagnóstico de falhas como «rastreadores».

**Componentes de publicidade**: carregam e apresentam anúncios.

**Estatísticas de utilização**: permitem perceber como são utilizadas as páginas e funcionalidades.

**Diagnóstico de falhas**: ajuda a investigar encerramentos inesperados, bloqueios e falta de resposta.

Para saber que dados são tratados, consulte a [Política de Privacidade do adb toolbox](https://nextaix.com/droidkit/privacy) · [Falhas e ANRs no Firebase](https://firebase.google.com/docs/crashlytics/troubleshooting)

<a id="faq-malware-check"></a>

### O adb toolbox é software malicioso?

O adb toolbox é uma ferramenta de depuração para gerir dispositivos Android autorizados. Se tiver dúvidas sobre a versão instalada no telemóvel, verifique primeiro a origem da instalação.

1. Abra «Definições → Aplicações» no telemóvel, encontre o adb toolbox e abra «Informações da aplicação» para consultar a origem da instalação ou os «Detalhes da aplicação».
2. Compare o programador e as informações da aplicação com a página oficial na loja. [Página oficial do adb toolbox na loja](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### O adb toolbox pode vigiar o telemóvel de outra pessoa?

O toolbox não tem funções de vigilância oculta. Antes de ligar ao telemóvel de outra pessoa, obtenha o consentimento do proprietário e ative a depuração e autorize a ligação nesse telemóvel.

<a id="faq-unauthorized-access"></a>

### O adb toolbox pode aceder sem autorização aos dispositivos de outras pessoas?

O adb toolbox não contorna o bloqueio do ecrã nem a verificação da conta de outra pessoa. É necessário autorizar a depuração no telemóvel antes de ligar. Se se esqueceu do código do seu próprio telemóvel, consulte o fabricante.
