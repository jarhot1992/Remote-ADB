<a id="tutorial-remote-connection"></a>

# Conectar outro celular ou tablet

Conecte outro celular ou tablet Android por Wi-Fi com o adb toolbox. Na primeira conexão, confira o código de emparelhamento e as portas no outro dispositivo. Se o emparelhamento anterior ainda for válido, você pode reconectar diretamente.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Android 11 ou superior: ativar a depuração sem fio](#section-1)
- [Preencher os dados de emparelhamento e conectar](#section-2)
  - [O dispositivo já está emparelhado e só precisa reconectar](#already-paired)
- [Ativar a depuração sem fio pelo computador (Android 5.0 ou superior)](#section-3)
- [Confirmar a conexão](#connection-check)

Ative a depuração no outro celular ou tablet Android e conecte por Wi-Fi usando o adb toolbox no seu celular. Quando o outro dispositivo aparecer como “Conectado”, toque na engrenagem ao lado dele e em “Selecionar dispositivo”.

Se o outro dispositivo tiver “Depuração sem fio”, você pode [conectar com um código de emparelhamento](#section-1). Se não encontrar essa opção ou preferir configurar pelo computador, veja como [ativar a depuração sem fio pelo computador](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Antes de começar

- Conecte os dois dispositivos à mesma rede Wi-Fi. Redes de convidados podem impedir a comunicação entre dispositivos.
- No outro celular ou tablet, abra “Configurações → Sobre o telefone/Sobre o tablet”, confira a versão do sistema e veja se há “Depuração sem fio”.

As telas de configuração podem variar conforme a versão do sistema. Use o endereço IP, as portas e o código de emparelhamento exibidos no dispositivo que você quer conectar.

<a id="section-1"></a>

## Android 11 ou superior: ativar a depuração sem fio

1. No outro celular ou tablet, abra as configurações e entre em “Sobre o telefone” ou “Sobre o tablet”.

   ![Abra “Sobre o telefone” no celular que você quer conectar.](../assets/tutorials/t1.webp)

   Abra “Sobre o telefone” no celular que você quer conectar.

2. Toque várias vezes em “Número da versão” ou “Número da compilação” até ativar as opções do desenvolvedor.

   ![Toque várias vezes no número da versão.](../assets/tutorials/t2.webp)

   Toque várias vezes no número da versão.

3. Volte às configurações e abra “Opções do desenvolvedor”. Se não encontrar, pesquise esse nome nas configurações.

   ![Entre em Developer options (Opções do desenvolvedor).](../assets/tutorials/t3.webp)

   Entre em Developer options (Opções do desenvolvedor).

4. Abra “Depuração sem fio”. Se o celular também exigir depuração USB, ative essa opção.

   ![A depuração USB e a depuração sem fio ficam nas opções do desenvolvedor.](../assets/tutorials/t4.webp)

   A depuração USB e a depuração sem fio ficam nas opções do desenvolvedor.

5. Ative a depuração sem fio e anote o IP e a porta de conexão na página principal.

   ![IP address & Port mostra o endereço IP e a porta de conexão. Use esses dados nos campos de conexão.](../assets/tutorials/t5.webp)

   IP address & Port mostra o endereço IP e a porta de conexão. Use esses dados nos campos de conexão.


<a id="section-2"></a>

## Preencher os dados de emparelhamento e conectar


### Primeiro emparelhamento ou emparelhamento anterior inválido

1. No outro celular ou tablet, toque em “Emparelhar dispositivo com código de emparelhamento”, anote a porta e o código e mantenha a janela aberta.

2. No seu celular, abra o adb toolbox, entre em “Dispositivos” e toque em “Adicionar novo dispositivo”.

3. Selecione “Conexão remota” e “Método universal” e toque em “Continuar”.

4. Ative “Código de emparelhamento” e desative “Ativar TCP/IP 5555 (recomendado)”. Nesta conexão, use a porta de conexão que você anotou.

5. No seu celular, preencha o endereço IP, a porta de conexão, a porta de emparelhamento e o código de seis dígitos. Os dois primeiros ficam na página principal de “Depuração sem fio” do outro dispositivo; os dois últimos, na janela de emparelhamento. Mantenha a janela aberta até terminar de preencher.

   ![A porta de conexão fica na página principal de depuração sem fio; a porta de emparelhamento, na janela do código.](../assets/tutorials/t9.webp)

   A porta de conexão fica na página principal de depuração sem fio; a porta de emparelhamento, na janela do código.

6. No seu celular, toque em “Emparelhar”. Quando aparecer “Dispositivo emparelhado. Agora você pode conectar.”, toque em “Conectar” na mesma página.

   Se o emparelhamento falhar, [abra novamente a janela de emparelhamento para gerar um novo código](device-debugging-restrictions.md#pairing-code-fails).

7. Volte à página “Dispositivos” e confirme que o outro dispositivo aparece como “Conectado”. Se aparecer apenas como emparelhado, siga as verificações para [dispositivo emparelhado que não conecta](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### O dispositivo já está emparelhado e só precisa reconectar

1. Na página principal de “Depuração sem fio” do outro celular ou tablet, confira o IP e a porta de conexão atuais.

2. No adb toolbox, selecione “Adicionar novo dispositivo → Conexão remota → Método universal → Continuar”.

3. Mantenha “Código de emparelhamento” ativado e desative “Ativar TCP/IP 5555 (recomendado)”. Preencha o IP e a porta de conexão; não é preciso digitar o código novamente.

4. Toque em “Conectar”. Se aparecer um aviso de falta de autorização, siga as [etapas para ADB não autorizado](FAQ.md#faq-unauthorized-device) e emparelhe novamente.


- Depois de trocar a rede Wi-Fi dos dispositivos ou reiniciar o dispositivo que será conectado, reconecte usando o [endereço e a porta atuais](device-debugging-restrictions.md#adb-reconnect-after-network).
- Se aparecer um aviso de falta de autorização, siga as [instruções para dispositivo não autorizado](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Ativar a depuração sem fio pelo computador (Android 5.0 ou superior)

1. O método pelo computador também funciona em celulares com Android 11 ou superior que aceitam ADB. Prepare um cabo USB e siga as instruções para [ativar a depuração sem fio](open-wireless-debugging.md): baixe o aplicativo para computador, autorize e ative a depuração. Depois, volte ao adb toolbox para conectar. Não é preciso instalar o ADB separadamente nem digitar comandos.


[Tutoriais](open-wireless-debugging.md)


<a id="connection-check"></a>

## Confirmar a conexão

1. Na página “Dispositivos” do adb toolbox, encontre o celular ou tablet que você conectou.
2. Toque na engrenagem à direita do nome do dispositivo e em “Selecionar dispositivo”. Espere aparecer “Dispositivo selecionado” antes de abrir as ferramentas.
3. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se o terminal desse dispositivo já estiver aberto, selecione a aba dele. Digite `pwd` e envie. Se aparecer um caminho de pasta, inclusive apenas `/`, o terminal desse dispositivo está respondendo.
4. Se o comando não retornar resultado, siga as verificações para [dispositivo conectado que não executa comandos](FAQ.md#faq-command-not-working).
5. Para ver vídeos do outro dispositivo, [encontre o vídeo nos arquivos do dispositivo e reproduza no navegador](FAQ.md#faq-photos-and-videos), sem precisar baixá-lo antes.

### Se a conexão falhar

#### Não conecta após reativar a depuração sem fio

1. Confira novamente a porta de conexão na página principal de depuração sem fio. Ela pode ter mudado.
2. Preencha a porta atual no adb toolbox e toque em “Conectar”. Se a autorização de emparelhamento ainda for válida, não é preciso emparelhar novamente.

#### A conexão sem fio ativada pelo computador para de funcionar após reiniciar o celular

1. Conecte o celular ao computador por cabo USB novamente.
2. Abra novamente o [Open Wireless Debugging](open-wireless-debugging.md#run-tool) no computador. Autorize a depuração no celular, selecione-o no computador e clique em “Enable wireless debugging”.
