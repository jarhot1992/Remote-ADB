<a id="tutorial-open-wireless-debugging"></a>

# Ativar a depuração sem fios pelo computador (Android 5.0 ou posterior)

Utilize o Open Wireless Debugging e um cabo USB de dados para ativar a porta fixa 5555 em telemóveis com Android 5.0 ou posterior que suportam ADB. Depois, ligue pelo adb toolbox.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Descarregar e extrair a aplicação](#download)
- [Ativar a depuração USB no telemóvel](#prepare-phone)
- [Ativar a depuração sem fios no computador](#run-tool)
- [Ligar o telemóvel no adb toolbox](#connect-in-adb-toolbox)
  - [Ligar o próprio telemóvel](#connect-own-phone)
  - [Ligar outro telemóvel](#connect-another-phone)
- [Confirmar a ligação](#connection-check)
- [Perguntas frequentes](#common-problems)
  - [O computador não abre a aplicação ou não reconhece o telemóvel](#computer-usb-problems)
  - [Falha ao ativar a depuração sem fios](#enable-problems)
  - [A ativação foi concluída, mas a ligação falha ou cai](#connection-problems)
  - [Dispositivos especiais](#device-debugging-restrictions)

Ligue o telemóvel ao computador por USB e utilize o Open Wireless Debugging para ativar a porta ADB `5555`. Depois de retirar o cabo, pode ligar ao telemóvel no adb toolbox. O telemóvel tem de ter Android 5.0 ou posterior, suportar ADB e permitir ativar a depuração USB.

1. [Escolha a versão para o computador](#download), descarregue e extraia o Open Wireless Debugging.

   [Descarregar v1.0.6 do GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver projeto no GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Ligue o telemóvel por cabo USB e [ative a depuração USB e autorize o computador](#prepare-phone).

3. Quando aparecer «Ready» em «USB devices», marque o telemóvel e clique em «Enable wireless debugging». Espere pela confirmação de ativação antes de retirar o cabo.

4. No adb toolbox, escolha [ligar o próprio telemóvel](#connect-own-phone) ou [ligar outro telemóvel](#connect-another-phone) e utilize a porta `5555`.


O adb toolbox exige Android 7.0 ou posterior. Para ligar um telemóvel com Android 5 ou 6, instale o adb toolbox noutro telemóvel e siga os [passos de ligação remota](#connect-another-phone).

<a id="preparation-title"></a>

## Antes de começar

- Prepare um computador e um cabo USB que transfira ficheiros.
- Mantenha o telemóvel desbloqueado e esteja atento ao pedido de autorização de depuração USB.

<a id="download"></a>

## Descarregar e extrair a aplicação

1. No Windows, escolha x64. No Mac, escolha a versão para Apple Silicon ou Intel consoante o processador. No Linux, escolha x64 ou ARM64 consoante o processador. Extraia todos os ficheiros do ZIP ou .tar.xz para a mesma pasta.


[Descarregar v1.0.6 do GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver projeto no GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Descarregar v1.0.6 do site oficial

- [Descarregar para Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Para computadores x64 com Windows 10 e 11. No Windows 11 ARM64, pode experimentar o modo de compatibilidade x64. · 17.0 MiB

  Extrair e abrir `Open Wireless Debugging.exe`

- [Descarregar para macOS com processador Apple](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Para Macs com processador Apple e macOS 12 ou posterior. · 13.6 MiB

  Extrair e abrir `Open Wireless Debugging.app`

- [Descarregar para macOS Intel](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Para Macs com processador Intel e macOS 12 ou posterior. · 14.8 MiB

  Extrair e abrir `Open Wireless Debugging.app`

- [Descarregar para Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Requer um ambiente gráfico Linux, GTK 3 e permissão de acesso a dispositivos USB. · 10.5 MiB

  Extrair e abrir `open-wireless-debugging`

- [Descarregar para Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Requer um ambiente gráfico Linux, GTK 3 e permissão de acesso a dispositivos USB. · 9.2 MiB

  Extrair e abrir `open-wireless-debugging`

<a id="prepare-phone"></a>

## Ativar a depuração USB no telemóvel

1. Abra «Definições → Acerca do telefone» e encontre «Número da compilação» (Build number), também chamado «Número de compilação» nalguns telemóveis. No Samsung Galaxy, costuma estar em «Acerca do telefone → Informações de software → Número de compilação». Se não encontrar, pesquise «Número da compilação» nas definições.

   ![«Número da compilação» (Build number) está no fim da página Acerca do telefone.](../assets/tutorials/t2.webp)

   «Número da compilação» (Build number) está no fim da página Acerca do telefone.

2. Toque sete vezes seguidas em «Número da compilação» e introduza o PIN ou a palavra-passe de bloqueio se solicitado. Quando surgir «Já é um programador» ou um aviso semelhante, volte às definições.

3. Volte às «Definições» e abra «Opções de programador» (Developer options). Normalmente está em «Sistema»; também pode pesquisar diretamente nas definições.

   ![Em «Sistema», abra «Opções de programador» (Developer options).](../assets/tutorials/t3.webp)

   Em «Sistema», abra «Opções de programador» (Developer options).

4. Desça até à secção de depuração e ative «Depuração USB» (USB debugging). Quando surgir a confirmação, toque em «OK».

   ![«Depuração USB» (USB debugging) ativa nas opções de programador.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   «Depuração USB» (USB debugging) ativa nas opções de programador.

5. Desbloqueie o telemóvel e ligue-o ao computador com um cabo USB para transferência de dados. Abra no computador o Open Wireless Debugging que acabou de extrair.

6. Quando o telemóvel mostrar «Permitir depuração USB?» e a impressão digital da chave RSA do computador, confirme que é o computador que acabou de ligar e toque em «Permitir».

   Se já autorizou este computador, o telemóvel pode não voltar a perguntar. Se o telemóvel não aparecer na lista ou continuar a precisar de autorização, siga os [passos para telemóvel não reconhecido pelo computador](#computer-usb-problems).


- Se ainda não estiver ligado, [verifique a autorização USB e o estado da ligação](usb-debugging.md#connection-check).
- Se não encontrar a depuração USB ou a opção estiver a cinzento, [procure as definições de depuração por marca](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Ativar a depuração sem fios no computador

1. Inicie a aplicação na pasta extraída. No Windows, abra `Open Wireless Debugging.exe`; no macOS, `Open Wireless Debugging.app`; no Linux, execute `open-wireless-debugging`. Para autorizar no telemóvel, siga os passos de [ativação da depuração USB e autorização do computador](#prepare-phone).

   ![A aplicação mostra «Plug in your Android device» enquanto aguarda a ligação USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   A aplicação mostra «Plug in your Android device» enquanto aguarda a ligação USB.

2. Encontre o telemóvel em «USB devices» (Dispositivos USB). Espere por «Ready» (Pronto), marque o telemóvel e clique em «Enable wireless debugging» (Ativar depuração sem fios). Se houver vários telemóveis ligados, marque apenas aqueles em que pretende ativar a depuração sem fios.

   Se o telemóvel nunca mostrar «Ready», siga os [passos para telemóvel não reconhecido pelo computador](#computer-usb-problems).

   ![Marque o telemóvel e clique em «Enable wireless debugging» no canto inferior direito.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Marque o telemóvel e clique em «Enable wireless debugging» no canto inferior direito.

3. Enquanto aparecer «Enabling…», mantenha o cabo ligado e espere pela confirmação de ativação no computador.

   ![«Enabling…» indica que a depuração sem fios está a ser ativada.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   «Enabling…» indica que a depuração sem fios está a ser ativada.

4. Quando aparecer «Wireless debugging is on» a verde junto do telemóvel, pode retirar o cabo. Algumas versões mostram «Wireless debugging enabled».

   Em seguida, utilize o adb toolbox para [ligar o próprio telemóvel](#connect-own-phone) ou [ligar outro telemóvel](#connect-another-phone).

   ![O endereço IP e a porta do telemóvel aparecem abaixo do aviso verde.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   O endereço IP e a porta do telemóvel aparecem abaixo do aviso verde.


<a id="connect-in-adb-toolbox"></a>

## Ligar o telemóvel no adb toolbox


<a id="connect-own-phone"></a>

### Ligar o próprio telemóvel

1. No telemóvel em que acabou de ativar a depuração sem fios, abra o adb toolbox. Em «Dispositivos», toque em «Adicionar novo dispositivo» e escolha «Ligação local».

2. Escolha «Método universal» e toque em «Continuar». Se aparecer «Guia de introdução», toque em «OK» e volte ao topo da página. Desative «Código de emparelhamento» (Pairing code).

3. Introduza `127.0.0.1` no IP e `5555` na porta de ligação e toque em «Ligar». Não precisa de ativar o Wi-Fi para ligar o próprio telemóvel.


<a id="connect-another-phone"></a>

### Ligar outro telemóvel

1. Ligue primeiro os dois telemóveis à mesma rede Wi-Fi.

2. Anote o IP do outro telemóvel na aplicação do computador. Se não aparecer, consulte-o nas definições de Wi-Fi desse telemóvel.

3. No seu telemóvel, abra o adb toolbox. Em «Dispositivos», toque em «Adicionar novo dispositivo» e escolha «Ligação remota».

4. Escolha «Método universal» e toque em «Continuar». Se aparecer «Guia de introdução», toque em «OK» e volte ao topo da página. Desative «Código de emparelhamento» (Pairing code).

5. Em «Endereço IP/Nome de domínio» (IP address or domain), introduza o IP que anotou. Em «Porta de ligação» (Connection port), introduza `5555` e toque em «Ligar» (Connect). `192.0.2.10:5555` na imagem é um exemplo; utilize o IP real do telemóvel de destino.

   ![Introduza o IP do outro telemóvel e a porta de ligação 5555.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Introduza o IP do outro telemóvel e a porta de ligação 5555.


<a id="connection-check"></a>

## Confirmar a ligação

1. Volte à página «Dispositivos» do adb toolbox e confirme que o telemóvel aparece como «Ligado».

2. Toque na roda dentada à direita do nome do telemóvel e em «Selecionar este dispositivo». Quando surgir «Dispositivo selecionado», abra o terminal.

3. Abra o «Terminal» e toque no cartão com o nome deste dispositivo na «Lista de dispositivos». Se o terminal já estiver aberto, mude para o respetivo separador. Introduza `pwd` e envie. Se aparecer um caminho de pasta, incluindo apenas `/`, o terminal deste dispositivo está a responder.

   Se o comando não devolver resultados, siga os passos para [dispositivo ligado que não executa comandos](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Perguntas frequentes


<a id="computer-usb-problems"></a>

### O computador não abre a aplicação ou não reconhece o telemóvel

#### O Mac não consegue verificar o programador

1. Tente abrir a aplicação. Depois, em «Definições do Sistema → Privacidade e Segurança», clique em «Abrir mesmo assim» e confirme. Se o Mac for gerido por uma organização, contacte o administrador.

- [Instruções da Apple para abrir aplicações](https://support.apple.com/102445)

#### O telemóvel não aparece na lista ou é necessário permitir a depuração USB

1. Desbloqueie o telemóvel e confirme que a depuração USB está ativa. Se aparecer «Permitir depuração USB», toque em «Permitir».
2. Se o telemóvel continuar ausente da lista, desligue e volte a ligar o cabo. Também pode experimentar outro cabo que transfira ficheiros ou outra porta USB.


#### O Windows continua sem reconhecer o telemóvel ou o Linux indica falta de permissão USB

1. No Windows, instale o [controlador USB do fabricante do telemóvel](https://developer.android.com/studio/run/oem-usb). O Windows em ARM exige um controlador compatível com ARM64.
2. Se o Linux indicar falta de permissão USB, siga os [passos de configuração de depuração USB do Android](https://developer.android.com/studio/run/device#setting-up) para dar acesso USB à conta atual do computador.
3. Depois de instalar o controlador ou configurar as permissões, desligue e volte a ligar o cabo e abra a aplicação novamente.


#### A lista de dispositivos atualiza continuamente ou o telemóvel desaparece da lista

1. Se tiver outras ferramentas de depuração abertas no computador, feche-as e volte a abrir o Open Wireless Debugging. Se o telemóvel continuar a desligar, procure atualizações para as ferramentas de depuração do computador.


<a id="samsung-older-adb-detection"></a>

#### Uma versão antiga do ADB no computador não reconhece o telemóvel Samsung

1. Se a ferramenta de depuração incluir o ADB, atualize-a e tente novamente. Se instalou o Platform-Tools da Google separadamente, atualize para a versão 36.0.2 ou posterior.

- [Notas de versão do Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Falha ao ativar a depuração sem fios

#### O botão de ativação não está disponível

1. Se aparecer «Enabling…», espere que termine. Se o botão continuar indisponível, confirme que marcou um telemóvel com o estado «Ready».


#### A ativação falhou depois de clicar no botão

1. Leia o erro junto do dispositivo. Se faltar autorização, toque em «Permitir» no telemóvel. Se a ligação caiu, desligue e volte a ligar o cabo.
2. Clique em «Retry» (Tentar novamente) junto do dispositivo. Se a ativação falhou em vários telemóveis, clique em «Retry failed devices» (Tentar novamente nos dispositivos com falha) para repetir em todos.
3. Nos telemóveis com Android 11 ou posterior e «Depuração sem fios» nas definições, também pode [emparelhar diretamente no telemóvel](local-connection.md).


<a id="connection-problems"></a>

### A ativação foi concluída, mas a ligação falha ou cai

#### O computador confirma a ativação, mas o adb toolbox não liga

1. Para o próprio telemóvel, confirme o endereço e a porta nos [passos de ligação local](#connect-own-phone) e verifique se «Código de emparelhamento» está desativado.
2. Para outro telemóvel, confirme o IP e a porta dele nos [passos de ligação remota](#connect-another-phone). Ambos têm de estar na mesma rede Wi-Fi. As redes de convidados podem impedir a ligação entre dispositivos.


<a id="after-restart"></a>

#### O telemóvel reiniciou ou mudou de Wi-Fi

1. Depois de reiniciar, normalmente tem de voltar a ligar o telemóvel ao computador por USB e [reativar a depuração sem fios](#run-tool) com a mesma aplicação.
2. Se apenas mudou de Wi-Fi, ligue ambos os telemóveis à mesma rede e volte a ligar com o novo IP do outro telemóvel e a porta anterior. Se a porta fixa continuar ativa, não precisa de a reativar pelo computador.


<a id="device-debugging-restrictions"></a>

### Dispositivos especiais

<a id="chromebook-144-develop-android-apps-missing"></a>

#### «Desenvolver aplicações Android» não aparece depois de atualizar o Chromebook

1. Procure atualizações em «Definições → Acerca do ChromeOS» e depois procure «Desenvolver aplicações Android» nas definições do ambiente de desenvolvimento Linux.


<a id="managed-chromebook-adb"></a>

#### Um Chromebook gerido pela escola ou empresa não permite ativar o ADB

1. Se o Chromebook é gerido pela escola ou empresa, pergunte ao administrador se é possível ativar a depuração ADB.

- [Restrições de depuração ADB do ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Outro computador não encontra o Chromebook por USB

1. Procure o modelo do Chromebook na lista de compatibilidade para confirmar se suporta depuração USB e em que porta deve ligar o cabo. Se precisar de utilizar a rede, siga os passos de depuração pela rede do ChromeOS.

- [Modelos e portas USB para depuração no Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Passos de depuração pela rede no ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### O computador liga ao Waydroid, mas o telemóvel não

1. Na rede predefinida do Waydroid, o telemóvel não consegue aceder diretamente ao IP apresentado. No computador Linux que executa o Waydroid, siga os [passos oficiais do Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid) para ligar.

- [Passos oficiais de ligação ADB do Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Se não encontrar a opção de depuração ou não conseguir ligar com um código, consulte as [restrições de depuração por dispositivo](device-debugging-restrictions.md).
- Se a ligação funcionar, mas um comando indicar falta de permissão, consulte [o que fazer com Permission denied](FAQ.md#faq-permission-denied).
