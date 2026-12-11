<a id="tutorial-automotive"></a>

# Conectar uma central multimídia Android

Conecte ao ponto de acesso do celular uma central Android que aceite depuração ADB pela rede. Preencha os dados de conexão no adb toolbox, selecione a central e confira a conexão pelo terminal.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Antes de começar](#preparation-title)
- [Conectar a central ao ponto de acesso do celular](#section-1)
- [Ativar a depuração e conectar](#section-2)
- [Confirmar a conexão](#connection-check)

Faça a configuração com o veículo estacionado. Se a central multimídia aceitar depuração pela rede, conecte-a ao ponto de acesso do celular e use o adb toolbox para conectar e selecioná-la. Quando o “Terminal” mostrar um caminho de pasta retornado pela central, a conexão está funcionando.

<a id="preparation-title"></a>

## Antes de começar

- Confira nas instruções do fabricante se a central aceita depuração pela rede. Se houver apenas “Depuração USB”, pergunte à montadora se é possível conectar pela rede.
- Depois de conectar a central ao ponto de acesso, ative a depuração na própria central.
- Se a central fornecer um código de emparelhamento, confira nela o endereço, as portas e o código e preencha no celular seguindo as [etapas de emparelhamento manual](remote-connection.md#section-2). Se o fabricante permitir conexão direta por IP e porta, siga as etapas abaixo.

As telas de configuração podem variar conforme a versão do sistema. Use o endereço IP, as portas e o código de emparelhamento exibidos no dispositivo que você quer conectar.

<a id="section-1"></a>

## Conectar a central ao ponto de acesso do celular

1. Ative o ponto de acesso Wi-Fi no celular.

2. Nas configurações de rede da central, selecione o ponto de acesso do celular, digite a senha e conecte.


<a id="section-2"></a>

## Ativar a depuração e conectar

1. Siga as instruções do fabricante para ativar na central a depuração de rede que aceita conexão direta.

2. Depois de conectar a central ao ponto de acesso do celular, confira o IP nas configurações de rede dela. Use a porta indicada nas configurações ou nas instruções do fabricante; um valor comum é 5555.

3. Na página “Dispositivos” do adb toolbox, toque em “Adicionar novo dispositivo”, selecione “Conexão remota” e “Método universal” e toque em “Continuar”.

4. Desative “Código de emparelhamento” no adb toolbox.

5. Preencha o IP e a porta de conexão da central.

   ![Informe o endereço IP e a porta de conexão da central.](../assets/tutorials/t20.webp)

   Informe o endereço IP e a porta de conexão da central.

6. Toque em “Conectar”.

7. Se a central pedir autorização de depuração, permita a conexão nela.

   Se a conexão continuar falhando, confirme que a central ainda está conectada ao ponto de acesso do celular e confira o IP atual e a porta indicada pelo fabricante. Se faltar permissão, pergunte à montadora ou ao administrador se esse modelo permite depuração.


### As opções do desenvolvedor não abrem na central mesmo tocando várias vezes no número da versão

Algumas centrais com Android Automotive OS exigem autorização da montadora para abrir as opções do desenvolvedor.

1. Consulte as instruções da montadora para saber se o modelo restringe as opções do desenvolvedor ou o ADB.
2. Se a central só permitir depuração por pessoal autorizado, peça assistência à montadora ou a um prestador autorizado.

- [Autorização da montadora para depuração no Android Automotive](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Confirmar a conexão

1. Volte à página “Dispositivos” do adb toolbox e confirme que a central aparece como “Conectado”.
2. Toque na engrenagem à direita da central, selecione “Selecionar dispositivo” e espere aparecer “Dispositivo selecionado”.
3. Abra o “Terminal” e toque no cartão com o nome do dispositivo na “Lista de dispositivos”. Se o terminal desse dispositivo já estiver aberto, selecione a aba dele. Digite `pwd` e envie. Se aparecer um caminho de pasta, inclusive apenas `/`, o terminal desse dispositivo está respondendo.
4. Se o comando não retornar resultado, siga as verificações para [dispositivo conectado que não executa comandos](FAQ.md#faq-command-not-working).
