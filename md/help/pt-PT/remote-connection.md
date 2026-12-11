<a id="tutorial-remote-connection"></a>

# Ligar outro telemóvel ou tablet

Ligue outro telemóvel ou tablet Android por Wi-Fi com o adb toolbox. Na primeira ligação, consulte o código de emparelhamento e as portas no outro dispositivo. Se o emparelhamento anterior continuar válido, pode voltar a ligar diretamente.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Android 11 ou posterior: ativar a depuração sem fios](#section-1)
- [Introduzir os dados de emparelhamento e ligar](#section-2)
  - [O dispositivo já está emparelhado e só precisa de voltar a ligar](#already-paired)
- [Ativar a depuração sem fios pelo computador (Android 5.0 ou posterior)](#section-3)
- [Confirmar a ligação](#connection-check)

Ative primeiro a depuração no outro telemóvel ou tablet Android e ligue por Wi-Fi a partir do adb toolbox no seu telemóvel. Quando o outro dispositivo aparecer como «Ligado», toque na roda dentada junto dele e em «Selecionar este dispositivo».

Se o outro dispositivo tiver «Depuração sem fios», pode [ligar com um código de emparelhamento](#section-1). Se não encontrar a opção ou preferir configurar pelo computador, consulte os [passos para ativar a depuração sem fios pelo computador](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Antes de começar

- Ligue os dois dispositivos à mesma rede Wi-Fi. As redes de convidados podem impedir a comunicação entre dispositivos.
- No outro telemóvel ou tablet, abra «Definições → Acerca do telefone/Acerca do tablet», verifique a versão do sistema e confirme se existe «Depuração sem fios».

Os ecrãs de configuração podem variar consoante a versão do sistema. Utilize o endereço IP, as portas e o código de emparelhamento apresentados no dispositivo de destino.

<a id="section-1"></a>

## Android 11 ou posterior: ativar a depuração sem fios

1. No outro telemóvel ou tablet, abra as definições e entre em «Acerca do telefone» ou «Acerca do tablet».

   ![Abra «Acerca do telefone» no telemóvel de destino.](../assets/tutorials/t1.webp)

   Abra «Acerca do telefone» no telemóvel de destino.

2. Toque repetidamente em «Número da compilação» ou «Número de compilação» até ativar as opções de programador.

   ![Toque repetidamente no número da compilação.](../assets/tutorials/t2.webp)

   Toque repetidamente no número da compilação.

3. Volte às definições e abra «Opções de programador». Se não encontrar, pesquise esse nome nas definições.

   ![Entre em Developer options (Opções de programador).](../assets/tutorials/t3.webp)

   Entre em Developer options (Opções de programador).

4. Abra «Depuração sem fios». Se o telemóvel também exigir depuração USB, ative-a.

   ![A depuração USB e a depuração sem fios estão nas opções de programador.](../assets/tutorials/t4.webp)

   A depuração USB e a depuração sem fios estão nas opções de programador.

5. Ative a depuração sem fios e anote o endereço IP e a porta de ligação na página principal.

   ![IP address & Port apresenta o endereço IP e a porta de ligação. Utilize-os nos campos de ligação.](../assets/tutorials/t5.webp)

   IP address & Port apresenta o endereço IP e a porta de ligação. Utilize-os nos campos de ligação.


<a id="section-2"></a>

## Introduzir os dados de emparelhamento e ligar


### Primeiro emparelhamento ou emparelhamento anterior inválido

1. No outro telemóvel ou tablet, toque em «Emparelhar dispositivo com código de emparelhamento», anote a porta e o código e mantenha a janela aberta.

2. No seu telemóvel, abra o adb toolbox, entre em «Dispositivos» e toque em «Adicionar novo dispositivo».

3. Escolha «Ligação remota» e «Método universal» e toque em «Continuar».

4. Ative «Código de emparelhamento» e desative «Ativar TCP/IP 5555 (recomendado)». Nesta ligação, utilize a porta de ligação que anotou.

5. No seu telemóvel, introduza o IP, a porta de ligação, a porta de emparelhamento e o código de seis dígitos. Os dois primeiros estão na página principal de «Depuração sem fios» do outro dispositivo; os dois últimos, na janela de emparelhamento. Mantenha a janela aberta até terminar de preencher.

   ![A porta de ligação vem da página principal de depuração sem fios; a porta de emparelhamento, da janela do código.](../assets/tutorials/t9.webp)

   A porta de ligação vem da página principal de depuração sem fios; a porta de emparelhamento, da janela do código.

6. No seu telemóvel, toque em «Emparelhar». Quando surgir «Dispositivo emparelhado. Agora pode ligar.», toque em «Ligar» na mesma página.

   Se o emparelhamento falhar, [reabra a janela para obter um novo código de emparelhamento](device-debugging-restrictions.md#pairing-code-fails).

7. Volte a «Dispositivos» e confirme que o outro dispositivo aparece como «Ligado». Se aparecer apenas emparelhado, consulte [dispositivo emparelhado, mas sem ligação](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### O dispositivo já está emparelhado e só precisa de voltar a ligar

1. Na página principal de «Depuração sem fios» do outro telemóvel ou tablet, consulte o IP e a porta de ligação atuais.

2. No adb toolbox, escolha «Adicionar novo dispositivo → Ligação remota → Método universal → Continuar».

3. Mantenha «Código de emparelhamento» ativo e desative «Ativar TCP/IP 5555 (recomendado)». Introduza o IP e a porta de ligação; não precisa de introduzir novamente o código.

4. Toque em «Ligar». Se surgir um aviso de falta de autorização, siga os [passos para ADB não autorizado](FAQ.md#faq-unauthorized-device) e volte a emparelhar.


- Depois de mudar o Wi-Fi dos dispositivos ou reiniciar o dispositivo de destino, volte a ligar com o [endereço e a porta atuais](device-debugging-restrictions.md#adb-reconnect-after-network).
- Se surgir um aviso de falta de autorização, siga os [passos para dispositivo não autorizado](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Ativar a depuração sem fios pelo computador (Android 5.0 ou posterior)

1. O método pelo computador também funciona em telemóveis com Android 11 ou posterior que suportam ADB. Prepare um cabo USB e siga os passos para [ativar a depuração sem fios](open-wireless-debugging.md): descarregue a aplicação para computador, autorize e ative. Depois, volte ao adb toolbox para ligar. Não precisa de instalar o ADB separadamente nem de introduzir comandos.


[Tutoriais](open-wireless-debugging.md)


<a id="connection-check"></a>

## Confirmar a ligação

1. Em «Dispositivos» no adb toolbox, encontre o telemóvel ou tablet que acabou de ligar.
2. Toque na roda dentada à direita do nome do dispositivo e em «Selecionar este dispositivo». Espere por «Dispositivo selecionado» antes de abrir as ferramentas.
3. Abra o «Terminal» e toque no cartão com o nome deste dispositivo na «Lista de dispositivos». Se o terminal já estiver aberto, mude para o respetivo separador. Introduza `pwd` e envie. Se aparecer um caminho de pasta, incluindo apenas `/`, o terminal deste dispositivo está a responder.
4. Se o comando não devolver resultados, siga os passos para [dispositivo ligado que não executa comandos](FAQ.md#faq-command-not-working).
5. Para ver vídeos do outro dispositivo, [encontre o vídeo nos ficheiros do dispositivo e reproduza-o no navegador](FAQ.md#faq-photos-and-videos), sem o descarregar primeiro.

### Se a ligação falhar

#### Não consegue ligar depois de reativar a depuração sem fios

1. Consulte novamente a porta de ligação na página principal de depuração sem fios. A porta pode ter mudado.
2. Introduza a porta atual no adb toolbox e toque em «Ligar». Se a autorização de emparelhamento ainda for válida, não precisa de voltar a emparelhar.

#### A ligação sem fios ativada pelo computador deixa de funcionar depois de reiniciar o telemóvel

1. Volte a ligar o telemóvel ao computador com o cabo USB.
2. Abra novamente o [Open Wireless Debugging](open-wireless-debugging.md#run-tool) no computador. Permita a depuração no telemóvel, selecione-o no computador e clique em «Enable wireless debugging».
