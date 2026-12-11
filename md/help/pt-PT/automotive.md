<a id="tutorial-automotive"></a>

# Ligar um sistema Android de automóvel

Ligue ao ponto de acesso do telemóvel um sistema Android de automóvel que suporte depuração ADB pela rede. Introduza os dados de ligação no adb toolbox, selecione o sistema e confirme a ligação no terminal.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Antes de começar](#preparation-title)
- [Ligar o sistema do automóvel ao ponto de acesso do telemóvel](#section-1)
- [Ativar a depuração e ligar](#section-2)
- [Confirmar a ligação](#connection-check)

Faça a configuração com o veículo estacionado. Se o sistema Android do automóvel suportar depuração pela rede, ligue-o ao ponto de acesso do telemóvel e utilize o adb toolbox para ligar e selecionar o sistema. Quando o «Terminal» mostrar um caminho de pasta devolvido pelo sistema do automóvel, a ligação está a funcionar.

<a id="preparation-title"></a>

## Antes de começar

- Confirme primeiro nas instruções do fabricante que o sistema do automóvel suporta depuração pela rede. Se existir apenas «Depuração USB», pergunte ao fabricante do automóvel se permite ligar pela rede.
- Depois de ligar o sistema do automóvel ao ponto de acesso, ative a depuração no próprio sistema.
- Se o sistema do automóvel fornecer um código de emparelhamento, consulte nele o endereço, as portas e o código e preencha os dados no telemóvel seguindo os [passos de emparelhamento manual](remote-connection.md#section-2). Se o fabricante permitir uma ligação direta por IP e porta, siga os passos abaixo.

Os ecrãs de configuração podem variar consoante a versão do sistema. Utilize o endereço IP, as portas e o código de emparelhamento apresentados no dispositivo de destino.

<a id="section-1"></a>

## Ligar o sistema do automóvel ao ponto de acesso do telemóvel

1. Ative o ponto de acesso Wi-Fi no telemóvel.

2. Nas definições de rede do sistema do automóvel, escolha o ponto de acesso do telemóvel, introduza a palavra-passe e ligue.


<a id="section-2"></a>

## Ativar a depuração e ligar

1. Siga as instruções do fabricante para ativar no sistema do automóvel a depuração de rede que permite ligação direta.

2. Depois de ligar o sistema ao ponto de acesso do telemóvel, consulte o IP nas definições de rede do sistema. Utilize a porta indicada nas definições ou nas instruções do fabricante; um valor comum é 5555.

3. Em «Dispositivos» no adb toolbox, toque em «Adicionar novo dispositivo», escolha «Ligação remota» e «Método universal» e toque em «Continuar».

4. Desative «Código de emparelhamento» no adb toolbox.

5. Introduza o IP e a porta de ligação do sistema do automóvel.

   ![Preencha o endereço IP e a porta de ligação do sistema do automóvel.](../assets/tutorials/t20.webp)

   Preencha o endereço IP e a porta de ligação do sistema do automóvel.

6. Toque em «Ligar».

7. Se o sistema do automóvel pedir autorização de depuração, permita a ligação nesse sistema.

   Se continuar sem ligar, confirme que o sistema ainda está ligado ao ponto de acesso do telemóvel e verifique o IP atual e a porta indicada pelo fabricante. Se faltar permissão, confirme com o fabricante ou administrador se o modelo permite depuração.


### As opções de programador não abrem no sistema do automóvel mesmo tocando repetidamente no número da compilação

Alguns sistemas com Android Automotive OS exigem autorização do fabricante do automóvel para abrir as opções de programador.

1. Consulte as instruções do fabricante para confirmar se o modelo restringe as opções de programador ou o ADB.
2. Se o sistema só permitir depuração por pessoal autorizado, peça assistência ao fabricante ou a um prestador autorizado.

- [Autorização do fabricante para depuração no Android Automotive](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Confirmar a ligação

1. Volte à página «Dispositivos» do adb toolbox e confirme que o sistema do automóvel aparece como «Ligado».
2. Toque na roda dentada à direita do sistema do automóvel, escolha «Selecionar este dispositivo» e espere por «Dispositivo selecionado».
3. Abra o «Terminal» e toque no cartão com o nome deste dispositivo na «Lista de dispositivos». Se o terminal já estiver aberto, mude para o respetivo separador. Introduza `pwd` e envie. Se aparecer um caminho de pasta, incluindo apenas `/`, o terminal deste dispositivo está a responder.
4. Se o comando não devolver resultados, siga os passos para [dispositivo ligado que não executa comandos](FAQ.md#faq-command-not-working).
