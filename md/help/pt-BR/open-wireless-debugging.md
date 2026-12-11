<a id="tutorial-open-wireless-debugging"></a>

# Ativar a depuração sem fio pelo computador (Android 5.0 ou superior)

Use o Open Wireless Debugging e um cabo USB de dados para ativar a porta fixa 5555 em celulares com Android 5.0 ou superior que aceitam ADB. Depois, conecte pelo adb toolbox.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Baixar e extrair o aplicativo](#download)
- [Ativar a depuração USB no celular](#prepare-phone)
- [Ativar a depuração sem fio no computador](#run-tool)
- [Conectar o celular pelo adb toolbox](#connect-in-adb-toolbox)
  - [Conectar o próprio celular](#connect-own-phone)
  - [Conectar outro celular](#connect-another-phone)
- [Confirmar a conexão](#connection-check)
- [Perguntas frequentes](#common-problems)
  - [O computador não abre o aplicativo ou não reconhece o celular](#computer-usb-problems)
  - [A ativação da depuração sem fio falha](#enable-problems)
  - [A ativação funciona, mas a conexão falha ou cai](#connection-problems)
  - [Dispositivos especiais](#device-debugging-restrictions)

Conecte o celular ao computador por USB e use o Open Wireless Debugging para ativar a porta ADB `5555`. Depois de desconectar o cabo, conecte o celular no adb toolbox. O celular precisa ter Android 5.0 ou superior, aceitar ADB e permitir ativar a depuração USB.

1. [Escolha a versão para seu computador](#download), baixe e extraia o Open Wireless Debugging.

   [Baixar v1.0.6 pelo GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver projeto no GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Conecte o celular por cabo USB e [ative a depuração USB e autorize o computador](#prepare-phone).

3. Quando o celular mostrar “Ready” em “USB devices”, marque-o e clique em “Enable wireless debugging”. Espere o aplicativo confirmar a ativação antes de desconectar o cabo.

4. No adb toolbox, escolha [conectar o próprio celular](#connect-own-phone) ou [conectar outro celular](#connect-another-phone) e use a porta `5555`.


O adb toolbox exige Android 7.0 ou superior. Para conectar um celular com Android 5 ou 6, instale o adb toolbox em outro celular e siga as [etapas de conexão remota](#connect-another-phone).

<a id="preparation-title"></a>

## Antes de começar

- Prepare um computador e um cabo USB que transfira arquivos.
- Mantenha o celular desbloqueado e fique atento à autorização de depuração USB.

<a id="download"></a>

## Baixar e extrair o aplicativo

1. No Windows, escolha x64. No Mac, escolha a versão para Apple Silicon ou Intel conforme o chip. No Linux, escolha x64 ou ARM64 conforme o processador. Extraia todos os arquivos do ZIP ou .tar.xz para uma mesma pasta.


[Baixar v1.0.6 pelo GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver projeto no GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Baixar v1.0.6 pelo site oficial

- [Baixar para Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Para computadores x64 com Windows 10 e 11. No Windows 11 ARM64, você pode tentar o modo de compatibilidade x64. · 17.0 MiB

  Extrair e abrir `Open Wireless Debugging.exe`

- [Baixar para macOS Apple Silicon](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Para Macs com chip Apple e macOS 12 ou superior. · 13.6 MiB

  Extrair e abrir `Open Wireless Debugging.app`

- [Baixar para macOS Intel](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Para Macs com chip Intel e macOS 12 ou superior. · 14.8 MiB

  Extrair e abrir `Open Wireless Debugging.app`

- [Baixar para Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Exige um ambiente gráfico Linux, GTK 3 e permissão de acesso a dispositivos USB. · 10.5 MiB

  Extrair e abrir `open-wireless-debugging`

- [Baixar para Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Exige um ambiente gráfico Linux, GTK 3 e permissão de acesso a dispositivos USB. · 9.2 MiB

  Extrair e abrir `open-wireless-debugging`

<a id="prepare-phone"></a>

## Ativar a depuração USB no celular

1. Abra “Configurações → Sobre o telefone” e encontre “Número da versão” (Build number), também chamado de “Número da compilação” em alguns celulares. No Samsung Galaxy, normalmente fica em “Sobre o telefone → Informações do software → Número da compilação”. Se não encontrar, pesquise “Número da versão” nas configurações.

   ![“Número da versão” (Build number) fica no fim da página Sobre o telefone.](../assets/tutorials/t2.webp)

   “Número da versão” (Build number) fica no fim da página Sobre o telefone.

2. Toque sete vezes seguidas em “Número da versão” e digite o PIN ou a senha da tela de bloqueio se solicitado. Quando aparecer “Você já é um desenvolvedor” ou um aviso semelhante, volte às configurações.

3. Volte às “Configurações” e abra “Opções do desenvolvedor” (Developer options). Normalmente fica em “Sistema”; você também pode pesquisar pelo nome nas configurações.

   ![Em “Sistema”, abra “Opções do desenvolvedor” (Developer options).](../assets/tutorials/t3.webp)

   Em “Sistema”, abra “Opções do desenvolvedor” (Developer options).

4. Role até a seção de depuração e ative “Depuração USB” (USB debugging). Toque em “OK” quando aparecer a confirmação.

   ![“Depuração USB” (USB debugging) ativada nas opções do desenvolvedor.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   “Depuração USB” (USB debugging) ativada nas opções do desenvolvedor.

5. Desbloqueie o celular e conecte-o ao computador com um cabo USB para transferência de dados. Abra no computador o Open Wireless Debugging que você extraiu.

6. Quando o celular mostrar “Permitir depuração USB?” com a impressão digital da chave RSA do computador, confirme que é o computador que você acabou de conectar e toque em “Permitir”.

   Se o computador já foi autorizado, o celular pode não perguntar de novo. Se o celular não aparecer na lista ou ainda precisar de autorização, siga as [verificações para celular não reconhecido pelo computador](#computer-usb-problems).


- Se ainda não conectou, [confira a autorização USB e o estado da conexão](usb-debugging.md#connection-check).
- Se a opção de depuração USB não aparecer ou estiver acinzentada, [procure as configurações de depuração por marca](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Ativar a depuração sem fio no computador

1. Inicie o aplicativo na pasta extraída. No Windows, abra `Open Wireless Debugging.exe`; no macOS, `Open Wireless Debugging.app`; no Linux, execute `open-wireless-debugging`. Para autorizar no celular, siga as etapas de [ativação da depuração USB e autorização do computador](#prepare-phone).

   ![O aplicativo mostra “Plug in your Android device” enquanto espera a conexão USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   O aplicativo mostra “Plug in your Android device” enquanto espera a conexão USB.

2. Encontre o celular em “USB devices” (Dispositivos USB). Espere aparecer “Ready” (Pronto), marque o celular e clique em “Enable wireless debugging” (Ativar depuração sem fio). Se houver vários celulares conectados, marque apenas aqueles em que você quer ativar a depuração sem fio.

   Se o celular não mostrar “Ready”, siga as [verificações para celular não reconhecido pelo computador](#computer-usb-problems).

   ![Marque o celular e clique em “Enable wireless debugging” no canto inferior direito.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Marque o celular e clique em “Enable wireless debugging” no canto inferior direito.

3. Enquanto aparecer “Enabling…”, mantenha o cabo conectado e espere a confirmação de ativação no computador.

   ![“Enabling…” indica que a depuração sem fio está sendo ativada.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   “Enabling…” indica que a depuração sem fio está sendo ativada.

4. Quando aparecer “Wireless debugging is on” em verde ao lado do celular, você pode desconectar o cabo. Algumas versões mostram “Wireless debugging enabled”.

   Em seguida, use o adb toolbox para [conectar o próprio celular](#connect-own-phone) ou [conectar outro celular](#connect-another-phone).

   ![O IP e a porta do celular aparecem abaixo do aviso verde.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   O IP e a porta do celular aparecem abaixo do aviso verde.


<a id="connect-in-adb-toolbox"></a>

## Conectar o celular pelo adb toolbox


<a id="connect-own-phone"></a>

### Conectar o próprio celular

1. No celular em que você acabou de ativar a depuração sem fio, abra o adb toolbox. Na página “Dispositivos”, toque em “Adicionar novo dispositivo” e selecione “Conexão local”.

2. Selecione “Método universal” e toque em “Continuar”. Se aparecer “Guia para iniciantes”, toque em “OK” e role até o início da página. Desative “Código de emparelhamento” (Pairing code).

3. Use o IP `127.0.0.1` e a porta de conexão `5555` e toque em “Conectar”. Não é preciso ativar o Wi-Fi para conectar o próprio celular.


<a id="connect-another-phone"></a>

### Conectar outro celular

1. Conecte os dois celulares à mesma rede Wi-Fi primeiro.

2. Anote no aplicativo do computador o IP do outro celular. Se ele não aparecer, confira o IP nas configurações de Wi-Fi desse celular.

3. No seu celular, abra o adb toolbox. Na página “Dispositivos”, toque em “Adicionar novo dispositivo” e selecione “Conexão remota”.

4. Selecione “Método universal” e toque em “Continuar”. Se aparecer “Guia para iniciantes”, toque em “OK” e role até o início da página. Desative “Código de emparelhamento” (Pairing code).

5. Em “Endereço IP/Nome de domínio” (IP address or domain), preencha o IP que você anotou. Em “Porta de conexão” (Connection port), use `5555` e toque em “Conectar” (Connect). `192.0.2.10:5555` na imagem é um exemplo; use o IP real do celular que você quer conectar.

   ![Use o IP do outro celular e a porta de conexão 5555.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Use o IP do outro celular e a porta de conexão 5555.


<a id="connection-check"></a>

## Confirmar a conexão

1. Volte à página “Dispositivos” do adb toolbox e confirme que o celular aparece como “Conectado”.

2. Toque na engrenagem à direita do nome do celular e em “Selecionar dispositivo”. Quando aparecer “Dispositivo selecionado”, abra o terminal.

3. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se o terminal desse dispositivo já estiver aberto, selecione a aba dele. Digite `pwd` e envie. Se aparecer um caminho de pasta, inclusive apenas `/`, o terminal desse dispositivo está respondendo.

   Se o comando não retornar resultado, siga as verificações para [dispositivo conectado que não executa comandos](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Perguntas frequentes


<a id="computer-usb-problems"></a>

### O computador não abre o aplicativo ou não reconhece o celular

#### O Mac não consegue verificar o desenvolvedor

1. Tente abrir o aplicativo e depois abra “Ajustes do Sistema → Privacidade e Segurança”, clique em “Abrir Mesmo Assim” e confirme. Se o Mac for gerenciado por uma organização, entre em contato com o administrador.

- [Instruções da Apple para abrir aplicativos](https://support.apple.com/102445)

#### O celular não aparece na lista ou é preciso permitir a depuração USB

1. Desbloqueie o celular e confirme que a depuração USB está ativada. Se aparecer “Permitir depuração USB”, toque em “Permitir”.
2. Se o celular continuar sem aparecer, desconecte e reconecte o cabo. Você também pode trocar por um cabo que transfira arquivos ou usar outra porta USB.


#### O Windows ainda não reconhece o celular ou o Linux informa falta de permissão USB

1. No Windows, instale o [driver USB do fabricante do celular](https://developer.android.com/studio/run/oem-usb). O Windows em ARM exige um driver compatível com ARM64.
2. Se o Linux informar falta de permissão USB, siga as [etapas de configuração de depuração USB do Android](https://developer.android.com/studio/run/device#setting-up) para permitir o acesso USB à conta atual do computador.
3. Depois de instalar o driver ou configurar as permissões, desconecte e reconecte o cabo e abra o aplicativo novamente.


#### A lista de dispositivos atualiza sem parar ou o celular desaparece dela

1. Se houver outras ferramentas de depuração de celular abertas no computador, feche-as e abra o Open Wireless Debugging novamente. Se o celular continuar desconectando, confira se há atualizações para as ferramentas de depuração do computador.


<a id="samsung-older-adb-detection"></a>

#### Uma versão antiga do ADB no computador não reconhece o celular Samsung

1. Se a ferramenta de depuração inclui o ADB, atualize a ferramenta e tente novamente. Se você instalou o Platform-Tools do Google separadamente, atualize para a versão 36.0.2 ou superior.

- [Notas de versão do Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### A ativação da depuração sem fio falha

#### O botão de ativação não está disponível

1. Se aparecer “Enabling…”, espere terminar. Se o botão continuar indisponível, confirme que você marcou um celular com o estado “Ready”.


#### A ativação falhou depois de clicar no botão

1. Leia o erro ao lado do dispositivo. Se faltar autorização, toque em “Permitir” no celular. Se a conexão caiu, desconecte e reconecte o cabo.
2. Clique em “Retry” (Tentar novamente) ao lado do dispositivo. Se a ativação falhou em vários celulares, clique em “Retry failed devices” (Tentar novamente nos dispositivos com falha) para repetir em todos.
3. Em celulares com Android 11 ou superior e a opção “Depuração sem fio”, você também pode [emparelhar diretamente no celular](local-connection.md).


<a id="connection-problems"></a>

### A ativação funciona, mas a conexão falha ou cai

#### O computador confirma a ativação, mas o adb toolbox não conecta

1. Para o próprio celular, confira o endereço e a porta nas [etapas de conexão local](#connect-own-phone) e confirme que “Código de emparelhamento” está desativado.
2. Para outro celular, confira o IP e a porta dele nas [etapas de conexão remota](#connect-another-phone). Os dois celulares precisam estar na mesma rede Wi-Fi. Redes de convidados podem bloquear a comunicação entre dispositivos.


<a id="after-restart"></a>

#### O celular foi reiniciado ou mudou de rede Wi-Fi

1. Após reiniciar, normalmente é preciso conectar o celular ao computador por USB e [reativar a depuração sem fio](#run-tool) com o mesmo aplicativo.
2. Se apenas a rede Wi-Fi mudou, conecte os dois celulares à mesma rede e reconecte usando o novo IP do outro celular e a mesma porta. Se a porta fixa continuar ativada, não é preciso reativá-la pelo computador.


<a id="device-debugging-restrictions"></a>

### Dispositivos especiais

<a id="chromebook-144-develop-android-apps-missing"></a>

#### “Desenvolver apps Android” não aparece após atualizar o Chromebook

1. Confira as atualizações em “Configurações → Sobre o ChromeOS” e procure “Desenvolver apps Android” nas configurações do ambiente de desenvolvimento Linux.


<a id="managed-chromebook-adb"></a>

#### Um Chromebook gerenciado pela escola ou empresa não permite ativar o ADB

1. Se o Chromebook é gerenciado pela escola ou empresa, pergunte ao administrador se é possível ativar a depuração ADB.

- [Restrições de depuração ADB do ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Outro computador não encontra o Chromebook por USB

1. Procure o modelo do Chromebook na lista de compatibilidade para saber se aceita depuração USB e em qual porta conectar o cabo. Se for necessário usar a rede, siga as etapas de depuração pela rede do ChromeOS.

- [Modelos e portas USB para depuração no Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Depuração pela rede no ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### O computador conecta ao Waydroid, mas o celular não

1. Na rede padrão do Waydroid, o celular não consegue acessar diretamente o IP exibido. Conecte pelo computador Linux que executa o Waydroid, seguindo as [instruções oficiais do Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Instruções oficiais de conexão ADB do Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Se não encontrar a opção de depuração ou não conseguir conectar por código de emparelhamento, consulte as [restrições de depuração por dispositivo](device-debugging-restrictions.md).
- Se a conexão funcionar, mas um comando informar falta de permissão, veja [o que fazer com Permission denied](FAQ.md#faq-permission-denied).
