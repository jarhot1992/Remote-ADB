<a id="tutorial-local-connection"></a>

# Ligar o próprio telemóvel

Os telemóveis com Android 11 ou posterior e depuração sem fios podem ser emparelhados no próprio dispositivo. Saiba como introduzir o código pela notificação, ligar e selecionar o dispositivo e voltar a ligar após uma interrupção.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Ativar a depuração sem fios](#section-1)
- [Introduzir o código de emparelhamento](#section-2)
- [Opcional: fixar a porta durante o emparelhamento](#tcpip-on-pairing)
- [Opcional: fixar a porta de um dispositivo ligado](#tcpip-connected-device)
- [Restabelecer a ligação depois de reiniciar](#tcpip-reconnect)
- [Confirmar a ligação](#connection-check)

Se o telemóvel tem Android 11 ou posterior e a opção «Depuração sem fios» nas definições, pode emparelhar e ligar diretamente nele. Na página «Dispositivos» do adb toolbox, espere que o telemóvel apareça como «Ligado» e selecione-o para abrir ferramentas ou executar comandos.

Se não existir essa opção ou preferir utilizar um computador, siga os passos para [ativar a depuração sem fios](open-wireless-debugging.md). Para manter a mesma porta de ligação, consulte a configuração de porta fixa abaixo.

<a id="preparation-title"></a>

## Antes de começar

- O telemóvel precisa de Android 11 ou posterior e da opção «Depuração sem fios».
- Ligue primeiro o telemóvel ao Wi-Fi.
- Permita que o adb toolbox envie notificações: é na notificação que vai introduzir o código de emparelhamento.

Os ecrãs de configuração podem variar consoante a versão do sistema. Utilize o endereço IP, as portas e o código de emparelhamento apresentados no dispositivo de destino.

<a id="section-1"></a>

## Ativar a depuração sem fios

1. Abra as definições do telemóvel e entre em «Acerca do telefone».

   ![Encontre «Acerca do telefone» nas definições.](../assets/tutorials/t1.webp)

   Encontre «Acerca do telefone» nas definições.

2. Encontre «Número da compilação» ou «Número de compilação» e toque repetidamente até o sistema confirmar a ativação das opções de programador.

   ![Toque repetidamente em Build number, o número da compilação apresentado na imagem.](../assets/tutorials/t2.webp)

   Toque repetidamente em Build number, o número da compilação apresentado na imagem.

3. Volte às definições e abra «Sistema → Opções de programador». Se a opção não estiver em «Sistema», pesquise «Opções de programador» nas definições.

   ![Abra Developer options (Opções de programador).](../assets/tutorials/t3.webp)

   Abra Developer options (Opções de programador).

4. Se o telemóvel pedir para ativar «Depuração USB» ou «Permitir depuração ADB no modo de apenas carregamento», ative a opção indicada. Depois, ative a depuração sem fios no passo seguinte.

   ![A opção de depuração USB fica na secção de depuração.](../assets/tutorials/t4.webp)

   A opção de depuração USB fica na secção de depuração.

5. Abra «Depuração sem fios» e ative a opção.

   ![Ative Wireless debugging (Depuração sem fios).](../assets/tutorials/t5.webp)

   Ative Wireless debugging (Depuração sem fios).


<a id="section-2"></a>

## Introduzir o código de emparelhamento

1. Abra a página «Dispositivos» do adb toolbox e toque em «Adicionar novo dispositivo».

2. Escolha «Ligação local» e «Shizuku» e toque em «Continuar».

3. Toque em «Ligar» no ecrã de configuração. «Ativar TCP/IP 5555 (recomendado)» está ativo por predefinição. Depois de emparelhar e ligar, a aplicação tenta fixar a porta de ligação em 5555.

4. Se surgir um pedido de acesso à rede local, toque em «Permitir acesso» e autorize na janela do sistema. Ao voltar à aplicação, o processo continua; não precisa de voltar a tocar em «Ligar».

5. Se o adb toolbox mostrar «Permitir notificações», toque em «OK» e depois em «Permitir» na janela do sistema. Volte ao ecrã de configuração e toque em «Ligar» novamente.

6. Toque em «OK» nas instruções de emparelhamento para abrir as definições de depuração sem fios do telemóvel.

7. Toque em «Emparelhar dispositivo com código de emparelhamento» e mantenha a janela aberta.

   ![Os seis dígitos da janela são o código que deve introduzir.](../assets/tutorials/t6.webp)

   Os seis dígitos da janela são o código que deve introduzir.

8. Abra o painel de notificações e expanda a notificação «Emparelhamento sem fios» do adb toolbox. Toque em «Introduzir código de emparelhamento», escreva os seis dígitos que acabou de ver e toque no ícone de enviar.

   Se a notificação não aparecer, siga os passos para [código de emparelhamento disponível, mas sem notificação](device-debugging-restrictions.md#pairing-notification-missing). Se falhar logo após introduzir o código, [obtenha um novo código de emparelhamento](device-debugging-restrictions.md#pairing-code-fails) primeiro.

   ![Introduza o código na notificação e toque no ícone de enviar.](../assets/tutorials/t7.webp)

   Introduza o código na notificação e toque no ícone de enviar.

9. Quando surgir «Emparelhamento bem-sucedido», volte à página «Dispositivos» do adb toolbox e espere que este telemóvel apareça como «Ligado».

   Se o emparelhamento funcionar, mas a ligação falhar, consulte [Confirmar a ligação](#connection-check) e siga os passos para o modo apresentado na página do dispositivo.

10. Toque na roda dentada à direita do nome do telemóvel e em «Selecionar este dispositivo». Quando aparecer «Dispositivo selecionado», [experimente executar um comando](#connection-check) para confirmar a ligação.


<a id="tcpip-on-pairing"></a>

## Opcional: fixar a porta durante o emparelhamento

1. Em «Dispositivos», toque em «Adicionar novo dispositivo» e escolha «Ligação local → Shizuku → Continuar».

2. Confirme que «Ativar TCP/IP 5555 (recomendado)» está ativo no ecrã de configuração. Esta opção está ativa por predefinição.

3. Toque em «Ligar» e siga os [passos de emparelhamento pela notificação](#section-2). Depois de ligar, a aplicação tenta mudar para o modo de porta fixa.


- Com a porta fixada em 5555, pode continuar a utilizar a mesma porta nas próximas ligações. Normalmente precisa de a reativar depois de reiniciar o telemóvel. Esta opção está ativa por predefinição na configuração do emparelhamento pela notificação.

<a id="tcpip-connected-device"></a>

## Opcional: fixar a porta de um dispositivo ligado

1. Em «Dispositivos», encontre o dispositivo pretendido, toque na roda dentada à direita e escolha «Selecionar este dispositivo».

2. Abra novamente o menu da roda dentada à direita e toque em «Ativar ou repor porta de depuração TCP/IP».

3. Introduza a porta `5555` e confirme.

4. Depois de confirmar, espere que a aplicação volte a ligar automaticamente.

5. Quando o dispositivo aparecer como «Ligado», escolha «Selecionar este dispositivo» no menu da roda dentada à direita.


<a id="tcpip-reconnect"></a>

## Restabelecer a ligação depois de reiniciar

1. Se utilizava a porta fixa 5555, normalmente precisa de a reativar depois de reiniciar o telemóvel. Nos telemóveis com depuração sem fios, pode seguir os [passos de emparelhamento pela notificação](#section-2) para voltar a ligar. Também pode ligar ao computador com um cabo USB e seguir os [passos de ativação pelo computador](open-wireless-debugging.md#run-tool).

2. Se a mudança para a porta fixa falhar, desative «Ativar TCP/IP 5555 (recomendado)» na configuração do emparelhamento e siga os [passos de emparelhamento pela notificação](#section-2). Depois, mantenha o Wi-Fi e a depuração sem fios ativos e utilize a porta de ligação atual da página principal.

   ![Em IP address & Port, o número à direita dos dois pontos é a porta de ligação.](../assets/tutorials/t21.webp)

   Em IP address & Port, o número à direita dos dois pontos é a porta de ligação.


<a id="connection-check"></a>

## Confirmar a ligação

1. Abra o «Terminal» e toque no cartão com o nome deste dispositivo na «Lista de dispositivos». Se o terminal já estiver aberto, mude para o respetivo separador. Introduza `pwd` e envie. Se aparecer um caminho de pasta, incluindo apenas `/`, o terminal deste dispositivo está a responder.
2. Se o comando não devolver resultados, siga os passos para [dispositivo ligado que não executa comandos](FAQ.md#faq-command-not-working).

### Se a ligação falhar

#### A página do dispositivo mostra «Modo de emparelhamento»

1. Mantenha o Wi-Fi e a depuração sem fios ativos e anote o IP e a porta de ligação na página principal de depuração sem fios do telemóvel.
2. No adb toolbox, escolha «Adicionar novo dispositivo → Ligação local → Método universal → Continuar».
3. Mantenha «Código de emparelhamento» ativo e desative «Ativar TCP/IP 5555 (recomendado)». É utilizada a autorização de emparelhamento existente; não precisa de introduzir o código novamente.
4. Introduza o IP e a porta de ligação que anotou e toque em «Ligar». Não volte a tocar em «Emparelhar».
5. Se surgir um aviso de falta de autorização, consulte os [passos para ADB não autorizado](FAQ.md#faq-unauthorized-device) e volte a [introduzir o código de emparelhamento](#section-2).

#### A página do dispositivo mostra «Modo sem fios TCP/IP», com a porta 5555

1. Na página «Dispositivos» do adb toolbox, toque em «Adicionar novo dispositivo» e escolha «Ligação local → Método universal → Continuar».
2. Desative «Código de emparelhamento».
3. Introduza `127.0.0.1` no IP e `5555` na porta de ligação.
4. Toque em «Ligar».

#### A mudança para TCP/IP 5555 falha

1. Volte à configuração do Shizuku e desative «Ativar TCP/IP 5555 (recomendado)».
2. Mantenha o Wi-Fi e a depuração sem fios ativos e siga os passos de [introdução do código de emparelhamento](#section-2) para voltar a ligar.

#### A ligação automática falha depois de fixar a porta de um dispositivo ligado

1. Toque em «Adicionar novo dispositivo». Para o próprio telemóvel, escolha «Ligação local»; para outro dispositivo, escolha «Ligação remota».
2. Escolha «Método universal», toque em «Continuar» e desative «Código de emparelhamento».
3. Para o próprio telemóvel, utilize o IP `127.0.0.1`. Para outro dispositivo, introduza o IP apresentado nas definições de Wi-Fi desse dispositivo.
4. Introduza `5555` na porta de ligação e toque em «Ligar».
