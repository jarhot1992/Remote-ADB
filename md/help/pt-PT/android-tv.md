<a id="tutorial-android-tv"></a>

# Ligar uma Android TV

Ative a depuração numa Android TV ou TV box que suporte ADB pela rede. No telemóvel, introduza o código de emparelhamento ou o endereço e a porta da televisão. Depois de ligar, pode utilizar o telemóvel como comando.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Ativar a depuração na televisão](#section-1)
- [Se a televisão fornecer um código de emparelhamento](#section-2)
- [Se a televisão fornecer apenas IP e porta](#section-3)
- [Confirmar a ligação](#connection-check)

Este tutorial aplica-se a televisões Android TV e TV boxes que suportam depuração ADB pela rede. Se a televisão fornecer um código, emparelhe primeiro pelo telemóvel. Se o fabricante permitir uma ligação direta, introduza no adb toolbox o endereço e a porta da televisão. Depois de ligar e selecionar a televisão, abra «Comando da TV» e experimente mover a seleção no ecrã.

<a id="preparation-title"></a>

## Antes de começar

- Ligue o telemóvel e a televisão à mesma rede Wi-Fi e tenha o comando à mão.
- O emparelhamento padrão do Android TV com código de seis dígitos exige Android 13 ou posterior. Se a televisão tiver «Emparelhar dispositivo com código de emparelhamento», siga os [passos de emparelhamento da televisão](#section-2). Consulte a [documentação de depuração sem fios do Android](https://developer.android.com/tools/adb#wireless).
- Se a depuração de rede já estiver ativada na televisão e só precisar de IP e porta, siga os [passos para introduzir o endereço e a porta](#section-3).
- Se a televisão tiver apenas «Depuração USB», consulte primeiro as instruções do fabricante para confirmar que esse modelo permite ligar pela rede.
- Depois de ligar, pode [confirmar a ligação da televisão no terminal](#connection-check).
- Se a televisão TCL indicar endereço e porta indisponíveis após reiniciar, consulte [como voltar a ligar a televisão TCL](#tcl-google-tv-debug-port-unavailable).
- A Fire TV mostra a porta 5555, mas não liga? Primeiro, [confirme se utiliza Fire OS ou Vega OS](#fire-tv-vega-os).

Os ecrãs de configuração podem variar consoante a versão do sistema. Utilize o endereço IP, as portas e o código de emparelhamento apresentados no dispositivo de destino.

<a id="section-1"></a>

## Ativar a depuração na televisão

1. Abra as definições da televisão com o comando, entre em «Preferências do dispositivo» (Device Preferences) e selecione «Acerca de» (About).

   ![Abra as informações da versão em About (Acerca de).](../assets/tutorials/t101.webp)

   Abra as informações da versão em About (Acerca de).

2. Selecione «Número da compilação» e prima repetidamente o botão de confirmação do comando até surgir o aviso de ativação das opções de programador.

   ![Selecione Android TV OS build (Número da compilação) e prima repetidamente o botão de confirmação.](../assets/tutorials/t102.webp)

   Selecione Android TV OS build (Número da compilação) e prima repetidamente o botão de confirmação.

3. Volte às preferências do dispositivo e abra «Opções de programador».

   ![Abra Developer options (Opções de programador).](../assets/tutorials/t103.webp)

   Abra Developer options (Opções de programador).

4. Ative a depuração USB ou a depuração ADB disponibilizada pela televisão.

   ![Encontre a opção de depuração USB ou ADB nas opções de programador.](../assets/tutorials/t104.webp)

   Encontre a opção de depuração USB ou ADB nas opções de programador.

5. Se existir «Depuração sem fios», abra e ative.

   ![Selecione Enabled para ativar a depuração sem fios.](../assets/tutorials/t105.webp)

   Selecione Enabled para ativar a depuração sem fios.


<a id="sony-bravia-developer-options"></a>

### As opções de programador não aparecem na Sony BRAVIA depois de premir 7 vezes o número da compilação

Para ecrãs profissionais Sony BRAVIA das séries BZ40P, BZ35P e BZ30P.

1. Prima «Opções» no comando, abra «Definições → Acerca de» e selecione «Número da compilação do SO Android TV».
2. Prima o botão de confirmação 10 vezes seguidas e ative a depuração sem fios em «Definições → Sistema → Opções de programador».

- [Manual dos ecrãs profissionais Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### A depuração USB está ativa na SHIELD TV, mas o computador não encontra o dispositivo

Se a SHIELD TV tiver duas portas USB-A e nenhuma Micro-USB para depuração, siga os passos abaixo para ligar ao computador.

1. Confirme que a opção «Opções de programador → Depuração USB» está ativa e, conforme o manual do fabricante, utilize a porta USB mais afastada da HDMI para ligar ao computador.
2. Depois da depuração, reponha o modo USB predefinido antes de voltar a ligar uma pen USB, teclado ou outro periférico nessa porta.

- [Portas MTP e ADB da NVIDIA SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### A televisão TCL mostra IP e porta, mas não encontro a opção do código de emparelhamento

Este problema pode ocorrer nos modelos TCL 85Q9M Pro e 75Q9L Pro, com a versão V8-0015T11-LF1V487.

1. Confirme o modelo e a versão do firmware em «Definições → Acerca de» na televisão.
2. Se, ao ativar o ADB, aparecerem apenas o endereço IP e a porta, sem «Emparelhar dispositivo com código de emparelhamento», indique o modelo e a versão ao apoio da TCL e pergunte como autorizar a ligação nessa televisão.


<a id="insignia-f30-developer-options-sign-in"></a>

### As opções de programador não aparecem na Insignia F30 depois de premir 7 vezes

Se a Insignia F30 utiliza Fire OS e ainda não iniciou sessão na conta Amazon, inicie sessão e procure novamente as opções de programador.

1. Inicie sessão na conta Amazon na televisão.
2. Abra «Definições → O meu Fire TV → Acerca de», selecione o nome da televisão e prima o botão de confirmação do comando 7 vezes. Volte ao ecrã anterior e procure «Opções de programador».

- [Preparação da Insignia F30 no Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Ativar a depuração ADB na Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### A Fire TV tem opções de programador, mas não liga por ADB

Para Fire TVs com Vega OS, como a Fire TV Stick 4K Select (2025).

1. Confirme o sistema em «Definições → O meu Fire TV → Acerca de» ou procure o modelo na tabela de dispositivos da Amazon.
2. Se for Vega OS, siga as instruções de depuração VDA da Amazon. Mesmo que apareça a porta 5555, não pode ligar com os passos ADB deste tutorial.

- [Modelos e sistemas da Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Depuração no Amazon Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### A smart TV Fire TV tem USB, mas o computador não encontra um dispositivo ADB

Nas televisões com Fire OS integrado, a Amazon indica que a ligação ADB deve ser feita por Wi-Fi.

1. Ative «Depuração ADB» nas opções de programador da televisão.
2. Ligue a televisão e o dispositivo com adb toolbox à mesma rede Wi-Fi de confiança e siga os [passos para introduzir o endereço e a porta](#section-3).

- [Depuração em smart TVs Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### A pen USB ou o teclado deixa de funcionar ao ativar a depuração USB na Fire TV

Fire TV com Fire OS e a opção separada «Depuração USB» ativada.

1. Depois de terminar a depuração USB, desative «Depuração USB» nas opções de programador da Fire TV.
2. Volte a ligar a pen USB ou o teclado e confirme que funciona.

- [Depuração USB da Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Se a televisão fornecer um código de emparelhamento

1. Anote o IP e a porta de ligação na página principal de depuração sem fios da televisão.

   ![Introduza o IP da página principal no campo de endereço e a porta em «Porta de ligação».](../assets/tutorials/t106.webp)

   Introduza o IP da página principal no campo de endereço e a porta em «Porta de ligação».

2. Na televisão, abra a janela do código, anote a porta e o código de emparelhamento e mantenha a janela aberta.

3. No telemóvel, abra o adb toolbox, entre em «Dispositivos» e escolha «Adicionar novo dispositivo → Ligação remota → Método universal → Continuar».

4. Ative «Código de emparelhamento» e desative «Ativar TCP/IP 5555 (recomendado)».

5. No telemóvel, introduza o IP e a «Porta de ligação» da televisão, apresentados na página principal de «Depuração sem fios». Depois, introduza a «Porta de emparelhamento» e o «Código de emparelhamento» de seis dígitos da janela de emparelhamento da televisão.

   ![Introduza a porta da janela em «Porta de emparelhamento» e os seis dígitos em «Código de emparelhamento».](../assets/tutorials/t107.webp)

   Introduza a porta da janela em «Porta de emparelhamento» e os seis dígitos em «Código de emparelhamento».

6. No telemóvel, toque em «Emparelhar» e espere pelo aviso «Dispositivo emparelhado. Agora pode ligar.»

7. Toque em «Ligar». Se a televisão estiver emparelhada mas não ligar, consulte novamente o IP e a porta de ligação na página principal de «Depuração sem fios» da televisão. Se a televisão mudou de Wi-Fi, ligue o telemóvel à mesma rede.


### O emparelhamento sem fios fica bloqueado com o Chromecast ligado por cabo de rede

Se o emparelhamento não terminar num Chromecast with Google TV com Android 14 e cabo de rede ligado, experimente utilizar Wi-Fi.

1. Desligue o cabo de rede e ligue o Chromecast e o telemóvel à mesma rede Wi-Fi de confiança.
2. Volte a abrir «Depuração sem fios» no Chromecast e obtenha um novo código de emparelhamento.


<a id="section-3"></a>

## Se a televisão fornecer apenas IP e porta

1. Confirme que a depuração de rede está ativada na televisão. Se não encontrar a opção, pergunte primeiro ao fabricante se o modelo a suporta.

2. Procure o endereço IP e a porta nas definições da televisão ou nas instruções do fabricante. Uma porta comum é a 5555, mas utilize a porta real da televisão.

3. No adb toolbox do telemóvel, escolha «Adicionar novo dispositivo → Ligação remota → Método universal» e toque em «Continuar».

4. Desative «Código de emparelhamento».

5. Introduza o IP e a porta de ligação da televisão.

   ![Utilize o IP e a porta reais da televisão.](../assets/tutorials/t20.webp)

   Utilize o IP e a porta reais da televisão.

6. Toque em «Ligar».

7. Se surgir um pedido de autorização de depuração na televisão, confirme com o comando.


<a id="philips-tpm191e-network-adb"></a>

### A televisão Philips não tem opção de código de emparelhamento e a primeira ligação aparece como não autorizada

A primeira ligação por rede com fios pode aparecer como não autorizada nestes modelos Philips: 55OLED705/12, 43PUS7304/12 e 55PUS7334/12, com Android TV 12 (STT2.230526.001, 4215).

1. Ative «Depuração USB» nas opções de programador da televisão e consulte o IP nas definições de rede.
2. Ligue o telemóvel à rede doméstica da televisão e utilize o IP da televisão com a porta 5555. Quando aparecer «Permitir depuração USB» na televisão, confirme com o comando e volte a ligar.


<a id="tcl-home-assistant-adb-conflict"></a>

### O Home Assistant controla a televisão TCL, mas o adb toolbox não liga

Se a TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110) está a ser controlada pela integração «Android Debug Bridge» do Home Assistant, coloque-a em pausa e tente novamente.

1. Coloque em pausa a integração «Android Debug Bridge» desta televisão no Home Assistant.
2. Volte ao adb toolbox e ligue a televisão novamente.

- [Problemas de ligação ADB no Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### O adaptador de rede USB da TV box desliga ao ativar a depuração USB

Se a Xiaomi TV Box S de 3.ª geração (MiTV-AFMU0, Google TV 14) utiliza um adaptador de rede USB e perde a rede ao ativar «Depuração USB», utilize Wi-Fi primeiro.

1. Para continuar a depuração, ligue a TV box a uma rede Wi-Fi de confiança e utilize o IP atual das definições de rede.
2. Depois de terminar a depuração, desative «Depuração USB» e confirme que o adaptador de rede USB voltou a ligar.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### A televisão Xiaomi ou REDMI não liga depois de reiniciar

Se utiliza uma Xiaomi ou REDMI MiTV-ASTP0 (mulan, Android 9), verifique se «Depuração ADB» ficou desativada após reiniciar.

1. Volte às opções de programador da televisão e reative a depuração ADB.
2. Confirme o IP atual da televisão nas definições de rede e volte a ligar no adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### A ligação ADB da Insignia F30 cai quando o ecrã é desligado

Para a série Insignia F30 com Fire OS. A definição abaixo exige que a televisão tenha a opção «Utilizar comandos de voz com o ecrã desligado».

1. Ative o ecrã com o comando e ligue pelo adb toolbox.
2. Para manter a ligação com o ecrã desligado, abra «Definições → Ecrã e sons → Controlo de energia» e ative «Utilizar comandos de voz com o ecrã desligado».
3. Desligue o ecrã e teste novamente. Esta opção aumenta o consumo em espera.

- [Quedas de ligação da Insignia F30 no Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Modo de baixo consumo da Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Depois de reiniciar, é possível emparelhar, mas «Endereço IP e porta» aparece indisponível

Este problema pode ocorrer nas TCL 65Q7D Pro (V8-T653T01-LF1V641) e TCL 65T8C (V8-T653T01-LF1V643), com Google TV (Android 14, UTT2.250416.001 AU02).

1. Espere que a televisão ligue ao Wi-Fi e desative e reative «Depuração sem fios».
2. Se a 65T8C continuar a indicar indisponível e não estiver a instalar uma atualização, desligue-a normalmente e depois desligue e volte a ligar a alimentação para a reiniciar.
3. Quando «Endereço IP e porta» apresentar valores, utilize o novo endereço e a nova porta de ligação no adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### O projetor indica depuração ativa, mas recusa a ligação pela rede

Se o ADB de um Aurzen BOOM air (Google TV, Android 11, versão RTMA.250416.043) foi desativado por comando, mas a definição continua a mostrar «Depuração USB» ativa, experimente reativar essa opção.

1. Nas opções de programador do projetor, desative e reative «Depuração USB» e reinicie o projetor.
2. Ligue o telemóvel e o projetor à mesma rede Wi-Fi de confiança e siga os [passos para introduzir o endereço e a porta](#section-3). Nesta versão, pode experimentar a porta 5555.

- [Ajuda oficial do BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Confirmar a ligação

1. Na página «Dispositivos» do adb toolbox, confirme que a televisão aparece como «Ligado».
2. Toque na roda dentada à direita da televisão, escolha «Selecionar este dispositivo» e espere por «Dispositivo selecionado».
3. Abra o «Terminal» e toque no cartão com o nome deste dispositivo na «Lista de dispositivos». Se o terminal já estiver aberto, mude para o respetivo separador. Introduza `pwd` e envie. Se aparecer um caminho de pasta, incluindo apenas `/`, o terminal deste dispositivo está a responder.
4. Se o comando não devolver resultados, siga os passos para [dispositivo ligado que não executa comandos](FAQ.md#faq-command-not-working).
5. Abra «Comando da TV», prima uma tecla de direção e verifique se a seleção se move no menu da televisão.
