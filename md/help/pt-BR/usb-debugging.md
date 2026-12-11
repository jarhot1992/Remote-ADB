<a id="tutorial-usb-debugging"></a>

# Ativar a depuração USB no Android

Encontre o número da versão e as opções do desenvolvedor no Android, ative a depuração USB e autorize o computador. Com capturas completas e instruções para quando o celular não está autorizado ou o computador não o reconhece.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Ativar as opções do desenvolvedor](#enable-developer-options)
- [Ativar a depuração USB](#turn-on-usb-debugging)
- [Conectar e autorizar o computador](#authorize-computer)
- [Confirmar a conexão](#connection-check)
- [Resolver problemas de depuração USB](#troubleshoot-usb-debugging)

Para usar ADB no computador com um celular Android, ative primeiro a depuração USB no celular e autorize a conexão do computador.

<a id="preparation-title"></a>

## Antes de começar

- Um cabo USB que permita transferir dados.
- Um celular Android e um computador em que você confia.

<a id="enable-developer-options"></a>

## Ativar as opções do desenvolvedor

1. Abra “Configurações → Sobre o telefone” e encontre “Número da versão” (Build number), também chamado de “Número da compilação” em alguns celulares. No Samsung Galaxy, normalmente fica em “Sobre o telefone → Informações do software → Número da compilação”. Se não encontrar, pesquise “Número da versão” nas configurações.

   ![“Número da versão” (Build number) fica no fim da página Sobre o telefone.](../assets/tutorials/t2.webp)

   “Número da versão” (Build number) fica no fim da página Sobre o telefone.

2. Toque sete vezes seguidas em “Número da versão” e digite o PIN ou a senha da tela de bloqueio se solicitado. Quando aparecer “Você já é um desenvolvedor” ou um aviso semelhante, volte às configurações.


- A [documentação oficial das opções do desenvolvedor do Android](https://developer.android.com/studio/debug/dev-options) mostra onde fica o número da versão em outros modelos.

<a id="turn-on-usb-debugging"></a>

## Ativar a depuração USB

1. Volte às “Configurações” e abra “Opções do desenvolvedor” (Developer options). Normalmente fica em “Sistema”; você também pode pesquisar pelo nome nas configurações.

   ![Em “Sistema”, abra “Opções do desenvolvedor” (Developer options).](../assets/tutorials/t3.webp)

   Em “Sistema”, abra “Opções do desenvolvedor” (Developer options).

2. Role até a seção de depuração e ative “Depuração USB” (USB debugging). Toque em “OK” quando aparecer a confirmação.

   ![“Depuração USB” (USB debugging) ativada nas opções do desenvolvedor.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   “Depuração USB” (USB debugging) ativada nas opções do desenvolvedor.


<a id="authorize-computer"></a>

## Conectar e autorizar o computador

1. Desbloqueie o celular e conecte-o ao computador com um cabo USB para transferência de dados. Abra o Open Wireless Debugging no computador. Se o ADB já estiver instalado, você também pode executar `adb devices` no terminal.

2. Quando o celular mostrar “Permitir depuração USB?” com a impressão digital da chave RSA do computador, confirme que é o computador que você acabou de conectar e toque em “Permitir”.


<a id="connection-check"></a>

## Confirmar a conexão

1. Encontre o celular na lista “USB devices” (Dispositivos USB) do Open Wireless Debugging. “Ready” (Pronto) indica que a conexão USB está funcionando. Você pode então [ativar a porta fixa 5555 pelo computador](open-wireless-debugging.md#run-tool).

2. Se o Android Platform Tools estiver instalado no computador, execute `adb devices`. Se o comando não for encontrado, abra o terminal na pasta do Platform Tools. No Windows PowerShell, use `.\adb.exe devices`; no macOS ou Linux, use `./adb devices`. Se aparecer `device` ao lado do número de série do celular, ele está conectado. A [documentação oficial do Android sobre ADB](https://developer.android.com/tools/adb) explica os estados da lista de dispositivos.


<a id="troubleshoot-usb-debugging"></a>

## Resolver problemas de depuração USB


- **A opção não aparece ou está acinzentada.** Confirme que as opções do desenvolvedor estão ativadas e [procure as configurações de depuração por marca ou sistema](device-debugging-restrictions.md#device-brands).
- **A autorização não aparece.** Desbloqueie o celular, abra o aplicativo no computador e desconecte e reconecte o cabo. Se já aparecer “Ready” ou `device`, você pode continuar.
- **O ADB mostra `unauthorized`.** Confira a solicitação no celular e toque em “Permitir”. Se continuar sem autorização, toque em “Revogar autorizações de depuração USB” nas opções do desenvolvedor. Isso apaga as autorizações de todos os computadores. Reconecte e toque em “Permitir” novamente.
- **O computador não reconhece o celular.** Use outro cabo USB que transfira dados ou conecte diretamente a outra porta USB do computador. Se o dispositivo continuar sem aparecer, [confira os drivers USB e as permissões](open-wireless-debugging.md#computer-usb-problems).
