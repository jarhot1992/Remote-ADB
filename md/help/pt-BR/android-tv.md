<a id="tutorial-android-tv"></a>

# Conectar uma Android TV

Ative a depuração em uma Android TV ou TV box que aceite ADB pela rede. No celular, informe o código de emparelhamento ou o endereço e a porta da TV. Depois de conectar, use o celular como controle remoto.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Ativar a depuração na TV](#section-1)
- [Se a TV fornecer um código de emparelhamento](#section-2)
- [Se a TV fornecer apenas IP e porta](#section-3)
- [Confirmar a conexão](#connection-check)

Este tutorial é para Android TVs e TV boxes que aceitam depuração ADB pela rede. Se a TV fornecer um código de emparelhamento, emparelhe primeiro pelo celular. Se o fabricante permitir conexão direta, preencha no adb toolbox o endereço e a porta da TV. Depois de conectar e selecionar a TV, abra “Controle remoto da TV” e tente mover a seleção na tela.

<a id="preparation-title"></a>

## Antes de começar

- Conecte o celular e a TV à mesma rede Wi-Fi e tenha o controle remoto em mãos.
- O emparelhamento padrão do Android TV com código de seis dígitos exige Android 13 ou superior. Se a TV tiver “Emparelhar dispositivo com código de emparelhamento”, siga as [etapas de emparelhamento da TV](#section-2). Consulte a [documentação de depuração sem fio do Android](https://developer.android.com/tools/adb#wireless).
- Se a depuração de rede já estiver ativada na TV e ela só exigir IP e porta, siga as [etapas para preencher o endereço e a porta](#section-3).
- Se a TV tiver apenas “Depuração USB”, consulte primeiro as instruções do fabricante para confirmar que esse modelo aceita conexão pela rede.
- Após conectar, você pode [confirmar a conexão da TV pelo terminal](#connection-check).
- Se a TV TCL mostrar endereço e porta indisponíveis após reiniciar, veja [como reconectar a TV TCL](#tcl-google-tv-debug-port-unavailable).
- A Fire TV mostra a porta 5555, mas não conecta? Primeiro, [confira se usa Fire OS ou Vega OS](#fire-tv-vega-os).

As telas de configuração podem variar conforme a versão do sistema. Use o endereço IP, as portas e o código de emparelhamento exibidos no dispositivo que você quer conectar.

<a id="section-1"></a>

## Ativar a depuração na TV

1. Abra as configurações da TV com o controle remoto, entre em “Preferências do dispositivo” (Device Preferences) e selecione “Sobre” (About).

   ![Abra as informações de versão em About (Sobre).](../assets/tutorials/t101.webp)

   Abra as informações de versão em About (Sobre).

2. Selecione “Número da compilação” e pressione o botão de confirmação do controle várias vezes até o aviso de ativação das opções do desenvolvedor.

   ![Selecione Android TV OS build (Número da compilação) e pressione o botão de confirmação várias vezes.](../assets/tutorials/t102.webp)

   Selecione Android TV OS build (Número da compilação) e pressione o botão de confirmação várias vezes.

3. Volte às preferências do dispositivo e abra “Opções do desenvolvedor”.

   ![Abra Developer options (Opções do desenvolvedor).](../assets/tutorials/t103.webp)

   Abra Developer options (Opções do desenvolvedor).

4. Ative a depuração USB ou a depuração ADB disponível na TV.

   ![Encontre a opção de depuração USB ou ADB nas opções do desenvolvedor.](../assets/tutorials/t104.webp)

   Encontre a opção de depuração USB ou ADB nas opções do desenvolvedor.

5. Se houver “Depuração sem fio”, abra e ative.

   ![Selecione Enabled para ativar a depuração sem fio.](../assets/tutorials/t105.webp)

   Selecione Enabled para ativar a depuração sem fio.


<a id="sony-bravia-developer-options"></a>

### As opções do desenvolvedor não aparecem na Sony BRAVIA mesmo após pressionar 7 vezes o número da versão

Para monitores profissionais Sony BRAVIA das séries BZ40P, BZ35P e BZ30P.

1. Pressione “Opções” no controle remoto, abra “Configurações → Sobre” e selecione “Número da versão do SO Android TV”.
2. Pressione o botão de confirmação 10 vezes seguidas e ative a depuração sem fio em “Configurações → Sistema → Opções do desenvolvedor”.

- [Manual dos monitores profissionais Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### A depuração USB está ativada na SHIELD TV, mas o computador não encontra o dispositivo

Se a SHIELD TV tiver duas portas USB-A e nenhuma porta Micro-USB para depuração, siga as etapas abaixo para conectar ao computador.

1. Confirme que a opção “Opções do desenvolvedor → Depuração USB” está ativada. Depois, conforme o manual do fabricante, conecte o computador à porta USB mais distante da HDMI.
2. Após a depuração, restaure o modo USB padrão antes de conectar novamente um pendrive, teclado ou outro periférico nessa porta.

- [Portas MTP e ADB da NVIDIA SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### A TV TCL mostra IP e porta, mas não encontro a opção do código de emparelhamento

Isso pode ocorrer nos modelos TCL 85Q9M Pro e 75Q9L Pro com a versão V8-0015T11-LF1V487.

1. Confira o modelo e a versão do firmware em “Configurações → Sobre” na TV.
2. Se, após ativar o ADB, a TV mostrar apenas o IP e a porta, sem “Emparelhar dispositivo com código de emparelhamento”, informe o modelo e a versão ao suporte da TCL e pergunte como autorizar a conexão nessa TV.


<a id="insignia-f30-developer-options-sign-in"></a>

### As opções do desenvolvedor não aparecem na Insignia F30 após pressionar 7 vezes

Se a Insignia F30 usa Fire OS e você ainda não entrou na conta Amazon, entre primeiro e procure as opções do desenvolvedor novamente.

1. Entre na sua conta Amazon na TV.
2. Abra “Configurações → Meu Fire TV → Sobre”, selecione o nome da TV e pressione o botão de confirmação do controle 7 vezes. Volte uma tela e procure “Opções do desenvolvedor”.

- [Preparação da Insignia F30 no Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Ativar a depuração ADB na Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### A Fire TV tem opções do desenvolvedor, mas não conecta pelo ADB

Para Fire TVs com Vega OS, como a Fire TV Stick 4K Select (2025).

1. Confira o sistema em “Configurações → Meu Fire TV → Sobre” ou procure o modelo na tabela de dispositivos da Amazon.
2. Se for Vega OS, siga as instruções de depuração VDA da Amazon. Mesmo que apareça a porta 5555, as etapas ADB deste tutorial não se aplicam.

- [Modelos e sistemas da Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Depuração no Amazon Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### A smart TV Fire TV tem uma porta USB, mas o computador não encontra um dispositivo ADB

Para TVs com Fire OS integrado, a Amazon orienta conectar o ADB por Wi-Fi.

1. Ative “Depuração ADB” nas opções do desenvolvedor da TV.
2. Conecte a TV e o dispositivo com adb toolbox à mesma rede Wi-Fi confiável e siga as [etapas para preencher o endereço e a porta](#section-3).

- [Depuração em smart TVs Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### O pendrive ou teclado para de funcionar após ativar a depuração USB na Fire TV

Para Fire TV com Fire OS e a opção separada “Depuração USB” ativada.

1. Ao terminar a depuração USB, desative “Depuração USB” nas opções do desenvolvedor da Fire TV.
2. Reconecte o pendrive ou teclado e confira se funciona.

- [Depuração USB da Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Se a TV fornecer um código de emparelhamento

1. Anote o IP e a porta de conexão na página principal de depuração sem fio da TV.

   ![Preencha o endereço com o IP da página principal e “Porta de conexão” com a porta dessa página.](../assets/tutorials/t106.webp)

   Preencha o endereço com o IP da página principal e “Porta de conexão” com a porta dessa página.

2. Na TV, abra a janela do código de emparelhamento, anote a porta e o código e mantenha a janela aberta.

3. No celular, abra o adb toolbox, entre em “Dispositivos” e toque em “Adicionar novo dispositivo → Conexão remota → Método universal → Continuar”.

4. Ative “Código de emparelhamento” e desative “Ativar TCP/IP 5555 (recomendado)”.

5. No celular, preencha o IP e a “Porta de conexão” da TV, exibidos na página principal de “Depuração sem fio”. Depois, preencha a “Porta de emparelhamento” e o “Código de emparelhamento” de seis dígitos, exibidos na janela de emparelhamento da TV.

   ![Preencha “Porta de emparelhamento” com a porta da janela e “Código de emparelhamento” com os seis dígitos.](../assets/tutorials/t107.webp)

   Preencha “Porta de emparelhamento” com a porta da janela e “Código de emparelhamento” com os seis dígitos.

6. No celular, toque em “Emparelhar” e espere o aviso “Dispositivo emparelhado. Agora você pode conectar.”

7. Toque em “Conectar”. Se a TV estiver emparelhada, mas não conectar, confira novamente o IP e a porta de conexão na página principal de “Depuração sem fio” da TV. Se a TV mudou de rede Wi-Fi, conecte o celular à mesma rede.


### O emparelhamento sem fio trava com o Chromecast conectado por cabo de rede

Se o emparelhamento não terminar em um Chromecast with Google TV com Android 14 conectado por cabo de rede, tente usar Wi-Fi.

1. Desconecte o cabo de rede e conecte o Chromecast e o celular à mesma rede Wi-Fi confiável.
2. Reabra “Depuração sem fio” no Chromecast e gere um novo código de emparelhamento.


<a id="section-3"></a>

## Se a TV fornecer apenas IP e porta

1. Confirme que a depuração de rede está ativada na TV. Se não encontrar a opção, pergunte primeiro ao fabricante se o modelo aceita esse tipo de conexão.

2. Procure o IP e a porta nas configurações da TV ou nas instruções do fabricante. A porta 5555 é comum, mas use a porta real da TV.

3. No adb toolbox do celular, selecione “Adicionar novo dispositivo → Conexão remota → Método universal” e toque em “Continuar”.

4. Desative “Código de emparelhamento”.

5. Preencha o IP e a porta de conexão da TV.

   ![Use o IP e a porta reais da TV.](../assets/tutorials/t20.webp)

   Use o IP e a porta reais da TV.

6. Toque em “Conectar”.

7. Se a TV pedir autorização de depuração, confirme com o controle remoto.


<a id="philips-tpm191e-network-adb"></a>

### A TV Philips não tem opção de código de emparelhamento e a primeira conexão aparece como não autorizada

Na primeira conexão por rede cabeada, estes modelos Philips podem mostrar um aviso de falta de autorização: 55OLED705/12, 43PUS7304/12 e 55PUS7334/12, com Android TV 12 (STT2.230526.001, 4215).

1. Ative “Depuração USB” nas opções do desenvolvedor da TV e confira o IP nas configurações de rede.
2. Conecte o celular à mesma rede doméstica da TV e use o IP da TV com a porta 5555. Quando aparecer “Permitir depuração USB” na TV, confirme com o controle remoto e conecte novamente.


<a id="tcl-home-assistant-adb-conflict"></a>

### O Home Assistant controla a TV TCL, mas o adb toolbox não conecta

Se a TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110) está sendo controlada pela integração “Android Debug Bridge” do Home Assistant, pause a integração e tente novamente.

1. Pause a integração “Android Debug Bridge” dessa TV no Home Assistant.
2. Volte ao adb toolbox e conecte a TV novamente.

- [Solução de problemas de conexão ADB do Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### O adaptador de rede USB da TV box desconecta ao ativar a depuração USB

Se a Xiaomi TV Box S de 3ª geração (MiTV-AFMU0, Google TV 14) usa um adaptador de rede USB e perde a rede ao ativar “Depuração USB”, use Wi-Fi primeiro.

1. Para continuar a depuração, conecte a TV box a uma rede Wi-Fi confiável e use o IP atual exibido nas configurações de rede.
2. Após terminar, desative “Depuração USB” e confirme que o adaptador de rede USB voltou a conectar.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### A TV Xiaomi ou REDMI não conecta após reiniciar

Se você usa uma Xiaomi ou REDMI MiTV-ASTP0 (mulan, Android 9), confira se “Depuração ADB” foi desativada após reiniciar.

1. Volte às opções do desenvolvedor da TV e reative a depuração ADB.
2. Confira o IP atual da TV nas configurações de rede e conecte novamente no adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### A conexão ADB da Insignia F30 cai quando a tela é desligada

Para a série Insignia F30 com Fire OS. A configuração abaixo exige que a TV tenha a opção “Usar comandos de voz com a tela desligada”.

1. Ative a tela com o controle remoto e conecte pelo adb toolbox.
2. Para manter a conexão com a tela desligada, abra “Configurações → Tela e sons → Controle de energia” e ative “Usar comandos de voz com a tela desligada”.
3. Desligue a tela e teste novamente. Essa opção aumenta o consumo em espera.

- [Quedas de conexão da Insignia F30 no Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Modo de baixo consumo da Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Após reiniciar, o emparelhamento funciona, mas “Endereço IP e porta” aparece como indisponível

Isso pode ocorrer nas TCL 65Q7D Pro (V8-T653T01-LF1V641) e TCL 65T8C (V8-T653T01-LF1V643), com Google TV (Android 14, UTT2.250416.001 AU02).

1. Espere a TV conectar ao Wi-Fi e desative e reative “Depuração sem fio”.
2. Se a 65T8C continuar mostrando indisponível e não estiver instalando uma atualização, desligue-a normalmente e depois desconecte e reconecte a alimentação para ligá-la novamente.
3. Quando “Endereço IP e porta” mostrar os valores, use o novo endereço e a nova porta de conexão no adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### O projetor mostra a depuração ativada, mas recusa a conexão pela rede

Se o ADB de um Aurzen BOOM air (Google TV, Android 11, versão RTMA.250416.043) foi desativado por comando, mas a opção “Depuração USB” continua aparecendo como ativada, tente reativar essa opção.

1. Nas opções do desenvolvedor do projetor, desative e reative “Depuração USB” e reinicie o projetor.
2. Conecte o celular e o projetor à mesma rede Wi-Fi confiável e siga as [etapas para preencher o endereço e a porta](#section-3). Nessa versão, você pode tentar a porta 5555.

- [Ajuda oficial do BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Confirmar a conexão

1. Na página “Dispositivos” do adb toolbox, confirme que a TV aparece como “Conectado”.
2. Toque na engrenagem à direita da TV, selecione “Selecionar dispositivo” e espere aparecer “Dispositivo selecionado”.
3. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se o terminal desse dispositivo já estiver aberto, selecione a aba dele. Digite `pwd` e envie. Se aparecer um caminho de pasta, inclusive apenas `/`, o terminal desse dispositivo está respondendo.
4. Se o comando não retornar resultado, siga as verificações para [dispositivo conectado que não executa comandos](FAQ.md#faq-command-not-working).
5. Abra “Controle remoto da TV”, pressione uma tecla direcional e confira se a seleção se move no menu da TV.
