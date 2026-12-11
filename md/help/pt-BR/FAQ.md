<a id="faq"></a>

# Perguntas frequentes

[README](../../../README.md) · [Central de ajuda](README.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Categorias de perguntas frequentes

- [Conexão e emparelhamento](#faq-group-connection-and-pairing)
- [Problemas de conexão](#faq-group-connection-troubleshooting)
- [Problemas com o aplicativo e as ferramentas](#faq-group-app-and-tool-troubleshooting)
- [Comandos e permissões](#faq-group-commands-and-permissions)
- [Recuperação de dados](#faq-group-data-recovery)
- [Funções e aprendizado](#faq-group-features-and-learning)
- [Privacidade e segurança](#faq-group-privacy-and-security)

[Restrições de depuração por dispositivo](device-debugging-restrictions.md)

Encontre soluções por modelo Android ou mensagem de erro: depuração USB ou sem fio ausente, emparelhamento sem conexão, quedas e falta de permissão.

<a id="faq-group-connection-and-pairing"></a>

## Conexão e emparelhamento

<a id="faq-connection-methods"></a>

### Qual dispositivo você quer conectar?

No adb toolbox, abra “Dispositivos → Adicionar novo dispositivo”. Para conectar o celular em que o adb toolbox está sendo executado, escolha “Conexão local”. Para outro dispositivo, escolha “Conexão remota”. Se for ativar a depuração sem fio pelo computador, prepare um computador e um cabo USB que transfira arquivos.

#### Conectar o próprio celular · Conexão local

Abra o adb toolbox e, em “Adicionar novo dispositivo”, escolha “Conexão local”.

[Conectar este celular](local-connection.md#section-1)

##### Shizuku · Recomendado

Para celulares com Android 11 ou mais recente que tenham “Depuração sem fio”. Abra a janela de emparelhamento, deslize o painel de notificações para baixo e digite o código. Não é necessário usar um computador.

[Vídeo de emparelhamento sem fio neste celular](https://youtube.com/shorts/5k7PbHxuu_8)

##### Método universal

Preencha o endereço e a porta deste celular. Para emparelhar manualmente, use a tela dividida para manter a janela do código aberta.

[Vídeo de conexão local pelo método universal](https://youtube.com/shorts/ePioznkFEVg)

##### Método pelo terminal

Digite um comando ADB no terminal do adb toolbox para se conectar a este celular.

[Vídeo de conexão local pelo terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Conectar outro dispositivo · Conexão remota

Para conectar outro celular, tablet ou Android TV, conecte os dois dispositivos à mesma rede Wi-Fi. Se o dispositivo Android do carro permitir depuração pela rede, siga o tutorial para conectá-lo ao ponto de acesso do celular.

[Conectar outro celular ou tablet](remote-connection.md#section-1)

[Conectar um Android TV ou TV box](android-tv.md#section-1)

[Conectar um dispositivo Android do carro](automotive.md#section-1)

##### Método universal · Recomendado

Primeiro, preencha o endereço e a porta de conexão do outro dispositivo. Se for necessário emparelhar, preencha também a porta e o código de emparelhamento.

[Vídeo de conexão remota pelo método universal](https://youtube.com/shorts/zF-EuqXL35c)

##### Método pelo terminal

Digite um comando ADB no terminal do adb toolbox para se conectar ao outro dispositivo.

[Vídeo de conexão remota pelo terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Ativar a depuração sem fio pelo computador

Em celulares com Android 5.0 ou mais recente que aceitem ADB e permitam ativar a depuração USB, você pode usar um computador para ativar a depuração sem fio. Isso também vale para Android 11 e versões posteriores. Ative “Depuração USB” e conecte o celular ao computador com um cabo USB que transfira arquivos. Quando o celular pedir autorização, toque em “Permitir”. Espere o computador confirmar que a depuração sem fio foi ativada, retire o cabo e conecte pelo “Método universal” do adb toolbox. Para conectar um celular com Android 5 ou 6, execute o adb toolbox em outro celular com Android 7.0 ou mais recente.

[Ativar a depuração sem fio pelo computador](open-wireless-debugging.md#download)

**Porta de emparelhamento e porta de conexão:** a porta e o código de emparelhamento aparecem na janela “Emparelhar dispositivo com código de emparelhamento”. Na depuração sem fio do Android, o IP e a porta de conexão ficam na tela principal de “Depuração sem fio”. Preencha os campos correspondentes a cada etapa. Não coloque a porta de emparelhamento no campo de porta de conexão.

**Não encontra a depuração sem fio?** Procure a opção em “Opções do desenvolvedor”. Se ela não existir no celular, você pode ativar a depuração sem fio pelo computador. Para uma TV, consulte o tutorial de Android TV para verificar se ela aceita depuração pela rede.

**O emparelhamento deu certo, mas não conecta?** Na depuração sem fio do Android, verifique se a opção continua ativada e consulte novamente a porta de conexão na tela principal. Para conectar outro dispositivo, coloque os dois na mesma rede Wi-Fi. Se a rede de convidados impedir a comunicação entre dispositivos, tente uma rede Wi-Fi comum.

<a id="faq-connection-setup"></a>

### O que preciso preparar antes de conectar um dispositivo?

Procure a opção “Depuração sem fio” no dispositivo que você quer conectar. Para outro celular, tablet ou TV, conecte os dois à mesma rede Wi-Fi. Se o dispositivo do carro usar o ponto de acesso do celular, siga o tutorial correspondente.

**Emparelhar sem computador:** o celular precisa ter Android 11 ou mais recente e a opção “Depuração sem fio”. Conecte-o ao Wi-Fi antes de ativar a depuração sem fio.

Para este celular, consulte os [passos para ativar a depuração sem fio](local-connection.md#section-1).

Para outro celular ou tablet, consulte as [configurações de depuração do outro dispositivo](remote-connection.md#section-1).

**Ativar pelo computador:** prepare um computador e um cabo USB que transfira arquivos. Você pode tentar esse método em celulares com Android 5.0 ou mais recente que aceitem ADB.

Siga os [passos para ativar a depuração USB no celular](open-wireless-debugging.md#prepare-phone) para conectar e autorizar o computador. Depois, ative a depuração sem fio no aplicativo do computador. Quando a ativação for concluída, siga os [passos de conexão no adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox) para preencher o endereço e a porta.

**TV ou dispositivo do carro:** verifique primeiro se o dispositivo oferece depuração ADB e siga os passos para esse tipo de dispositivo. Ter uma opção de depuração USB não significa que a conexão sem fio já esteja disponível.

[Conectar um Android TV](android-tv.md#section-1)

[Conectar um dispositivo Android do carro](automotive.md)

<a id="faq-local-connection"></a>

### Como conecto este celular?

Em um celular com Android 5.0 ou mais recente que aceite ADB, você pode usar o computador para abrir a porta fixa 5555 e se conectar sem digitar um código de emparelhamento. Esse método também funciona no Android 11 e em versões posteriores. Se as configurações do celular tiverem “Depuração sem fio”, você também pode emparelhar diretamente no próprio celular.

#### Sem computador: se o celular tiver depuração sem fio

1. Abra a página “Dispositivos” do adb toolbox e toque em “Adicionar novo dispositivo”.
2. Escolha “Conexão local → Shizuku” e toque em “Continuar”.

Consulte [Conectar este celular](local-connection.md) para ativar a depuração, autorizar a conexão e digitar o código de emparelhamento.

**Ativar pelo computador:** siga primeiro os [passos no computador](open-wireless-debugging.md#download). Depois, em um celular com Android 7.0 ou mais recente, siga os [passos de conexão local](open-wireless-debugging.md#connect-own-phone). Para um celular com Android 5 ou 6, use outro celular para fazer uma [conexão remota](open-wireless-debugging.md#connect-another-phone).

Se este celular já estiver emparelhado, mas não conectar, veja se aparece “Modo de emparelhamento” ou “Modo sem fio TCP/IP” abaixo do nome em “Dispositivos”. Siga os [passos para reconectar este celular](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Como conecto este celular sem um computador?

Você pode se conectar sem computador em celulares com Android 11 ou mais recente que tenham “Depuração sem fio”.

1. Conecte o celular ao Wi-Fi primeiro.
2. Siga [Conectar este celular](local-connection.md) para concluir o emparelhamento.

No Android 10 ou anterior, ou se as configurações não tiverem “Depuração sem fio”, normalmente é necessário usar um computador na primeira ativação. Siga os [passos para ativar a depuração sem fio pelo computador](open-wireless-debugging.md#prepare-phone). Quando aparecer a confirmação de que foi ativada, você pode retirar o cabo e se conectar pelo celular.

Se a porta fixa 5555 ainda estiver aberta, você pode [preencher o endereço e a porta no adb toolbox](open-wireless-debugging.md#connect-own-phone) para se conectar diretamente. Normalmente é preciso abrir a porta fixa novamente depois de reiniciar o celular.

<a id="faq-wireless-pairing-code"></a>

### Onde encontro o código de emparelhamento sem fio e como o digito?

No dispositivo que você quer conectar, abra “Opções do desenvolvedor → Depuração sem fio → Emparelhar dispositivo com código de emparelhamento” para ver o código de seis dígitos. Para conectar este celular com “Shizuku”, deslize o painel de notificações para baixo, expanda “Emparelhamento sem fio” e toque em “Digite o código de emparelhamento”. Para outro celular ou tablet, deixe a janela do código aberta no outro dispositivo e preencha os dados no adb toolbox do seu celular.

Quando o computador confirmar que a depuração sem fio está ativada, desative “Código de emparelhamento” no adb toolbox. Preencha o endereço e a porta conforme os [passos de conexão](open-wireless-debugging.md#connect-in-adb-toolbox).

[Digitar o código no painel de notificações](local-connection.md#section-2)

Para outro celular ou tablet, [preencha os dados de emparelhamento manualmente](remote-connection.md#section-2).

Para conectar este celular manualmente, mantenha as configurações e o adb toolbox em tela dividida. Se o celular não permitir dividir a tela, use o emparelhamento pela notificação.

Para outro celular, deixe o código de emparelhamento visível nele e preencha os dados no seu celular. Não é necessário dividir a tela.

#### Conectar este celular em tela dividida

1. No adb toolbox, escolha “Conexão local → Método universal” e toque em “Continuar”.
2. Ative “Código de emparelhamento” e desative “Ativar TCP/IP 5555 (recomendado)”. Desta vez, use a porta de conexão exibida na tela de depuração sem fio.
3. Abra as configurações do celular e o adb toolbox em tela dividida para manter os dois visíveis.
4. Anote o IP e a porta de conexão na tela principal de depuração sem fio do celular.
5. Abra a janela do código, anote a porta e o código de emparelhamento e mantenha a janela aberta.
6. No adb toolbox em tela dividida, preencha o IP, a porta de conexão, a porta de emparelhamento e o código. Mantenha a janela do código aberta nas configurações.
7. Toque em “Emparelhar”. Quando aparecer “Dispositivo emparelhado. Agora você pode conectar.”, toque em “Conectar”.

O código e a porta podem mudar quando você abre novamente a janela de emparelhamento. Preencha os valores que o celular mostra agora.

<a id="faq-wireless-pairing-port"></a>

### Qual porta devo preencher para emparelhar sem fio?

A porta de conexão aparece na tela principal de “Depuração sem fio”. A porta de emparelhamento aparece na janela “Emparelhar dispositivo com código de emparelhamento”. Em cada endereço, a porta é o número depois dos dois-pontos.

A porta de conexão pode mudar quando você desativa e ativa a depuração sem fio. Ao reconectar, use a porta que aparece na tela principal naquele momento.

**Se a porta fixa 5555 já estiver aberta:** preencha `5555` em “Porta de conexão” e desative “Código de emparelhamento”. Não é necessário preencher a porta nem o código de emparelhamento. Consulte o [exemplo de endereço](open-wireless-debugging.md#connect-in-adb-toolbox).

Para outro celular ou tablet, consulte o [exemplo de preenchimento dos dados de emparelhamento](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problemas de conexão

<a id="faq-connection-troubleshooting"></a>

### O emparelhamento sem fio foi concluído, mas a conexão falha, ou o computador não reconhece o celular. O que fazer?

Se o emparelhamento foi concluído, mas a conexão falha, abra a página principal de “Depuração sem fio” no dispositivo que você quer conectar e confira o endereço IP e a porta de conexão atuais. Preencha esses dois campos no adb toolbox e toque em “Conectar”. Não é preciso emparelhar de novo enquanto o emparelhamento anterior for válido.

**Se o computador não reconhecer o celular**: desbloqueie o celular, ative a “Depuração USB” e toque em “Permitir” quando aparecer a solicitação de autorização. Reconecte o celular ao computador com um cabo USB que permita transferir arquivos. Se ele ainda não aparecer na lista, siga as [verificações de cabo, driver e permissões](open-wireless-debugging.md#computer-usb-problems).

#### A conexão continua falhando

1. Se você usa a depuração sem fio do sistema, confira se ela continua ativada. Se usava a porta fixa 5555, normalmente será preciso ativá-la de novo após reiniciar o celular.
2. Para conectar outro celular, tablet ou uma TV, conecte os dois dispositivos à mesma rede Wi-Fi. Se a rede de convidados impedir a comunicação entre dispositivos, use outra rede.
3. Se você usa a depuração sem fio do sistema, confira o endereço IP e a porta de conexão na página principal de “Depuração sem fio” do dispositivo que quer conectar. Se usa a porta fixa 5555, confira os dados nas [instruções de conexão com porta fixa](open-wireless-debugging.md#connect-in-adb-toolbox).

**Para usar um computador**: se o celular tiver Android 5.0 ou superior e aceitar ADB, siga as instruções para [ativar a depuração sem fio pelo computador](open-wireless-debugging.md#prepare-phone). Isso também vale para Android 11 e versões posteriores.

**Se o computador já informou que a ativação foi concluída**: não é preciso emparelhar. Confira o tipo de conexão, o IP e a porta nas [instruções para conectar no adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Se a depuração desativar sozinha ou a depuração USB parar no modo “Somente carregar”**: consulte as [configurações do dispositivo para interrupções na depuração USB](device-debugging-restrictions.md#usb-debugging), conforme o modelo.

Se precisar emparelhar de novo, siga as instruções para o dispositivo que você quer conectar.

Seu próprio celular: [emparelhar pela notificação](local-connection.md#section-2).

Outro celular ou tablet: [emparelhar manualmente](remote-connection.md#section-2).

Se o próprio celular já está emparelhado, mas não conecta: [restabelecer a conexão local](local-connection.md#connection-check).

#### Conectado, mas a ferramenta apresenta um erro

1. Na página “Dispositivos” do adb toolbox, toque na engrenagem à direita do dispositivo e selecione “Desconectar”.
2. Conecte o dispositivo de novo e selecione “Selecionar dispositivo” no menu da engrenagem à direita.
3. Abra novamente a ferramenta que apresentou o erro.

Se o erro persistir, procure atualizações no mesmo lugar de onde você baixou o aplicativo e abra-o novamente. Se instalou pelo Google Play, confira se há uma atualização na [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

A desinstalação pode apagar os dados do aplicativo. Antes de reinstalar, salve seus arquivos e configurações e confirme que o aplicativo ainda está disponível no lugar de onde você o baixou.

<a id="faq-unauthorized-device"></a>

### O que fazer quando o ADB mostra `unauthorized`?

Se aparecer `unauthorized` ou `$ADB_VENDOR_KEYS`, geralmente é porque a depuração ainda não foi autorizada no celular que você quer conectar. Se a conexão for por USB ou porta fixa, desbloqueie esse celular e autorize a conexão. Se for por código de emparelhamento, exclua o emparelhamento antigo nesse celular e emparelhe novamente.

1. Primeiro, desbloqueie o celular que você quer conectar. Para uma conexão USB, abra o Open Wireless Debugging no computador. Para uma conexão por porta fixa, toque em “Conectar” no adb toolbox.
2. Toque em “Permitir” quando o celular solicitar a autorização de depuração. Depois de autorizar uma conexão por porta fixa, confira se o dispositivo aparece como “Conectado” na página “Dispositivos” do adb toolbox.

Se o aviso de falta de autorização continuar após o emparelhamento sem fio, abra “Depuração sem fio” no celular que você quer conectar, exclua o emparelhamento do adb toolbox e emparelhe novamente.

Seu próprio celular: [emparelhar pela notificação](local-connection.md#section-2).

Outro celular ou tablet: [emparelhar manualmente](remote-connection.md#section-2).

Se a conexão continuar sem autorização, você pode redefinir a chave ADB do adb toolbox. Outros dispositivos que já autorizaram esse aplicativo também podem precisar de um novo emparelhamento ou de uma nova autorização.

#### Redefinir a chave

1. Nas configurações do adb toolbox, toque em “Redefinir chave ADB”.
2. Emparelhe novamente ou permita a conexão no celular.

<a id="faq-pairing-client-error"></a>

### O que fazer quando não é possível iniciar o cliente de emparelhamento?

Ao ver esse aviso, abra “Depuração sem fio” no celular que você quer conectar, exiba o código de emparelhamento e mantenha essa janela aberta.

1. Para conectar outro celular, primeiro conecte os dois à mesma rede Wi-Fi.
2. No celular que você quer conectar, desative e ative novamente a “Depuração sem fio” e toque em “Emparelhar dispositivo com código de emparelhamento”.
3. Mantenha a janela aberta e tente novamente com a porta e o código de emparelhamento que aparecem agora.

#### Ao conectar o próprio celular, a notificação de emparelhamento não aparece

1. Permita que o adb toolbox envie notificações nas configurações do sistema.
2. Volte à tela de configuração e toque em “Conectar”.

Você também pode selecionar “Método universal” e [preencher os dados de emparelhamento manualmente](#faq-wireless-pairing-code).

Se o emparelhamento continuar falhando, procure atualizações no lugar de onde você baixou o aplicativo e abra-o novamente para tentar outra vez. Se instalou pelo Google Play, confira as atualizações na [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Guia de emparelhamento sem fio do Android](https://developer.android.com/tools/adb#wireless)

Seu próprio celular: [emparelhamento local pela notificação](local-connection.md#section-2).

Outro celular ou tablet: [emparelhamento manual de outro celular ou tablet](remote-connection.md#section-2).

Se o emparelhamento falhar assim que você digitar o código ou ficar procurando o serviço de emparelhamento, siga as [verificações para falhas de emparelhamento sem fio](device-debugging-restrictions.md#wireless-pairing).

Se você tiver um computador, também pode [ativar a depuração sem fio pelo computador](open-wireless-debugging.md#prepare-phone) em celulares com Android 5.0 ou superior. A ativação é feita por USB. Depois, volte ao adb toolbox para conectar, sem precisar insistir no emparelhamento sem fio.

<a id="faq-adb-server"></a>

### O que fazer quando o serviço ADB não inicia ou não responde?

1. Abra a página “Dispositivos” do adb toolbox e toque em “Reiniciar” no cartão “Serviço ADB”.
2. Espere o serviço mostrar “Em execução” e conecte o dispositivo.
3. Toque na engrenagem à direita do dispositivo e selecione “Selecionar dispositivo”.
4. Altere a “Porta do serviço ADB” nas configurações somente se o erro informar que a porta está em uso.

A “Porta do serviço ADB” é usada pelo próprio toolbox.

Para conectar um celular ou uma TV, use a porta de conexão exibida nesse dispositivo.

<a id="faq-unstable-connection"></a>

### O que fazer quando a conexão ADB fica instável?

#### Ao usar a depuração sem fio comum

1. Confira se o celular continua conectado ao Wi-Fi e se a “Depuração sem fio” está ativada.
2. Depois de mudar de rede Wi-Fi ou reativar a depuração sem fio, confira o IP e a porta de conexão na página principal e atualize esses dados no adb toolbox.

**Se a porta fixa 5555 já estiver ativada**: para conectar o próprio celular, continue usando `127.0.0.1:5555`. Para conectar outro celular, confira o novo IP dele após a troca de rede e mantenha a porta `5555`.

#### A conexão cai apenas ao bloquear a tela ou deixar o aplicativo em segundo plano

1. Nas configurações do adb toolbox, toque em “Ignorar otimização de bateria” e permita que o aplicativo funcione em segundo plano.
2. Se o sistema tiver uma configuração separada para gerenciar a execução em segundo plano, permita que o adb toolbox funcione em segundo plano e conecte novamente.

Ao conectar o próprio celular, você pode desligar o Wi-Fi depois de ativar TCP/IP 5555. [Ativar a porta fixa na conexão local](local-connection.md#tcpip-on-pairing).

Normalmente é preciso reativar a porta fixa após reiniciar o celular. Se você a ativou pelo computador, siga as [instruções para reativar após reiniciar](open-wireless-debugging.md#after-restart). Se usou o emparelhamento pela notificação, veja [como restabelecer a conexão após reiniciar](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### O que fazer quando a conexão não se completa ou um comando demora para retornar?

#### A tela fica em “Conectando”

1. Se o dispositivo foi conectado por código de emparelhamento, confira se a “Depuração sem fio” está ativada e verifique o IP e a porta de conexão na página principal. Se você usa uma porta fixa, confirme que ela continua ativada. Normalmente é preciso reativá-la após reiniciar o celular.
2. Para conectar outro celular, confirme que os dois estão na mesma rede Wi-Fi e tente conectar de novo.

#### O dispositivo está conectado, mas o comando não retorna um resultado

1. Abra o “Terminal” e encontre uma janela que não esteja executando outro comando.
2. Digite `pwd` para ver o caminho da pasta atual.

**Se o caminho da pasta aparecer**: a conexão está funcionando. O comando anterior pode ainda estar processando arquivos ou dados.

**Se não aparecer nenhum resultado**: siga as instruções para [dispositivo conectado que não executa comandos](#faq-command-not-working), conecte novamente e tente outra vez.

Comandos que examinam muitos arquivos ou exibem muito conteúdo podem demorar. Comandos de registro em tempo real continuam em execução até você interrompê-los manualmente.

<a id="faq-multiple-devices"></a>

### Como selecionar um dispositivo quando há vários dispositivos ou emuladores?

Abra a página “Dispositivos” e toque em “Selecionar dispositivo” ao lado do celular, da TV ou do emulador que você quer usar. Espere aparecer “Dispositivo selecionado” e volte à ferramenta ou ao terminal.

1. Abra a página “Dispositivos” do adb toolbox. Se o dispositivo que você quer conectar não estiver na lista, toque em “Atualizar lista de dispositivos”.
2. Encontre o dispositivo que você quer usar, toque na engrenagem à direita e selecione “Selecionar dispositivo”.
3. Quando aparecer “Dispositivo selecionado”, volte ao terminal para digitar o comando.

Se você digita comandos ADB diretamente, por exemplo no terminal do computador, use o número de série para indicar o dispositivo desejado.

[Exemplos de comandos para selecionar um dispositivo](#r7-adb-设备选择命令) · [Documentação do Android sobre ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Comandos ADB para selecionar um dispositivo

Se você só quer ativar TCP/IP 5555, use o [Open Wireless Debugging](open-wireless-debugging.md): abra o aplicativo, selecione o celular e clique em “Enable wireless debugging”. Não é necessário instalar o ADB separadamente. Os exemplos abaixo mostram como selecionar um dispositivo manualmente.

Execute os comandos abaixo no computador. Se ainda não tiver o ADB, baixe o pacote para seu sistema na [página oficial do Platform-Tools](https://developer.android.com/tools/releases/platform-tools) e extraia os arquivos.

Entre na pasta `platform-tools` extraída e abra um terminal nessa pasta.

No Windows PowerShell, substitua `adb` no início do comando por `.\adb`; no macOS/Linux, por `./adb`. Mantenha os demais parâmetros.

1. Digite o comando abaixo para listar os dispositivos.

   ```sh
   adb devices
   ```

   A lista abaixo contém um celular, uma TV e um emulador. Use os identificadores exibidos no seu computador.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Encontre o dispositivo desejado e copie o identificador da primeira coluna. `device`, na segunda coluna, indica que ele está conectado. No exemplo acima:

   `R58N123ABCD`: celular conectado por cabo USB.

   `192.168.1.50:5555`: TV conectada por Wi-Fi.

   `emulator-5554`: emulador Android no computador.

   Use o identificador e a porta exibidos na sua lista de dispositivos.

3. A seguir, há um exemplo para celular e outro para TV. Substitua o identificador após `-s` pelo que você copiou e execute o comando.

   Ver a versão do Android do celular

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Ver a versão do Android da TV

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Confira a versão retornada pelo comando.

   Exemplo de saída (não digite):

   ```text
   14
   ```

   A saída `14` indica que o dispositivo selecionado usa Android 14. Seu dispositivo pode mostrar outra versão.

`-s` seleciona o dispositivo apenas para esse comando. Inclua `-s DEVICE_ID` também nos comandos seguintes. Substitua DEVICE_ID pelo identificador real do dispositivo.

Se a lista mostrar `unauthorized`, o dispositivo ainda não foi autorizado. Siga as [instruções para dispositivo não autorizado](#faq-unauthorized-device).

Se mostrar `offline`, há um problema de conexão. Siga as [verificações de conexão](#faq-connection-troubleshooting) para conectar novamente.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemas com o aplicativo e as ferramentas

<a id="faq-app-not-working"></a>

### O que fazer quando o adb toolbox não abre ou não funciona?

#### O aplicativo não abre ou fecha sozinho

1. Procure atualizações no lugar de onde você baixou o aplicativo. Se instalou pelo Google Play, abra a [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Abra o aplicativo novamente.

Se ainda não abrir após a atualização, tente reinstalar. A desinstalação pode apagar os dados do aplicativo. Antes, salve os arquivos e as configurações de que precisa e confirme que ainda pode baixar o aplicativo no mesmo lugar.

#### O aplicativo abre, mas as ferramentas não funcionam

1. Abra a página “Dispositivos” e confirme que o dispositivo que você quer usar aparece como “Conectado”.
2. Se o dispositivo não estiver conectado, confira a depuração, o IP e a porta nas [etapas de preparação da conexão](#faq-connection-setup).
3. Toque na engrenagem à direita do dispositivo e selecione “Selecionar dispositivo”.
4. Se apenas uma ferramenta apresentar erro, siga as [verificações para erros em uma ferramenta](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### O dispositivo aparece como “Conectado”, mas as ferramentas não abrem. O que fazer?

Na página “Dispositivos”, abra o menu da engrenagem ao lado do celular ou da TV conectados e toque em “Selecionar dispositivo”. Espere aparecer “Dispositivo selecionado” antes de abrir a ferramenta. Se ela ainda não abrir, reconecte e tente novamente.

1. Na página “Dispositivos” do adb toolbox, toque na engrenagem à direita do dispositivo e selecione “Desconectar”.
2. Reconecte o dispositivo e selecione “Selecionar dispositivo” no menu da engrenagem à direita.
3. Abra a ferramenta novamente.

Se o terminal executa comandos normalmente e apenas uma ferramenta não abre, siga as [instruções para erros em uma ferramenta](#faq-tool-errors).

Algumas ferramentas precisam ler informações do dispositivo ou acessar funções do sistema. Conseguir conectar não significa ter permissão para todas as operações.

Se aparecer um aviso de restrição de permissões ADB, encontre o erro nas [instruções sobre permissões de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions) e siga as etapas indicadas. Algumas operações continuam sujeitas às restrições do sistema.

<a id="faq-tool-errors"></a>

### O que fazer quando uma ferramenta apresenta um erro?

1. Na página “Dispositivos” do adb toolbox, encontre o dispositivo que você quer usar e confirme que ele aparece como “Conectado”.
2. Toque na engrenagem à direita e selecione “Selecionar dispositivo”.
3. Abra novamente a ferramenta, repita a operação e anote o erro completo ou faça uma captura de tela.
4. Se o erro persistir, anote o modelo do celular, a versão do Android e a versão do aplicativo. Ao enviar o relato, inclua o erro completo e diga em quais botões tocou antes de ele aparecer.
5. Antes de enviar uma captura de tela, oculte informações pessoais, como códigos de emparelhamento.
6. Envie o problema pela opção “Ideias de recursos · Feedback” do aplicativo ou por e-mail para `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### O aplicativo sempre abre a página “Informações do app” do Android. O que fazer?

Procure atualizações no lugar de onde você baixou o aplicativo e abra-o novamente. Se instalou pelo Google Play, confira as atualizações na [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### A página abre ao acessar um arquivo ou salvar uma captura de tela

1. Encontre o adb toolbox em “Configurações → Apps” e confira a permissão de acesso a arquivos.
2. No Android 11 ou superior, pesquise “Acesso a todos os arquivos” nas configurações, encontre o adb toolbox e permita o acesso. Em versões anteriores, permita o acesso ao armazenamento.
3. Volte ao adb toolbox e tente abrir o arquivo ou salvar a captura de tela novamente.

Se o aplicativo abrir “Informações do app” toda vez que iniciar, sem indicar qual permissão precisa ser concedida, use o feedback do aplicativo para relatar o que você fez antes de o problema ocorrer.

<a id="faq-libfs-error"></a>

### O que fazer quando `lib/arm/libfs.so` não pode ser acessado ou não é encontrado?

Leia a mensagem completa após `lib/arm/libfs.so`. Uma falha ao carregar um componente do aplicativo e um arquivo não encontrado em um comando exigem soluções diferentes.

1. Procure atualizações no lugar de onde você baixou o aplicativo. Se instalou pelo Google Play, abra a [página do adb toolbox no Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Após atualizar, abra o aplicativo novamente e repita a operação.
2. Se você digitou o comando, confira se ele usa um caminho de arquivo de uma versão antiga do aplicativo e se o arquivo ainda está nesse local.
3. Se o mesmo erro continuar aparecendo, envie pelo feedback do aplicativo a mensagem completa, a versão do aplicativo e o que você fez antes do erro.

<a id="faq-storage-permission"></a>

### Por que o aplicativo precisa acessar os arquivos do celular?

Para ver os arquivos do celular, salvar nele arquivos de outro dispositivo ou salvar capturas de tela, você precisa permitir que o adb toolbox acesse o armazenamento do celular.

No Android 11 ou superior, o sistema pede “Acesso a todos os arquivos”. Em versões anteriores, pede permissão de armazenamento.

Essa permissão vale apenas para o armazenamento local. Ao conectar outro celular, o acesso aos arquivos depende das permissões do sistema desse celular. As pastas privadas de outros aplicativos continuam protegidas. [Permissões de armazenamento compartilhado do Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Por que este aplicativo está no meu celular?

1. Abra “Configurações → Apps” no celular, encontre o adb toolbox e abra “Informações do app”.
2. Confira a origem da instalação ou os “Detalhes do app”. Se houver um link para a loja, abra-o e confira o nome do aplicativo e do desenvolvedor.

O aplicativo também pode ter sido instalado durante uma migração de celular ou a restauração de um backup. Só pelo nome não é possível saber quem o instalou. Se você não precisar mais dele, pode desinstalá-lo nas configurações do sistema.

<a id="faq-group-commands-and-permissions"></a>

## Comandos e permissões

<a id="faq-command-not-working"></a>

### O ADB está conectado, mas não executa comandos. O que fazer?

#### Confira a conexão primeiro

1. Abra a página “Dispositivos” do adb toolbox e confirme que o dispositivo que você quer usar aparece como “Conectado”.
2. Toque na engrenagem à direita do dispositivo e selecione “Selecionar dispositivo”.
3. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se já houver um terminal aberto para ele, use a mesma aba. Se não encontrar a lista, toque no ícone de casa para voltar a ela. Digite `pwd` e envie.

**Se o caminho da pasta aparecer**: a conexão funciona. Confira a digitação do comando original, o caminho do arquivo e as permissões.

#### Se não aparecer nenhum resultado

1. Volte à página “Dispositivos”, toque na engrenagem à direita do dispositivo e selecione “Desconectar”.
2. Abra o menu da engrenagem novamente, toque em “Selecionar dispositivo” e espere aparecer “Dispositivo selecionado”.
3. Volte ao terminal desse dispositivo e digite `pwd` novamente.

Se o comando informar uma restrição de permissões ADB, consulte as [permissões de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions). Se informar que o arquivo não existe, primeiro confirme que ele está no dispositivo conectado e depois confira o caminho.

<a id="faq-command-errors"></a>

### O que fazer quando um comando falha ou retorna um resultado incorreto?

1. Primeiro, confira na página “Dispositivos” qual dispositivo está selecionado. Seu celular e outro dispositivo podem ter caminhos de arquivo, versões do sistema e permissões diferentes.
2. Se o erro disser que o arquivo não foi encontrado, confirme que ele está no dispositivo conectado e confira o nome e o caminho completo.
3. Se o erro indicar falta de permissão, confira se o comando tenta ler arquivos privados de outro aplicativo ou alterar configurações protegidas do sistema.

Use o caminho completo do arquivo nesse dispositivo, por exemplo, `"/sdcard/Download/My File.txt"`. Substitua o exemplo pelo caminho real. Se o nome contiver espaços, coloque todo o caminho entre aspas.

Alguns comandos funcionam apenas em determinadas versões do Android ou modelos. Antes de executar um comando que apaga arquivos ou altera configurações do sistema, entenda o que ele faz.

<a id="faq-permission-denied"></a>

### O que fazer quando um comando retorna `Permission denied`?

`Permission denied` significa que o Android do dispositivo conectado bloqueou o comando. Confira o que ele tenta fazer e siga as instruções para o caso correspondente abaixo.

#### Ao ler arquivos privados de outro aplicativo

1. Esses arquivos são protegidos pelo sistema. No dispositivo onde estão os arquivos, abra o aplicativo original e procure uma opção de “Exportar” ou “Compartilhar”.
2. Se houver essa opção, salve os arquivos necessários em uma pasta comum, como “Downloads”, e volte ao adb toolbox para usá-los.

**Ao executar scripts**: o Android não permite executar arquivos diretamente no armazenamento compartilhado `/sdcard`. Siga as instruções para [executar um script no diretório temporário do ADB](#faq-sdcard-execute-permission).

**Ao alterar configurações do sistema**: algumas operações só podem ser executadas pelo sistema ou por aplicativos com permissões específicas.

Se o erro estiver relacionado a configurações ADB adicionais do celular, consulte as [configurações extras de depuração do dispositivo](device-debugging-restrictions.md#adb-permissions) para o modelo. Mesmo após alterá-las, o acesso a arquivos privados de outros aplicativos e a funções protegidas do sistema continua restrito.

<a id="faq-stdin-error"></a>

### O que fazer quando `sh: <stdin>` informa que algo não pode ser acessado ou não foi encontrado?

1. Confira a digitação do comando e o nome do arquivo.
2. Confirme que o arquivo está no dispositivo conectado.
3. Se o nome sozinho não for encontrado, use o caminho completo, como `/sdcard/Download/FILE_NAME`. Substitua FILE_NAME pelo nome do seu arquivo e ajuste o caminho para o local real.
4. Se o arquivo existe, mas continua inacessível, confira se o comando tem permissão para lê-lo.

`<stdin>` é a entrada padrão do shell; aqui, é o texto digitado no terminal. Leia o restante do erro para saber se o arquivo não foi encontrado ou se falta permissão de leitura.

<a id="faq-sdcard-execute-permission"></a>

### Por que não consigo dar permissão de execução a um script em `/sdcard`?

`/sdcard` é o armazenamento compartilhado do celular. O Android não permite executar scripts ou programas diretamente nesse local, e `chmod +x` não remove essa restrição.

#### Executar um script de shell em que você confia

1. No adb toolbox, abra o terminal do dispositivo que contém o script. O exemplo abaixo usa `example.sh` na pasta “Downloads” desse dispositivo.
2. Digite `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` para copiar o script para o diretório temporário do ADB. Substitua pelo caminho real do script. Se já existir um arquivo com o mesmo nome no diretório temporário, escolha outro nome de destino antes de copiar.
3. Após copiar, digite `sh "/data/local/tmp/example.sh"`. Se você alterou o nome de destino na etapa anterior, altere-o aqui também.

Se a cópia retornar um erro de permissão, confira se você pode ler o script e se o dispositivo permite que o ADB grave no diretório temporário. Se o erro aparecer somente durante a execução do script, identifique qual comando o sistema bloqueou.

<a id="faq-slow-commands"></a>

### O que fazer quando um comando demora muito?

1. Abra o “Terminal” e, em uma janela sem outro comando em execução, digite `pwd` para ver o caminho da pasta atual.
2. Se `pwd` também demorar, desconecte e conecte novamente. Ao conectar outro celular ou uma TV, confira também a estabilidade do Wi-Fi nos dois dispositivos.
3. Se apenas um comando demorar, confira se ele está examinando muitos arquivos ou exibindo muito conteúdo.

Comandos de registro em tempo real continuam em execução e normalmente precisam ser interrompidos manualmente.

<a id="faq-group-data-recovery"></a>

## Recuperação de dados

<a id="faq-deleted-files"></a>

### É possível recuperar arquivos excluídos?

O adb toolbox não recupera arquivos excluídos. A função “Extrair” só copia arquivos que ainda podem ser lidos no dispositivo.

Se você apagou algo por engano, confira a lixeira e os backups anteriores. Se não souber onde estão os backups, pergunte ao fabricante do celular.

#### Fotos e vídeos

1. Abra “Excluídos recentemente” ou a lixeira na galeria do celular. No Google Fotos, abra “Coleções → Lixeira”.
2. Selecione as fotos ou os vídeos e toque em “Restaurar”. [Guia de recuperação do Google Fotos](https://support.google.com/photos/answer/9343482)

#### Documentos e arquivos baixados

1. Abra o aplicativo usado para excluir o arquivo e procure a lixeira. No Files do Google, abra “Lixeira” pelo menu no canto superior esquerdo.
2. Selecione o arquivo e toque em “Restaurar”. Arquivos excluídos pelo terminal normalmente não vão para a lixeira desses aplicativos. [Guia de recuperação do Files](https://support.google.com/files/answer/10607740)

Se não encontrar o arquivo na lixeira, procure cópias em backups na nuvem, no computador ou em um cartão de memória.

Restaurar as configurações de fábrica apaga os dados locais existentes e não recupera arquivos excluídos por engano.

<a id="faq-sms-and-chat-recovery"></a>

### É possível recuperar SMS ou conversas?

O adb toolbox não recupera SMS ou conversas excluídas. Esses registros são armazenados pelo sistema ou pelo aplicativo de mensagens; para recuperá-los, confira os backups originais.

#### SMS

1. Pergunte primeiro ao fabricante onde fica o backup de SMS desse modelo e como restaurá-lo.
2. Se você usou o backup do Google, pesquise “Backup” nas configurações do sistema e confira se ele inclui SMS e MMS.
3. Antes de restaurar, confira o conteúdo do backup e o procedimento. [Backup e restauração do Android](https://support.google.com/android/answer/2819582)

Se for necessário redefinir o celular para restaurar os SMS, isso apagará os dados locais. Não redefina apenas para testar a recuperação.

#### Conversas

1. No aplicativo de mensagens original, procure opções de “Backup”, “Migração” ou o guia oficial de recuperação.
2. Confira a conta usada no backup e a data em que ele foi feito.
3. Confira se a restauração substituirá as conversas atuais e salve antes as mensagens recentes importantes.

<a id="faq-group-features-and-learning"></a>

## Funções e aprendizado

<a id="faq-capabilities"></a>

### O que o adb toolbox pode fazer?

Depois de conectar e selecionar um celular, tablet ou uma TV, você pode executar comandos, ver registros, gerenciar aplicativos e transferir arquivos. Também há ferramentas para capturas de tela, controle remoto da TV, entrada de texto e consulta de CPU, memória e bateria.

As funções disponíveis dependem da versão do Android, do modelo e das permissões concedidas pelo sistema.

<a id="faq-photos-and-videos"></a>

### Posso ver imagens e vídeos de outro dispositivo?

Você pode reproduzir os vídeos diretamente no navegador, sem baixá-los antes.

1. Na página “Dispositivos”, conecte e selecione o dispositivo que contém as imagens ou os vídeos.
2. Abra “Arquivos do dispositivo” e entre na pasta das imagens ou dos vídeos. A lista mostra miniaturas desses arquivos.
3. Toque no nome do arquivo para abrir a prévia. Para um vídeo, toque em reproduzir no navegador.

Se a reprodução falhar, confira se o navegador aceita o formato do vídeo. Para salvar imagens ou vídeos no celular, siga as etapas abaixo com a opção “Extrair do dispositivo”.

#### Salvar imagens ou vídeos no celular

1. Abra “Configurações → Arquivos locais → Pasta padrão de extração”. Entre na pasta de destino e toque em “Definir como diretório padrão de extração”.
2. Volte a “Arquivos do dispositivo”, encontre o arquivo, toque nos três pontos à direita e em “Extrair do dispositivo”.
3. Quando aparecer “Salvo com sucesso”, abra a pasta escolhida no gerenciador de arquivos do celular.

<a id="faq-scheduled-screenshots"></a>

### Posso programar ou repetir capturas de tela?

Sim. Selecione o dispositivo e abra “Captura de tela”. Para uma única captura, use “Captura de tela atrasada”; para capturas em intervalos regulares, use “Captura de tela em loop”. As imagens são salvas na pasta configurada para capturas de tela.

#### Captura de tela atrasada

1. Escolha a “Pasta de capturas de tela” nas “Configurações” do adb toolbox.
2. Selecione o dispositivo, abra “Captura de tela” e toque em “Captura de tela atrasada” no menu de ações. Se o sistema pedir acesso aos arquivos, toque em “Permitir”.
3. Digite um tempo entre 1 e 60 segundos e toque na marca de confirmação no canto superior direito para iniciar a contagem. Quando ela terminar, procure a imagem na pasta escolhida.
4. Ao conectar o próprio celular, você pode abrir o aplicativo que quer capturar, mas mantenha a ferramenta de captura aberta.

#### Captura de tela em loop

1. No menu de ações de “Captura de tela”, toque em “Captura de tela em loop”, informe um intervalo de 1 a 60 segundos e toque na marca de confirmação no canto superior direito. Cada imagem será salva na “Pasta de capturas de tela”.
2. Mantenha o dispositivo conectado. Para encerrar, toque no ícone de parar no canto inferior direito da ferramenta.

Se a ferramenta pedir uma pasta primeiro, escolha-a e toque novamente em “Captura de tela atrasada” ou “Captura de tela em loop”. Mantenha a conexão e não troque o dispositivo selecionado durante a contagem. A contagem continua ao abrir outras páginas. Para encerrá-la, toque em parar ou feche a ferramenta de captura.

<a id="faq-shell-profiles"></a>

### Como usar o histórico de comandos e as configurações do shell?

#### Executar um comando anterior novamente

1. Na barra do “Terminal”, toque no ícone de histórico em forma de relógio para ver os comandos anteriores.
2. Toque em um comando do histórico para colocá-lo no campo de entrada. Ele não será executado nesse momento.
3. Antes de executar, confira o dispositivo selecionado, os caminhos e os parâmetros do comando.

#### Usar uma configuração salva

1. Em “Configurações → Variáveis de ambiente” do adb toolbox, salve as variáveis, os aliases de comandos ou o `PATH` que você costuma usar. O `PATH` define em quais pastas procurar comandos.
2. Volte ao terminal, expanda a barra de ferramentas e toque no ícone de configuração em forma de terminal para abrir “Aplicar variáveis de ambiente”.
3. Selecione a configuração local ou remota desejada. Quando aparecer “Variáveis de ambiente aplicadas”, digite o comando.

Depois de trocar de dispositivo, confira se os caminhos usados no comando existem nele.

<a id="faq-apk-backup-and-installation"></a>

### Onde posso salvar ou instalar um APK?

Para salvar o pacote de um aplicativo instalado, toque em “Extrair este aplicativo” na página de detalhes. Se o arquivo obtido for um APK que pode ser instalado sozinho, abra-o no gerenciador de arquivos do sistema.

Ao tocar em um APK nas ferramentas de arquivos do adb toolbox, aparece um aviso e depois o menu de ações do arquivo. [Permissão de instalação do Google Play](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Salvar o pacote de instalação

1. Na página “Dispositivos”, selecione o dispositivo em que o aplicativo está instalado, abra “Aplicativos” e entre nos detalhes dele.
2. Toque em “Extrair este aplicativo”. Se o celular pedir acesso aos arquivos, permita. Se ainda não houver uma pasta de destino configurada, escolha uma quando solicitado.
3. Quando aparecer “Salvo com sucesso”, abra o caminho informado no gerenciador de arquivos do celular.

O pacote contém apenas os arquivos necessários para instalar o aplicativo, sem conversas, contas ou configurações. Salve esses dados separadamente pelo aplicativo original ou pelo backup do Android. [Backup e restauração do Android](https://support.google.com/android/answer/2819582)

Alguns aplicativos são formados por vários APKs. Salvar apenas um deles pode não ser suficiente para reinstalar. Nesse caso, instale pela loja original ou peça ao responsável pelo aplicativo um pacote completo compatível com seu dispositivo. [Pacotes de aplicativos Android](https://developer.android.com/guide/app-bundle/)

#### Instalar um APK independente

1. Confirme que o pacote vem de uma fonte confiável e abra o APK no gerenciador de arquivos do sistema, no dispositivo em que você quer instalar o aplicativo.
2. Conclua a instalação com o instalador do sistema. Se o aplicativo estiver no Google Play, você também pode instalá-lo diretamente pela loja.

<a id="faq-battery-simulation"></a>

### Para que serve a simulação de bateria?

A simulação altera temporariamente o nível de bateria ou o estado de carregamento exibido pelo sistema. Por exemplo, você pode reduzir o nível informado para ver se aparece um aviso de bateria fraca. A simulação não altera a carga real nem inicia ou interrompe o carregamento.

1. Selecione o dispositivo, abra “Bateria” e toque em “Iniciar simulação de bateria”.
2. Defina o nível que você quer testar ou mude o estado de carregamento e confira os avisos no celular.
3. Ao terminar, toque em “Restaurar estado real da bateria”. A página volta a mostrar a carga e o estado de carregamento reais.

<a id="faq-learn-adb"></a>

### Onde posso aprender ADB?

Comece pelo [guia oficial do Android sobre ADB](https://developer.android.com/tools/adb).

O guia explica como conectar por Wi-Fi, listar e selecionar dispositivos e executar comandos de shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacidade e segurança

<a id="faq-suspicious-device"></a>

### O que fazer se eu suspeitar de invasão, malware ou monitoramento no celular?

1. Primeiro, entre em contato com o fabricante. Informe o modelo e os comportamentos estranhos e peça ajuda para verificar o celular.
2. Se o celular tiver Google Play, toque na sua foto de perfil na loja, abra “Play Protect → Configurações” e ative a verificação de aplicativos. [Verificações de segurança do Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Confira as atualizações de segurança nas configurações do sistema.
4. Se encontrar um acesso desconhecido, use outro dispositivo confiável para conferir os eventos de segurança e os dispositivos conectados à conta afetada. Em uma Conta do Google, essas informações ficam nas configurações de segurança da conta.

Se não conseguir entrar, use a recuperação oficial do serviço da conta. [Guia de segurança da Conta do Google](https://support.google.com/accounts/answer/6294825)

Se for realmente necessário restaurar as configurações de fábrica, salve os dados importantes e confirme que consegue abrir o backup e entrar na conta original antes de começar.

A redefinição apaga os dados locais do celular. [Antes de restaurar as configurações de fábrica](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Esqueci a senha da tela. O adb toolbox pode desbloquear o celular?

O adb toolbox não recupera nem ignora o PIN, o padrão ou a senha da tela de bloqueio. A verificação é feita pelo Android, e a opção “Desbloquear tela” do aplicativo também exige essa autenticação.

Entre em contato com o fabricante para consultar o procedimento oficial para seu modelo. [Guia de desbloqueio do Android](https://support.google.com/android/answer/7663172)

Se o fabricante recomendar uma redefinição, faça as verificações abaixo primeiro. Ela apaga os dados locais, e o celular pode pedir a confirmação da conta original depois.

#### Antes de redefinir

1. Confira se há backups anteriores. Alguns também exigem a senha de bloqueio original para serem restaurados.
2. Em outro dispositivo, confirme que você consegue entrar na conta original do celular.
3. Se você alterou a senha da Conta do Google recentemente, o Google recomenda esperar 24 horas antes de redefinir o celular.
4. Depois de conferir o backup e o acesso à conta, decida se vai seguir o procedimento de redefinição do fabricante. [Antes de restaurar as configurações de fábrica](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Quais dados o adb toolbox coleta?

O aplicativo registra informações de uso, como visitas a páginas, e coleta relatórios de falhas ou de falta de resposta para ajudar na investigação de problemas.

Os serviços envolvidos também podem processar o endereço IP, o modelo do dispositivo, as versões do sistema e do aplicativo, entre outras informações, ou estimar a região pelo IP.

Ao enviar feedback, o texto e os arquivos que você anexar também são enviados.

Para saber quais dados os serviços de anúncios e outros terceiros processam, como são usados e como entrar em contato conosco, consulte a [Política de Privacidade](https://nextaix.com/droidkit/privacy).

<a id="faq-tracking-components"></a>

### Por que ferramentas de análise identificam “rastreadores”?

Essas ferramentas podem classificar componentes de anúncios, estatísticas de uso e diagnóstico de falhas como “rastreadores”.

**Componentes de anúncios**: carregam e exibem anúncios.

**Estatísticas de uso**: mostram como as páginas e funções são usadas.

**Diagnóstico de falhas**: ajuda a investigar fechamentos inesperados, travamentos e falta de resposta.

Para saber quais dados são processados, consulte a [Política de Privacidade do adb toolbox](https://nextaix.com/droidkit/privacy) · [Falhas e ANRs no Firebase](https://firebase.google.com/docs/crashlytics/troubleshooting)

<a id="faq-malware-check"></a>

### O adb toolbox é malware?

O adb toolbox é uma ferramenta de depuração para gerenciar dispositivos Android autorizados. Se você tiver dúvidas sobre a versão instalada no celular, confira primeiro a origem da instalação.

1. Abra “Configurações → Apps” no celular, encontre o adb toolbox e abra “Informações do app” para conferir a origem da instalação ou os “Detalhes do app”.
2. Compare o desenvolvedor e os dados do aplicativo com os da página oficial na loja. [Página oficial do adb toolbox na loja](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### O adb toolbox pode monitorar o celular de outra pessoa?

O toolbox não tem função de monitoramento oculto. Antes de conectar o celular de outra pessoa, obtenha o consentimento dela e, no celular que será conectado, ative a depuração e permita a conexão.

<a id="faq-unauthorized-access"></a>

### O adb toolbox pode invadir dispositivos de outras pessoas?

O adb toolbox não ignora a senha de bloqueio nem a verificação da conta de outra pessoa. É preciso autorizar a depuração no celular antes de conectar. Se você esqueceu a senha do seu próprio celular, consulte o fabricante.
