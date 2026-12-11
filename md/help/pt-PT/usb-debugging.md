<a id="tutorial-usb-debugging"></a>

# Ativar a depuração USB no Android

Encontre o número da compilação e as opções de programador no Android, ative a depuração USB e autorize o computador. Inclui capturas completas e passos para resolver a falta de autorização ou o problema de o computador não reconhecer o telemóvel.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Ativar as opções de programador](#enable-developer-options)
- [Ativar a depuração USB](#turn-on-usb-debugging)
- [Ligar e autorizar o computador](#authorize-computer)
- [Confirmar a ligação](#connection-check)
- [Resolver problemas de depuração USB](#troubleshoot-usb-debugging)

Para utilizar ADB no computador com um telemóvel Android, ative primeiro a depuração USB no telemóvel e autorize a ligação do computador.

<a id="preparation-title"></a>

## Antes de começar

- Um cabo USB que permita transferir dados.
- Um telemóvel Android e um computador de confiança.

<a id="enable-developer-options"></a>

## Ativar as opções de programador

1. Abra «Definições → Acerca do telefone» e encontre «Número da compilação» (Build number), também chamado «Número de compilação» nalguns telemóveis. No Samsung Galaxy, costuma estar em «Acerca do telefone → Informações de software → Número de compilação». Se não encontrar, pesquise «Número da compilação» nas definições.

   ![«Número da compilação» (Build number) está no fim da página Acerca do telefone.](../assets/tutorials/t2.webp)

   «Número da compilação» (Build number) está no fim da página Acerca do telefone.

2. Toque sete vezes seguidas em «Número da compilação» e introduza o PIN ou a palavra-passe de bloqueio se solicitado. Quando surgir «Já é um programador» ou um aviso semelhante, volte às definições.


- A [documentação oficial das opções de programador do Android](https://developer.android.com/studio/debug/dev-options) indica onde encontrar o número da compilação noutros modelos.

<a id="turn-on-usb-debugging"></a>

## Ativar a depuração USB

1. Volte às «Definições» e abra «Opções de programador» (Developer options). Normalmente está em «Sistema»; também pode pesquisar diretamente nas definições.

   ![Em «Sistema», abra «Opções de programador» (Developer options).](../assets/tutorials/t3.webp)

   Em «Sistema», abra «Opções de programador» (Developer options).

2. Desça até à secção de depuração e ative «Depuração USB» (USB debugging). Quando surgir a confirmação, toque em «OK».

   ![«Depuração USB» (USB debugging) ativa nas opções de programador.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   «Depuração USB» (USB debugging) ativa nas opções de programador.


<a id="authorize-computer"></a>

## Ligar e autorizar o computador

1. Desbloqueie o telemóvel e ligue-o ao computador com um cabo USB para transferência de dados. Abra o Open Wireless Debugging no computador. Se já tiver o ADB instalado, também pode executar `adb devices` no terminal.

2. Quando o telemóvel mostrar «Permitir depuração USB?» e a impressão digital da chave RSA do computador, confirme que é o computador que acabou de ligar e toque em «Permitir».


<a id="connection-check"></a>

## Confirmar a ligação

1. Encontre o telemóvel na lista «USB devices» (Dispositivos USB) do Open Wireless Debugging. «Ready» (Pronto) indica que a ligação USB está a funcionar. Pode então [ativar a porta fixa 5555 pelo computador](open-wireless-debugging.md#run-tool).

2. Se o computador tiver Android Platform Tools instalado, execute `adb devices`. Se o comando não for encontrado, abra o terminal na pasta do Platform Tools. No Windows PowerShell, utilize `.\adb.exe devices`; no macOS ou Linux, utilize `./adb devices`. Se aparecer `device` junto ao número de série do telemóvel, está ligado. A [documentação oficial do Android sobre ADB](https://developer.android.com/tools/adb) explica os estados da lista de dispositivos.


<a id="troubleshoot-usb-debugging"></a>

## Resolver problemas de depuração USB


- **A opção não aparece ou está a cinzento.** Confirme primeiro que as opções de programador estão ativas e [procure as definições de depuração por marca ou sistema](device-debugging-restrictions.md#device-brands).
- **O pedido de autorização não aparece.** Desbloqueie o telemóvel, abra a aplicação no computador e desligue e volte a ligar o cabo. Se já aparecer «Ready» ou `device`, pode continuar.
- **O ADB indica `unauthorized`.** Consulte o pedido no telemóvel e toque em «Permitir». Se continuar sem autorização, toque em «Revogar autorizações de depuração USB» nas opções de programador. Isto apaga as autorizações de todos os computadores. Volte a ligar e toque em «Permitir» novamente.
- **O computador não reconhece o telemóvel.** Experimente outro cabo USB que transfira dados ou ligue diretamente a outra porta USB do computador. Se continuar sem encontrar o dispositivo, [verifique os controladores USB e as permissões](open-wireless-debugging.md#computer-usb-problems).
