<a id="tutorial-local-connection"></a>

# Conectar o próprio celular

Celulares com Android 11 ou superior e depuração sem fio podem ser emparelhados no próprio aparelho. Veja como digitar o código pela notificação, conectar e selecionar o dispositivo e reconectar após uma queda.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Ativar a depuração sem fio](#section-1)
- [Digitar o código de emparelhamento](#section-2)
- [Opcional: fixar a porta durante o emparelhamento](#tcpip-on-pairing)
- [Opcional: fixar a porta de um dispositivo conectado](#tcpip-connected-device)
- [Restabelecer a conexão após reiniciar](#tcpip-reconnect)
- [Confirmar a conexão](#connection-check)

Se o celular usa Android 11 ou superior e tem a opção “Depuração sem fio” nas configurações, você pode emparelhar e conectar diretamente nele. Na página “Dispositivos” do adb toolbox, espere o celular aparecer como “Conectado” e selecione-o para abrir as ferramentas ou executar comandos.

Se essa opção não existir ou você preferir usar um computador, siga as instruções para [ativar a depuração sem fio](open-wireless-debugging.md). Para manter a mesma porta de conexão, consulte a configuração de porta fixa abaixo.

<a id="preparation-title"></a>

## Antes de começar

- O celular precisa ter Android 11 ou superior e a opção “Depuração sem fio”.
- Conecte o celular ao Wi-Fi primeiro.
- Permita que o adb toolbox envie notificações: o código de emparelhamento será digitado na notificação.

As telas de configuração podem variar conforme a versão do sistema. Use o endereço IP, as portas e o código de emparelhamento exibidos no dispositivo que você quer conectar.

<a id="section-1"></a>

## Ativar a depuração sem fio

1. Abra as configurações do celular e entre em “Sobre o telefone”.

   ![Encontre “Sobre o telefone” nas configurações.](../assets/tutorials/t1.webp)

   Encontre “Sobre o telefone” nas configurações.

2. Encontre “Número da versão” ou “Número da compilação” e toque várias vezes até o sistema informar que as opções do desenvolvedor foram ativadas.

   ![Toque várias vezes em Build number, o número da versão mostrado na imagem.](../assets/tutorials/t2.webp)

   Toque várias vezes em Build number, o número da versão mostrado na imagem.

3. Volte às configurações e abra “Sistema → Opções do desenvolvedor”. Se a opção não estiver em “Sistema”, pesquise “Opções do desenvolvedor” nas configurações.

   ![Abra Developer options (Opções do desenvolvedor).](../assets/tutorials/t3.webp)

   Abra Developer options (Opções do desenvolvedor).

4. Se o celular pedir para ativar “Depuração USB” ou “Permitir depuração ADB no modo somente carregamento”, ative a opção indicada. Depois, ative a “Depuração sem fio” na próxima etapa.

   ![A opção de depuração USB fica na seção de depuração.](../assets/tutorials/t4.webp)

   A opção de depuração USB fica na seção de depuração.

5. Abra “Depuração sem fio” e ative a opção.

   ![Ative Wireless debugging (Depuração sem fio).](../assets/tutorials/t5.webp)

   Ative Wireless debugging (Depuração sem fio).


<a id="section-2"></a>

## Digitar o código de emparelhamento

1. Abra a página “Dispositivos” do adb toolbox e toque em “Adicionar novo dispositivo”.

2. Selecione “Conexão local” e “Shizuku” e toque em “Continuar”.

3. Toque em “Conectar” na tela de configuração. “Ativar TCP/IP 5555 (recomendado)” vem ativado por padrão. Após emparelhar e conectar, o aplicativo tenta fixar a porta de conexão em 5555.

4. Se aparecer uma solicitação de acesso à rede local, toque em “Permitir acesso” e autorize na janela do sistema. Ao voltar ao aplicativo, o processo continua; não é preciso tocar em “Conectar” novamente.

5. Se o adb toolbox exibir “Permitir notificações”, toque em “OK” e depois em “Permitir” na janela do sistema. Volte à tela de configuração e toque em “Conectar” novamente.

6. Toque em “OK” nas instruções de emparelhamento para abrir as configurações de depuração sem fio do celular.

7. Toque em “Emparelhar dispositivo com código de emparelhamento” e mantenha a janela aberta.

   ![Os seis dígitos na janela são o código que você precisa digitar.](../assets/tutorials/t6.webp)

   Os seis dígitos na janela são o código que você precisa digitar.

8. Abra a área de notificações e expanda a notificação “Emparelhamento sem fio” do adb toolbox. Toque em “Digite o código de emparelhamento”, informe os seis dígitos que acabou de ver e toque no ícone de enviar.

   Se a notificação não aparecer, siga as verificações para [código de emparelhamento disponível, mas sem notificação](device-debugging-restrictions.md#pairing-notification-missing). Se falhar assim que você digitar o código, [gere um novo código de emparelhamento](device-debugging-restrictions.md#pairing-code-fails) primeiro.

   ![Digite o código na notificação e toque no ícone de enviar.](../assets/tutorials/t7.webp)

   Digite o código na notificação e toque no ícone de enviar.

9. Quando aparecer “Emparelhamento bem-sucedido”, volte à página “Dispositivos” do adb toolbox e espere o celular aparecer como “Conectado”.

   Se o emparelhamento funcionar, mas a conexão falhar, siga as instruções em [Confirmar a conexão](#connection-check) para reconectar conforme o modo mostrado na página do dispositivo.

10. Toque na engrenagem à direita do nome do celular e em “Selecionar dispositivo”. Quando aparecer “Dispositivo selecionado”, [execute um comando de teste](#connection-check) para conferir a conexão.


<a id="tcpip-on-pairing"></a>

## Opcional: fixar a porta durante o emparelhamento

1. Na página “Dispositivos”, toque em “Adicionar novo dispositivo” e selecione “Conexão local → Shizuku → Continuar”.

2. Confira se “Ativar TCP/IP 5555 (recomendado)” está ativado na tela de configuração. Essa opção vem ativada por padrão.

3. Toque em “Conectar” e siga as [etapas de emparelhamento pela notificação](#section-2). Após conectar, o aplicativo tenta mudar para o modo de porta fixa.


- Com a porta fixada em 5555, você pode usar a mesma porta nas próximas conexões. Normalmente é preciso reativá-la após reiniciar o celular. Essa opção vem ativada por padrão na configuração do emparelhamento pela notificação.

<a id="tcpip-connected-device"></a>

## Opcional: fixar a porta de um dispositivo conectado

1. Na página “Dispositivos”, encontre o dispositivo desejado, toque na engrenagem à direita e selecione “Selecionar dispositivo”.

2. Abra novamente o menu da engrenagem à direita e toque em “Ativar/redefinir porta de depuração TCP/IP”.

3. Informe a porta `5555` e confirme.

4. Após confirmar, espere o aplicativo reconectar automaticamente.

5. Quando o dispositivo aparecer como “Conectado”, selecione “Selecionar dispositivo” no menu da engrenagem à direita.


<a id="tcpip-reconnect"></a>

## Restabelecer a conexão após reiniciar

1. Se você usava a porta fixa 5555, normalmente precisa reativá-la após reiniciar o celular. Em celulares com depuração sem fio, siga as [etapas de emparelhamento pela notificação](#section-2) para conectar novamente. Você também pode conectar o celular ao computador por USB e seguir as [etapas de ativação pelo computador](open-wireless-debugging.md#run-tool).

2. Se a mudança para a porta fixa falhar, desative “Ativar TCP/IP 5555 (recomendado)” na configuração do emparelhamento e siga as [etapas de emparelhamento pela notificação](#section-2). Depois, mantenha o Wi-Fi e a depuração sem fio ativados e use a porta de conexão atual exibida na página principal.

   ![Em IP address & Port, o número à direita dos dois-pontos é a porta de conexão.](../assets/tutorials/t21.webp)

   Em IP address & Port, o número à direita dos dois-pontos é a porta de conexão.


<a id="connection-check"></a>

## Confirmar a conexão

1. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se o terminal desse dispositivo já estiver aberto, selecione a aba dele. Digite `pwd` e envie. Se aparecer um caminho de pasta, inclusive apenas `/`, o terminal desse dispositivo está respondendo.
2. Se o comando não retornar resultado, siga as verificações para [dispositivo conectado que não executa comandos](FAQ.md#faq-command-not-working).

### Se a conexão falhar

#### A página do dispositivo mostra “Modo de emparelhamento”

1. Mantenha o Wi-Fi e a depuração sem fio ativados. Anote o IP e a porta de conexão na página principal de depuração sem fio do celular.
2. No adb toolbox, selecione “Adicionar novo dispositivo → Conexão local → Método universal → Continuar”.
3. Mantenha “Código de emparelhamento” ativado e desative “Ativar TCP/IP 5555 (recomendado)”. A autorização de emparelhamento existente será usada; não é preciso digitar o código novamente.
4. Preencha o IP e a porta de conexão que você anotou e toque em “Conectar”. Não toque em “Emparelhar” novamente.
5. Se aparecer um aviso de falta de autorização, siga as [etapas para ADB não autorizado](FAQ.md#faq-unauthorized-device) e [digite o código de emparelhamento](#section-2) novamente.

#### A página do dispositivo mostra “Modo sem fio TCP/IP” e a porta 5555

1. Na página “Dispositivos” do adb toolbox, toque em “Adicionar novo dispositivo” e selecione “Conexão local → Método universal → Continuar”.
2. Desative “Código de emparelhamento”.
3. Preencha o IP com `127.0.0.1` e a porta de conexão com `5555`.
4. Toque em “Conectar”.

#### A mudança para TCP/IP 5555 falha

1. Volte à configuração do Shizuku e desative “Ativar TCP/IP 5555 (recomendado)”.
2. Mantenha o Wi-Fi e a depuração sem fio ativados e conecte novamente seguindo as etapas de [digitação do código de emparelhamento](#section-2).

#### A reconexão automática falha após fixar a porta de um dispositivo conectado

1. Toque em “Adicionar novo dispositivo”. Para o próprio celular, selecione “Conexão local”; para outro dispositivo, selecione “Conexão remota”.
2. Selecione “Método universal”, toque em “Continuar” e desative “Código de emparelhamento”.
3. Para o próprio celular, use o IP `127.0.0.1`. Para outro dispositivo, use o IP exibido nas configurações de Wi-Fi dele.
4. Preencha a porta de conexão com `5555` e toque em “Conectar”.
