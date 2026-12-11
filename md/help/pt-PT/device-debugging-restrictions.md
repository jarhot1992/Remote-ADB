<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Restrições de depuração por dispositivo

Encontre os passos para resolver problemas de depuração pelo modelo Android ou pelo aviso apresentado: depuração USB ou sem fios ausente, emparelhamento sem ligação, interrupções e falta de permissão.

[README](../../../README.md) · [Centro de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de secções

- [Procurar por modelo](#device-brands)
  - [Escolher marca](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [Escolher sistema](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Falha no emparelhamento sem fios](#wireless-pairing)
  - [Não encontro «Depuração sem fios»](#wireless-setting-missing)
  - [A procura do serviço de emparelhamento não termina](#pairing-service-search)
  - [O telemóvel mostra o código, mas a notificação não aparece](#pairing-notification-missing)
  - [O código expira ou o emparelhamento falha logo após o introduzir](#pairing-code-fails)
- [Restabelecer a ligação após uma interrupção](#reconnect-adb)
  - [A ligação cai ao bloquear o ecrã ou deixar a aplicação em segundo plano](#adb-background-disconnect)
  - [Mudou de Wi-Fi ou o telemóvel reiniciou](#adb-reconnect-after-network)
  - [Aparece emparelhado, mas não liga](#adb-paired-no-connection)
- [Permissões ADB limitadas](#adb-permissions)
  - [A opção de depuração está a cinzento ou não pode ser ativada](#debugging-switch-blocked)
  - [O dispositivo está ligado, mas a operação continua sem permissão](#adb-operation-denied)
  - [Alguns ficheiros não podem ser lidos ou a captura fica preta](#adb-files-and-screenshots)
  - [Falha ao instalar ou atualizar um APK](#adb-apk-installation)
    - [Assinaturas diferentes](#apk-signature-mismatch)
    - [Versão do sistema incompatível](#apk-android-version)
    - [Pacote incompleto](#apk-missing-split)
    - [Não é possível instalar uma versão anterior sobre a atual](#apk-version-downgrade)
    - [Falha na verificação da instalação](#apk-verification-failed)
    - [Confirmação de instalação cancelada](#apk-install-confirmation-cancelled)
- [Interrupções da depuração USB](#usb-debugging)
  - [O pedido «Permitir depuração USB» não aparece](#usb-authorization-missing)
  - [O telemóvel apenas carrega com o ecrã bloqueado](#usb-locked-charge-only)
  - [A ligação cai depois de mudar o modo USB](#usb-mode-disconnect)

Se não encontrar a depuração USB ou sem fios, consulte as [instruções para a marca do telemóvel ou tablet](#device-brands). Se não conseguir ligar, consulte os [passos de resolução de problemas de emparelhamento sem fios](#wireless-pairing). Se já estiver ligado mas [a ligação cair frequentemente](#reconnect-adb) ou [faltar permissão](#adb-permissions), abra os passos correspondentes.

<a id="device-brands"></a>

## Procurar por modelo


<a id="choose-debugging-brand"></a>

### Escolher marca

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### O computador não encontra o tablet Fire, apesar de a depuração USB estar ativa

Fire OS 7, com o modo USB definido como «Câmara» (PTP) ou outro modo.

1. Abra o painel de notificações, toque na notificação USB e escolha «Transferência de ficheiros». Se não houver notificação, altere em «Definições → Opções do dispositivo → Opções de programador → Ligação USB ao computador».
2. Quando aparecer «Permitir depuração USB», confirme que é o seu computador antes de permitir.

- [Ligação ADB em tablets Amazon Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### O computador não reconhece o telemóvel com um acessório ligado à porta lateral

Quando utiliza as duas portas USB-C ao mesmo tempo, a lateral costuma ter prioridade e as funções da porta inferior podem ficar limitadas.

1. Desligue o acessório USB-C lateral e mantenha apenas o cabo de dados da porta inferior para o computador.
2. Verifique se o telemóvel aparece na lista de dispositivos do computador.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Duas portas USB-C da ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Tocar no número da compilação não faz nada e as opções de programador não abrem

Android 14, versão do sistema 2.4.8.

1. Abra a loja de aplicações Bigme, encontre «Sistema → Definições» e atualize a aplicação «Definições».
2. Depois de atualizar, volte a «Acerca do telefone», toque novamente no número da compilação e confirme se as opções de programador aparecem.

- Bigme HiBreak Pro

- [Especificações do sistema do HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### A procura de emparelhamento para assim que saio do adb toolbox

Android 14, firmware 3.0.6, com «Atualização de aplicações em segundo plano» (Background App Refresh) nas definições.

1. Em «Definições → Atualização de aplicações em segundo plano», permita a execução do adb toolbox em segundo plano. Abra o adb toolbox e volte a emparelhar.

- Bigme HiBreak Pro Color

- [Especificações do sistema do HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### O Wi-Fi desliga quando o leitor entra em suspensão

Android 12.

1. Abra «Definições → Energia» e aumente o tempo até desligar a rede após a suspensão. Também pode manter o ecrã ativo durante a depuração.
2. Ative o ecrã do leitor, confirme que o Wi-Fi está ligado e a depuração sem fios ativa e ligue pelo adb toolbox.

- Note Air3 C

- [Definições de energia e suspensão BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Especificações oficiais do sistema BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### O adb toolbox reinicia ao voltar das definições

Android 15, versão do sistema anterior a FP5.VT2P.C.089.

1. Abra «Definições → Sistema → Atualização do sistema» e instale FP5.VT2P.C.089 ou posterior.
2. Depois de reiniciar o telemóvel, volte a emparelhar no adb toolbox.

- Fairphone 5

- [Histórico de versões do Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Não consegue ligar à rede Wi-Fi de 6 GHz utilizada na depuração sem fios

Fairphone 5 com Android 15 de origem e versão do sistema anterior a FP5.VT31.C.114. Este problema foi corrigido em FP5.VT31.C.114.

1. Ligue primeiro ambos os dispositivos à mesma rede Wi-Fi de confiança de 2,4 GHz ou 5 GHz e volte a emparelhar.
2. Se precisar de 6 GHz, instale FP5.VT31.C.114 ou posterior em «Definições → Sistema → Atualização do sistema».

- [Correção do Wi-Fi de 6 GHz no Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### A depuração USB está ativa, mas o telemóvel apenas carrega

/e/OS 4.2, com «Restringir USB» em «Trust» definido para recusar sempre ligações USB.

1. Verifique «Restringir USB» (Restrict USB) em «Definições → Segurança e privacidade → Mais definições de segurança e privacidade → Trust».
2. Se o telemóvel é seu, permita temporariamente ligações USB apenas quando estiver desbloqueado. Desbloqueie e confirme se o computador reconhece o telemóvel. Depois da depuração, reponha a definição anterior.

- Fairphone 5

- [Versões do /e/OS compatíveis com Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Escolheu «Transferência de ficheiros», mas não aparece a autorização de depuração USB

Android 15.

1. Abra «Opções de programador → Configuração USB predefinida» e escolha «Sem transferência de dados».
2. Mantenha o telemóvel desbloqueado. Quando aparecer «Permitir depuração USB», confirme que é o seu computador antes de autorizar.

- Fairphone 6（The Fairphone Gen. 6）

- [Versões do Android suportadas pelo Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### A notificação de emparelhamento desapareceu depois de limpar a memória

Versão au, Android 16.

1. Volte a abrir o adb toolbox e inicie o emparelhamento.
2. Antes de introduzir o código, não toque em «メモリクリーナー» (Limpeza de memória).

- arrows We2

- [Manual do utilizador do arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### O ecrã está em Fastboot mode e o ADB não encontra o telemóvel

1. Utilize as teclas de volume para escolher «Start» e confirme com o botão de alimentação.
2. Depois de iniciar o Android e desbloquear, verifique as opções de depuração e volte a ligar.

- [Modo Fastboot do Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### A notificação de emparelhamento não chega com a Poupança de bateria extrema ativa

Pixel 3 ou modelos posteriores com Poupança de bateria extrema.

1. Abra «Definições → Bateria → Poupança de bateria → Poupança de bateria extrema».
2. Escolha o adb toolbox entre as aplicações que podem continuar em execução e inicie o emparelhamento.

- [Poupança de bateria extrema do Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### O teclado desaparece assim que toco na notificação de emparelhamento

Telemóvel com Android 14 e Edge Gestures instalado.

1. Coloque o Edge Gestures em pausa, expanda a notificação de emparelhamento do adb toolbox e toque no campo para introduzir o código de seis dígitos.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### O emparelhamento falha depois de introduzir o código numa rede Wi-Fi 7

Android 15, com Wi-Fi 7 a utilizar simultaneamente as bandas de 5 GHz e 6 GHz.

1. Ligue o telemóvel à rede de confiança de 2,4 GHz do mesmo router. Se emparelhar por outro dispositivo, ligue-o também a essa rede.
2. Abra uma nova janela de código de emparelhamento no telemóvel e utilize o novo código de seis dígitos.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### O telemóvel indica que está emparelhado, mas não liga

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Confirme o número da compilação em «Definições → Acerca do telefone».
2. Se for esta versão, instale primeiro as atualizações do sistema disponíveis e volte a emparelhar.

- [Notas de versão do Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### A ligação de depuração cai ao tocar no botão rápido de Wi-Fi

Android 17 (CP3A.261005.005). Mesmo com o Wi-Fi ativo, o telemóvel pode já estar desligado da rede anterior.

1. Mantenha premido o botão rápido de Wi-Fi para abrir a lista de redes.
2. Volte à rede Wi-Fi de confiança que utilizava para depuração. Quando aparecer «Ligado», volte à depuração sem fios para consultar o endereço.

- Google Pixel 10a

- [Definições de ligação Wi-Fi do Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### As aplicações ou os ficheiros originais não aparecem no modo de reparação

Pixel com suporte para modo de reparação e atualização de dezembro de 2023 do Android 14 ou posterior instalada.

1. Depois da reparação, o proprietário deve abrir «Definições → Sistema → Modo de reparação», sair desse modo e confirmar a identidade quando solicitado.
2. Espere que o telemóvel reinicie e abra o adb toolbox para consultar as aplicações ou os ficheiros originais.

- [Modo de reparação do Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### Não é possível instalar um APK de 32 bits

Estes dois modelos Pixel só suportam aplicações de 64 bits desde o Android 13 de fábrica. Ao instalar um APK de 32 bits, pode surgir INSTALL_FAILED_NO_MATCHING_ABIS.

1. Peça uma versão de 64 bits ao responsável pela aplicação e instale essa versão.

- Google Pixel 7
- Google Pixel 7 Pro

- [Compatibilidade com aplicações Android de 64 bits](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Há um aviso de líquido ou resíduos na porta USB e o computador não encontra o telemóvel

1. Desligue o cabo USB. Se a porta estiver húmida, desligue o telemóvel e deixe secar à temperatura ambiente.
2. Espere que o sistema indique que a porta USB pode ser utilizada antes de ligar ao computador.

- [Resolução de avisos da porta USB do Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Não é possível iniciar novas ligações USB com o ecrã bloqueado

Android 16 ou posterior, com «Proteção USB» ativa na Proteção Avançada.

1. Desbloqueie o telemóvel e ligue-o ao seu computador.

- [Modelos Pixel e datas de lançamento](https://support.google.com/pixelphone/answer/15738422)
- [Versões do Android que suportam proteção USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Proteção USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Não encontro em «Acerca do telefone» um número da compilação em que possa tocar

Sistema Android 11 de origem da Hisense.

1. Abra «Definições → Acerca do telefone» e toque repetidamente em «Versão do kernel» até surgir o aviso de modo de programador.
2. Volte às definições e abra «Opções de programador» para encontrar as opções de depuração.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### As opções de programador não aparecem com a opção «Utilização por criança» ativa

Magic UI 4–6 ou MagicOS 7–11, com modo infantil ativo em «Equilíbrio digital» do telemóvel ou tablet.

1. Abra «Equilíbrio digital» nas definições do telemóvel ou tablet e confirme se o modo infantil está ativo.
2. Peça ao responsável para confirmar se a depuração é permitida. Se for necessário manter esta proteção, utilize outro dispositivo onde a depuração seja permitida.

- [Restrições ADB do modo infantil da HONOR e versões abrangidas](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Restrições de dispositivos do HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Não existe «Depuração sem fios» nas opções de programador

HONOR 50 com Magic UI 5.0 ou HONOR X30 com Magic UI 6.1 (Android 12).

1. Confirme a versão em «Definições → Acerca do telefone». No HONOR 50, pode procurar MagicOS 7.0 ou posterior em «Sistema e atualizações → Atualização de software».
2. Se a opção continuar ausente após atualizar, pode [ativar a depuração sem fios pelo computador](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### O dispositivo já está emparelhado, mas a primeira ligação indica falta de autorização

Android 14, ao utilizar um endereço encontrado automaticamente.

1. Confirme que o registo continua em «Dispositivos emparelhados». Volte à página «Depuração sem fios» e anote o IP e a porta de ligação atuais.
2. Introduza o endereço e a porta manualmente no adb toolbox. Se a primeira tentativa indicar falta de autorização, tente novamente com os mesmos dados.
3. Se continuar sem ligar, pode [ativar a depuração sem fios pelo computador](open-wireless-debugging.md) e utilizar uma porta fixa.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### A ligação e o Wi-Fi caem quando o ecrã se apaga

Magic UI 4 a 6 ou MagicOS 7 a 11, com a opção «Manter a ligação durante a suspensão» disponível no sistema.

1. Pesquise e ative «Manter a ligação durante a suspensão» nas definições e volte a ligar no adb toolbox.

- [Definições de quedas de Wi-Fi da HONOR e versões abrangidas](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Ligação durante a suspensão na HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### O sistema fecha a aplicação quando o ecrã se apaga ou a aplicação fica em segundo plano

MagicOS com «Início de aplicações» e o adb toolbox ainda gerido automaticamente pelo sistema.

1. Pesquise «Início de aplicações» nas definições, encontre o adb toolbox e desative a gestão automática.
2. Ative «Executar em segundo plano». Volte a abrir o adb toolbox e teste com o ecrã bloqueado.

- [Execução de aplicações em segundo plano na HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Depois de reiniciar, a depuração sem fios aparece ativa, mas não liga

MagicOS 11 (Android 17).

1. Desbloqueie o telemóvel e ligue à rede Wi-Fi de confiança utilizada anteriormente para depuração.
2. Abra «Opções de programador → Depuração sem fios», desative e reative a opção. Volte ao adb toolbox e ligue com o endereço e a porta atuais da página.

- HONOR Magic8 Pro（BKQ-N49）

- [Modelo e atualizações do HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Os dados originais não aparecem no modo de reparação

Nas versões Magic UI ou MagicOS com modo de reparação, os dados pessoais do proprietário ficam ocultos durante a reparação.

1. Depois da reparação, o proprietário deve abrir «My HONOR → Serviços → Mais → Reparação do dispositivo → Modo de reparação».
2. Se quiser manter ficheiros criados durante a reparação, faça primeiro uma cópia de segurança. Desative o modo de reparação, introduza a palavra-passe de bloqueio e volte ao adb toolbox para ligar.

- [Como sair do modo de reparação HONOR e versões abrangidas](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Como o modo de reparação HONOR protege os dados pessoais](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### O USB está ligado, mas o telemóvel não pede autorização de depuração

MagicOS 7.0, com o modo USB «Apenas carregar».

1. Confirme que a depuração USB está ativa. Em «Opções de programador → Selecionar configuração USB», escolha temporariamente «Fonte de áudio», se existir.
2. Quando surgir a autorização, confirme que é o seu computador, toque em «Permitir» e consulte a lista de dispositivos. Depois da depuração, pode repor o modo USB anterior.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### A depuração USB desativa ao sair das opções de programador ou após algum tempo sem utilização

1. Volte às opções de programador e ative «Permitir depuração ADB no modo de apenas carregamento».
2. Volte a ativar «Depuração USB» e confirme se o computador reconhece o telemóvel.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### As opções de programador não incluem «Depuração sem fios»

Algumas versões de EMUI 10–13, EMUI 15.0 e HarmonyOS 2–4, além do EMUI 14.2 do Mate X3.

1. Abra «Definições → Acerca do telefone», anote a versão completa e compare com as instruções da Huawei abaixo.
2. Se esta versão não tiver emparelhamento sem fios, a Huawei recomenda ligar o telemóvel ao computador com um cabo USB para depuração.

- [Versões do sistema Huawei sem depuração sem fios](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Modelo Huawei Mate X3 com EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### O modo infantil impede abrir as opções de programador ou a depuração USB

Telemóvel ou tablet Huawei com modo infantil ativo em «Equilíbrio digital».

1. Peça ao responsável para confirmar se a depuração é permitida neste dispositivo.

- [Resolução de problemas da opção de depuração USB na Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### O HarmonyOS NEXT não mostra um código de emparelhamento sem fios do Android

O adb toolbox não consegue ligar por ADB a telemóveis com HarmonyOS NEXT. Estes telemóveis utilizam depuração HDC.

1. Confirme primeiro a versão do sistema em «Definições → Acerca do telefone».
2. Se tocar em «Opções de programador» no «卓易通» não fizer nada e não houver um código de seis dígitos, utilize outro dispositivo Android compatível com ADB.

- [Modelos e versões do sistema](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modelos e versões do produto](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Sistemas que utilizam ADB ou HDC](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Instruções de depuração HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Aplicações compatíveis com HarmonyOS da Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### A procura de emparelhamento para ao mudar para as definições

EMUI 9.0 ou posterior, com «Início de aplicações» no Gestor do telefone.

1. Abra «Gestor do telefone → Início de aplicações» e encontre o adb toolbox.
2. Mude para gestão manual, permita a execução em segundo plano e volte ao adb toolbox para emparelhar.

- [Definições de execução em segundo plano na Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### A depuração cai quando o telemóvel troca o Wi-Fi fraco pelos dados móveis

Telemóvel com «Wi-Fi+» nas definições.

1. Abra as opções adicionais em «Definições → Wi-Fi» e encontre «Wi-Fi+».
2. Desative «Wi-Fi+» temporariamente e volte à rede Wi-Fi de confiança utilizada para depuração. Para voltar a ligar, siga os passos de [mudança de Wi-Fi ou reinício do telemóvel](#adb-reconnect-after-network).

- [Wi-Fi+ da Huawei](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### As opções de programador funcionam, mas as aplicações e os ficheiros desapareceram

Telemóvel ou tablet Huawei em «Modo de manutenção». Esta opção existe em alguns telemóveis com EMUI 12 a 15.

1. Depois da reparação, o proprietário deve abrir a notificação de «Modo de manutenção» e escolher «Desativar». Também pode desativar em «My HUAWEI → Serviços → Serviços rápidos → Mais → Modo de manutenção».
2. Introduza a palavra-passe de bloqueio quando solicitado e volte a ligar depois de sair. Se quiser manter ficheiros criados durante a reparação, faça uma cópia antes de sair.

- [Restrições de aplicações e ficheiros no modo de manutenção Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Versões EMUI com modo de manutenção Huawei](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### O HiSuite liga, mas a ferramenta ADB do computador não encontra o telemóvel

Para telemóveis já ligados pelo HDB do HiSuite e que suportam depuração USB.

1. O HDB do HiSuite e a depuração USB do telemóvel são opções distintas. Ative «Depuração USB» nas opções de programador do telemóvel.
2. Quando aparecer «Permitir depuração USB», confirme que é o seu computador de confiança e toque em «Permitir».

- [Ligações HDB e ADB do Huawei HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### O ADB não funciona no modo de apenas carregamento

Telemóvel com EMUI ou HarmonyOS 4.x compatível com ADB. Procure primeiro nas opções de programador a opção que permite depuração ADB no modo de apenas carregamento.

1. Nas opções de programador, permita a depuração ADB no modo de apenas carregamento.
2. Confirme que «Depuração USB» está ativa.

- [Modelos e versões do sistema](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Depuração ADB no modo de apenas carregamento](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Na primeira instalação de um APK por ADB, o telemóvel mostra «Instalar por USB»

XOS 16 (Android 16).

1. Leia o aviso no telemóvel onde vai instalar a aplicação e confirme que corresponde à instalação que acabou de iniciar.
2. Se o pacote é de uma origem de confiança, confirme no telemóvel e volte ao adb toolbox para verificar o resultado.

- Infinix HOT 60 Pro+（X6886）

- [Disponibilidade da atualização XOS 16 para o Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### O ADB está ligado, mas a instalação do APK é recusada

Modelo X678B com Android 14.

1. Procure primeiro a aplicação na loja de aplicações.
2. Se a aplicação só estiver disponível em APK, confirme que o ficheiro vem do responsável pela aplicação e abra-o no gestor de ficheiros do telemóvel de destino. Se continuar bloqueado, leia o aviso e confirme com o responsável qual a versão adequada.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### A aplicação deixa de procurar o serviço de emparelhamento ao mudar para as definições

Se a procura parar ao abrir as definições, procure «Consumo elevado em segundo plano» ou «Gestão do consumo em segundo plano» nas definições de bateria. Alguns dispositivos OriginOS 6 também têm esta opção.

1. Abra «Definições → Bateria → Consumo elevado em segundo plano» ou «Gestão do consumo em segundo plano», encontre o adb toolbox, permita a execução em segundo plano e reinicie o emparelhamento.


<a id="iqoo-usb-simulated-touch"></a>

##### O USB está ligado, mas os toques simulados não funcionam

Alguns telemóveis OriginOS ou Funtouch OS têm «Simular toques por USB» nas opções de programador.

1. Ative «Simular toques por USB» nas opções de programador e experimente tocar novamente.
2. Depois da depuração, reponha o estado anterior da opção.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Um telemóvel gerido não permite abrir as opções de programador ou a depuração USB

Se o telemóvel é gerido pelo Kyocera Device Control 6.0, o administrador pode desativar as opções de programador ou a depuração USB. Isto também pode ocorrer no DuraForce EX com Android 13 a 15.

1. Se toda a página de opções de programador estiver bloqueada, peça ao administrador para verificar «Desativar funções de depuração» (デバッグ機能の無効化) no Device Control.
2. Se apenas a depuração USB estiver bloqueada, peça ao administrador para verificar «Desativar depuração USB» (USB デバッグの無効化) em «Restrições USB».

- [Dispositivos e sistemas suportados pelo Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Políticas de depuração do Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### O computador não reconhece o tablet quando utiliza ambas as portas USB-C

Se houver acessórios ou cabos nas duas portas USB-C, o tablet dá prioridade à porta lateral de 10 Gbps.

1. Desligue o acessório da outra porta USB-C e mantenha apenas o cabo para o computador.
2. Se o computador estiver ligado à porta inferior, passe para a porta lateral de 10 Gbps e confirme se o tablet aparece no computador.

- Lenovo Legion Tab（TB320FC）

- [Diagrama e prioridade das portas USB-C do Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### O telemóvel Flyme está ligado, mas a operação indica falta de permissão

Procure primeiro «Proteção de pagamentos Flyme» nas opções de programador.

1. Se confirmar que a proteção de pagamentos Flyme bloqueou a operação, anote o estado da opção e desative-a temporariamente. A proteção de pagamentos fica suspensa enquanto estiver desativada.
2. Volte a ligar e repita a operação bloqueada. Depois da depuração, reponha a opção no estado anterior.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### O modo de programador está ativo, mas não encontro a depuração USB

Android 11, versão do sistema MAS_EPD305_L81B804_T44_V09.

1. Abra «Definições → Gestão de aplicações» no próprio leitor e ative aí «Depuração USB».
2. Verifique se o dispositivo aparece no computador. Se continuar ausente, consulte [interrupções da depuração USB](#usb-debugging).

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Depois de utilizar depuração USB e reiniciar, a depuração sem fios só mostra o IP, sem porta

Android 15, após utilizar depuração USB e reiniciar o telemóvel.

1. Nas opções de programador do telemóvel de destino, desative e reative «Depuração sem fios».
2. Espere que «Endereço IP e porta» apresente ambos os valores e volte ao adb toolbox para ligar com a nova porta.

- motorola edge 40 neo

- [Manual do Android 15 do motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### A aplicação na Pasta segura não recebe notificações de emparelhamento

No Android 13, 14 ou 16, se o adb toolbox está na «Pasta segura» do Moto Secure, verifique se a pasta oculta as notificações.

1. Pode emparelhar diretamente pelo adb toolbox instalado fora da Pasta segura.
2. Para emparelhar dentro da pasta, desbloqueie-a e abra «Gestor de notificações» no menu. Nas versões recentes, toque primeiro em «Mais definições». Permita a apresentação de notificações e volte a emparelhar.

- [Notificações do Moto Secure no Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Notificações do Moto Secure no Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Notificações do Moto Secure no Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### A notificação de emparelhamento não aparece com Moto Unplugged ativo

No Android 14 e 16, o Moto Unplugged oculta as notificações do painel.

1. Termine o Moto Unplugged nas definições rápidas ou no widget do ecrã inicial.
2. Volte a abrir o adb toolbox para emparelhar e abra o painel de notificações para confirmar que aparece a notificação.

- [Manual do Moto Unplugged no Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Manual do Moto Unplugged no Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### O ícone do adb toolbox fica a cinzento e a notificação de emparelhamento desaparece ao ativar a poupança de bateria

Android 16, com «Poupança máxima de bateria» (Maximum battery saver) ativa.

1. Abra as definições rápidas, mantenha premido «Poupança de bateria» e mude para a poupança padrão ou desative temporariamente a poupança de bateria.
2. Espere que o ícone do adb toolbox volte ao normal e abra a aplicação para emparelhar.

- [Poupança máxima de bateria no Android 16 da Motorola](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### A ligação funciona com o ecrã ligado, mas cai quando se apaga

Android 16.

1. Abra «Definições → Bateria → Otimização de aplicações em espera» e escolha o adb toolbox.
2. Desative a otimização automática desta aplicação, defina «Otimização de suspensão em espera» (Standby sleep optimization) como «Não otimizar» e teste com o ecrã apagado.

- moto g35 5G

- [Otimização em espera do moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### A notificação de emparelhamento não abre durante a partilha de ecrã

Modelo CPH2451, com OxygenOS 15.0.0.203.

1. Termine a partilha de ecrã e volte a emparelhar. Se continuar sem ver a notificação, consulte [código de emparelhamento disponível, mas sem notificação](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### A ligação de depuração cai por instantes ao bloquear ou desbloquear o ecrã

Android 16, com ligação pela porta fixa 5555.

1. Espere que o dispositivo volte a ficar online antes de continuar a operação interrompida.
2. Se o dispositivo continuar offline, volte a ligar no adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Permissões ADB limitadas

OnePlus Nord CE5 (OxygenOS 16.0.0) ligado mas sem permissão para uma operação, ou OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) sem «Monitorização de permissões».

1. Abra as opções de programador e procure uma das opções abaixo. Antes de alterar, anote se está ativa ou inativa.
2. Se se chamar «Monitorização de permissões», desative-a. Se se chamar «Desativar monitorização de permissões» ou «Desativar otimização do sistema» (Disable system optimization), ative-a temporariamente.
3. Volte a ligar no adb toolbox e confirme se a operação bloqueada funciona. Depois da depuração, reponha o estado anterior da opção.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### A transferência de ficheiros funciona, mas o computador não encontra um dispositivo de depuração USB

Telemóvel com OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) e computador com Windows 10.

1. Se existir «Desativar monitorização de permissões» nas opções de programador, ative temporariamente, reinicie o telemóvel e escolha «Transferência de ficheiros» no modo USB.
2. Consulte a lista de dispositivos. Depois de restabelecer a autorização, reponha «Desativar monitorização de permissões» no estado anterior e confirme que a ligação continua a funcionar.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### As opções de programador desaparecem após uma otimização pelo Gestor do telefone

1. Abra «Definições → Acerca do dispositivo → Versão» e toque 7 vezes em «Número da compilação».
2. Volte às opções de programador e confirme que a depuração sem fios está ativa.

- [Opções de programador na OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### O telemóvel está ligado ao Wi-Fi, mas só o adb toolbox não liga a outro dispositivo

ColorOS 7 ou posterior, com controlo individual do acesso à rede por aplicação.

1. Abra «Definições → Rede móvel» ou «Cartão SIM e dados móveis» e entre em «Utilização de dados → Permissões de rede».
2. Encontre o adb toolbox e permita que utilize o Wi-Fi. Se continuar sem encontrar dispositivos, consulte [procura contínua do serviço de emparelhamento](#pairing-service-search).

- [Permissões de rede na OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### O TCP/IP pode deixar de funcionar quando a ligação termina ou o ecrã se apaga

Em alguns telemóveis OPPO, a porta TCP/IP pode deixar de funcionar quando a ligação é interrompida ou o ecrã se apaga. Se não conseguir voltar a ligar, reative o TCP/IP.

1. Ligue o telemóvel ao computador com um cabo USB e reative o TCP/IP seguindo o tutorial [Ativar a depuração sem fios pelo computador](open-wireless-debugging.md).
2. Volte ao adb toolbox e ligue novamente ao dispositivo.


<a id="oppo-adb-permissions"></a>

##### Permissões ADB limitadas

Se uma operação indicar falta de permissão, procure primeiro «Monitorização de permissões» nas opções de programador.

1. Anote o estado anterior. Desative se a opção se chamar «Monitorização de permissões» ou ative se se chamar «Desativar monitorização de permissões».
2. Volte a ligar e repita a operação bloqueada. Depois da depuração, reponha a opção no estado anterior.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### As opções de programador desaparecem após uma análise pelo Gestor do telefone

1. Abra «Acerca do telefone» e toque repetidamente na versão do OS ou MIUI.
2. Volte a «Definições adicionais», abra «Opções de programador» e verifique «Depuração USB».
3. Deixe a análise ou otimização pelo Gestor do telefone para depois da depuração.

- [As opções de programador desaparecem após uma otimização pelo Gestor do telefone](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### O emparelhamento falha imediatamente após introduzir o código

Procure «Definições de apresentação de notificações» na gestão de notificações do MIUI.

1. Abra «Gestão de notificações → Definições de apresentação de notificações» e escolha «Estilo nativo».
2. Reabra a janela do código e introduza o novo código de seis dígitos na notificação de emparelhamento.
3. Quando surgir um novo registo em «Depuração sem fios → Dispositivos emparelhados», ligue pelo adb toolbox.


<a id="poco-adb-permissions"></a>

##### O telemóvel está ligado, mas a operação indica falta de permissão

Procure «Depuração USB (Definições de segurança)» nas opções de programador.

1. Ative «Depuração USB» e «Depuração USB (Definições de segurança)» nas opções de programador.
2. Se o telemóvel pedir confirmação da conta ou do cartão SIM, siga as instruções no ecrã.
3. Volte a ligar e repita a operação que indicou falta de permissão. Os ficheiros privados de outras aplicações podem continuar inacessíveis.


<a id="poco-miui-debugging-account"></a>

##### O telemóvel pede para iniciar sessão na conta ou inserir um cartão SIM ao ativar a depuração

Este aviso surge em alguns telemóveis MIUI ou HyperOS ao ativar «Depuração USB (Definições de segurança)» ou «Instalar por USB».

1. Mantenha o telemóvel ligado à Internet e siga as instruções para iniciar sessão na sua Conta Xiaomi ou confirmar que o seu cartão SIM foi reconhecido.
2. Volte às opções de programador e tente ativar novamente. Se continuar a surgir «Temporariamente limitado», contacte o apoio da Xiaomi.

- [Restrição do cartão SIM na instalação por USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### O telemóvel está ligado, mas as teclas simuladas não respondem

Android 12, com «Depuração USB (Definições de segurança)» nas opções de programador.

1. Ative «Depuração USB» e «Depuração USB (Definições de segurança)» nas opções de programador.
2. Se o sistema pedir confirmação da conta ou do cartão SIM, conclua primeiro a confirmação no telemóvel.
3. Reinicie o telemóvel, volte a ligar no adb toolbox e teste as teclas.

- POCO F3

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### O dispositivo está ligado por depuração sem fios, mas a operação continua sem permissão

Android 13 (realme UI 4.0), com «Desativar monitorização de permissões» nas opções de programador.

1. Nas opções de programador, desça até «Aplicações» e ative «Desativar monitorização de permissões» no fim desta secção.
2. Volte ao adb toolbox e repita a operação que indicou falta de permissão. Depois da depuração, reponha a opção no estado anterior.

- realme GT 2 Pro

- [Android 13 no realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Depois de atualizar, o USB apenas carrega e a janela para escolher o modo não aparece

REDMAGICOS10.0.6MR1_EU, com depuração USB ativa, mas o dispositivo apenas carrega.

1. Guarde o trabalho em curso. Desligue completamente o telemóvel e volte a ligá-lo com o botão de alimentação.
2. Se o problema for frequente, procure atualizações em «Atualização do sistema».

- REDMAGIC 9S Pro（NX769J）

- [Histórico oficial de atualizações do REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### O dispositivo não é encontrado com o ecrã apagado, mas volta ao acendê-lo

HyperOS OS4.0.5 (Android 16).

1. Ative o ecrã do telemóvel de destino e consulte o IP e a porta de ligação atuais na página principal de «Depuração sem fios».
2. Se o registo de emparelhamento anterior continuar presente, volte a ligar no adb toolbox com estes dados.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### O telemóvel desliga à hora programada e interrompe a depuração

Se a ligação cair sempre à mesma hora, confirme primeiro se o telemóvel tem um desligamento programado.

1. Abra «Definições → Bateria → Mais funcionalidades → Ligar/desligar programado» e consulte a hora de desligar.
2. Adie o desligamento para depois da depuração. Se o telemóvel já desligou, ligue-o, desbloqueie, verifique a depuração sem fios e volte a ligar.

- REDMI Note 13 Pro 5G

- [Programação de ligar e desligar do REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### O telemóvel está ligado, mas as teclas simuladas não respondem

Android 12, com «Depuração USB (Definições de segurança)» nas opções de programador.

1. Ative «Depuração USB» e «Depuração USB (Definições de segurança)» nas opções de programador.
2. Se o sistema pedir confirmação da conta ou do cartão SIM, conclua primeiro a confirmação no telemóvel.
3. Reinicie o telemóvel, volte a ligar no adb toolbox e teste as teclas.

- Redmi K40

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### O telemóvel pede para iniciar sessão na conta ou inserir um cartão SIM ao ativar a depuração

Este aviso surge em alguns telemóveis MIUI ou HyperOS ao ativar «Depuração USB (Definições de segurança)» ou «Instalar por USB».

1. Mantenha o telemóvel ligado à Internet e siga as instruções para iniciar sessão na sua Conta Xiaomi ou confirmar que o seu cartão SIM foi reconhecido.
2. Volte às opções de programador e tente ativar novamente. Se continuar a surgir «Temporariamente limitado», contacte o apoio da Xiaomi.

- [Restrição do cartão SIM na instalação por USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### As opções de programador estão totalmente bloqueadas

Telemóvel Samsung gerido por uma organização, com Android 11 ou posterior.

1. Peça ao administrador para verificar se o Knox Guard desativou o ADB e o modo de programador.

- [Políticas de depuração do Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### A depuração não funciona com o Bloqueador automático ativo

One UI 6.0 ou posterior. Se as duas opções de depuração do Galaxy S23 Ultra estiverem a cinzento, verifique também o Bloqueador automático.

1. Abra «Definições → Segurança e privacidade → Bloqueador automático» e confirme se está ativo.
2. Confirme que o dispositivo é seu e que os dispositivos e a rede em redor são de confiança antes de desativar temporariamente o Bloqueador automático. Volte às opções de programador e ative a depuração necessária. Reative a proteção depois de terminar.
3. Se a depuração funcionava e voltou a ser bloqueada, verifique «Ativar automaticamente». Na One UI 8.5 ou posterior, com esta opção ativa, o Bloqueador automático reativa-se após cerca de 30 minutos.
4. Se um dispositivo gerido pela empresa ou escola não permitir alterar esta opção, peça ao administrador para verificar as definições do bloqueador.

- [Modelos e versões One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Modelos e anúncios de atualização One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Bloqueador automático e restrições USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Reativação do Bloqueador automático Samsung após 30 minutos](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Políticas do Bloqueador automático Samsung em dispositivos de organizações](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### O telemóvel mostra o código, mas a notificação não tem campo de introdução

1. Abra «Definições → Notificações → Definições avançadas» e ative «Gerir categorias de notificação para cada aplicação».
2. Em «Definições → Aplicações → adb toolbox → Notificações → Categorias de notificação», ative «Descoberta de emparelhamento sem fios» e tente novamente. Se a notificação continuar ausente, consulte [código de emparelhamento disponível, mas sem notificação](#pairing-notification-missing).

- [Categorias de notificações de aplicações Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### O adb toolbox na Pasta Segura não recebe a notificação de emparelhamento

adb toolbox instalado na «Pasta Segura» Samsung.

1. Abra «Pasta Segura → Mais opções → Definições → Notificações → Notificações de aplicações» e confirme que o adb toolbox pode enviar notificações.
2. Se o problema só ocorrer com a Pasta Segura bloqueada, desbloqueie-a e abra o adb toolbox dentro dela para voltar a emparelhar.

- [Resolução de problemas de notificações da Pasta Segura Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### A notificação de emparelhamento também desaparece do painel com Não incomodar ativo

«Ocultar tudo» ou «Ocultar do painel de notificações» selecionado em «Não incomodar».

1. Nas definições rápidas, mantenha premido «Não incomodar» e abra «Permitido durante Não incomodar → Notificações de aplicações».
2. Adicione o adb toolbox às aplicações com notificações permitidas e inicie o emparelhamento.

- [Notificações no modo Não incomodar da Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### O adb toolbox deixa de procurar ao mudar para as definições

1. Abra «Definições → Bateria → Limites de utilização em segundo plano → Aplicações em suspensão profunda».
2. Se o adb toolbox estiver na lista, remova-o e abra a aplicação para emparelhar. Se ainda não encontrar o serviço, consulte [procura contínua do serviço de emparelhamento](#pairing-service-search).

- [Aplicações em suspensão profunda na Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### O telemóvel reinicia sozinho quando está inativo e a depuração cai

Se o telemóvel reinicia sozinho, verifique se «Reiniciar quando necessário» ou «Reiniciar conforme programado» está ativo em «Manutenção do dispositivo».

1. Consulte «Definições → Manutenção do dispositivo → Otimização automática → Reinício automático».
2. Durante a depuração, pode desativar temporariamente «Reiniciar quando necessário» ou adiar o reinício programado.
3. Se o telemóvel já reiniciou, desbloqueie, verifique a depuração sem fios e volte a ligar.

- [Otimização e reinício automáticos da Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### A depuração cai depois de introduzir o PIN de bloqueio

Android 16, com ligação por porta fixa via Wi-Fi ou por USB.

1. Desbloqueie o telemóvel e espere pelo ecrã inicial antes de ligar pelo adb toolbox.
2. Quando o dispositivo voltar a estar online, continue a operação interrompida.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Modelo e manual do Android 16 do Samsung Galaxy S21 FE](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### As aplicações ou os ficheiros originais não aparecem no modo de manutenção

One UI 5 ou posterior.

1. Depois da reparação, o proprietário deve abrir «Definições → Manutenção do dispositivo → Modo de manutenção», escolher sair e reiniciar e confirmar a identidade quando solicitado.
2. Depois de reiniciar, volte à sua conta e abra o adb toolbox para consultar as aplicações ou os ficheiros originais.

- [Modo de manutenção Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Os ficheiros guardados pela aplicação de mensagens duplicada não aparecem no adb toolbox

No Galaxy Note10+ com Android 11, os ficheiros transferidos pelo «Dual Messenger» ficam guardados separadamente.

1. No telemóvel, abra «Os Meus Ficheiros → Armazenamento interno → DualApp → DCIM» e entre na pasta da aplicação de mensagens.
2. Se «Os Meus Ficheiros» permitir copiar ou partilhar, guarde os ficheiros numa pasta comum da conta do proprietário, como «Download», e volte ao adb toolbox para os consultar.

- Samsung Galaxy Note10+

- [Dual Messenger da Samsung](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Várias aplicações não permitem capturas de ecrã num Samsung gerido pela empresa ou escola

Android 8 ou posterior, com Knox Manage e permissão de captura de ecrã desativada pelo administrador.

1. Abra algumas páginas comuns no telemóvel ou no perfil de trabalho e teste a função de captura do próprio telemóvel.
2. Se o telemóvel indicar que o administrador restringiu as capturas, peça-lhe para verificar a permissão de captura no Knox Manage.

- [Permissão de captura de ecrã no Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### A ligação cai ao ligar ao computador ou mudar o modo USB

Galaxy S20 (One UI 5.1, Android 13) ao ligar ao computador, ou Galaxy S23 (One UI 9, Android 17) ao mudar o modo USB para «Transferência de ficheiros».

1. Espere que o telemóvel volte a aparecer na lista de dispositivos.
2. Volte a ligar e continue a operação interrompida.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Versão do sistema Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### A depuração pelo computador encerra o DeX quando o telemóvel está na DeX Station

Telemóvel a executar DeX na base DeX Station.

1. Para continuar a utilizar o DeX, ligue o telemóvel e o dispositivo de depuração à mesma rede de confiança.
2. Se o telemóvel suportar depuração sem fios, pode continuar por ligação sem fios.

- [Depuração na Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Após uma hora com o ecrã bloqueado, uma nova ligação ao computador apenas carrega o telemóvel

One UI 7, com «Bloquear ligações USB quando bloqueado» ativo. Após uma hora com o ecrã bloqueado, os novos dispositivos USB ficam sujeitos a restrições.

1. Se o sistema pedir para desbloquear e voltar a ligar, desbloqueie o telemóvel primeiro.
2. Volte a ligar o telemóvel ao computador e confirme se a depuração USB voltou a funcionar.

- [Restrições USB com ecrã bloqueado na Samsung One UI 7](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### O serviço de emparelhamento não é encontrado com a poupança de bateria ativa

Com «長エネスイッチ» ativo.

1. Desative «長エネスイッチ» temporariamente e mantenha a ligação à mesma rede Wi-Fi.
2. Volte ao adb toolbox e emparelhe novamente.

- AQUOS sense8

- [Poupança de bateria do AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### O telemóvel desliga sozinho pouco depois de sair da base de carregamento

Android 14, com «Poupança de energia USB» definida para desligar automaticamente ao retirar a alimentação.

1. Ligue e desbloqueie o telemóvel e encontre «Poupança de energia USB» (USB Power Saving) em «Definições → Bateria».
2. Consulte a definição de desligamento automático após retirar a alimentação (Automatic power OFF). Se configurou esta opção, aumente o tempo de espera ou desative-a e volte ao adb toolbox para ligar.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Poupança de energia USB do Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Poupança de energia USB do Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Com STAMINA ativo, o serviço de emparelhamento deixa de ser encontrado ao abrir as definições

Confirme primeiro que o STAMINA está ativo e que o sistema permite definir o consumo em segundo plano de cada aplicação.

1. Abra «Definições → Aplicações → adb toolbox → Utilização da bateria pela aplicação».
2. Ative «Permitir utilização em segundo plano», escolha «Sem restrições» e volte ao adb toolbox para emparelhar.

- [Definições do Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Utilização da bateria por aplicação na Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Surge uma janela para escolher o modo ao ligar o USB

1. Mantenha o modo atual e feche a janela.
2. Se também surgir «Permitir depuração USB», confirme que é o seu computador antes de permitir.
3. Volte ao computador e confirme se o telemóvel continua na lista de dispositivos.

- [Ligação USB do Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Não encontro o número da compilação e premir confirmar não ativa as opções de programador

Android 11, com «SVN» em «Informações de software».

1. No telemóvel, abra «Definições → Acerca do telefone → Informações de software» e coloque o cursor em «SVN».
2. Prima repetidamente a tecla de função esquerda abaixo do ecrã até surgir o aviso de ativação do modo de programador. Volte às definições e confirme se aparecem as opções de programador.

- TCL FLIP Go（4058W）

- [Modelo e apoio oficial do TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### A procura de emparelhamento para quando o ecrã se apaga

Jelly 2 (Android 11) e Jelly Star (Android 13). Se a procura continuar a parar com o ecrã apagado mesmo depois de alterar a otimização da bateria, verifique as duas definições abaixo.

1. Abra «Definições → DuraSpeed» e permita a execução do adb toolbox em segundo plano.
2. Em «Definições → Assistência inteligente → App blocker», confirme que o adb toolbox não está bloqueado e volte a emparelhar.

- [Execução em segundo plano no Android 11](https://www.unihertz.com/products/jelly-2)
- [Execução em segundo plano no Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### A procura para ao abrir as definições ou apagar o ecrã

OriginOS com «Gestão do consumo em segundo plano» nas definições da bateria.

1. Se apenas o adb toolbox parar de procurar, escolha-o em «Definições → Bateria → Gestão do consumo em segundo plano» e ative «Permitir consumo elevado em segundo plano».
2. Se o «Modo de suspensão» também desligar o Wi-Fi, desative-o temporariamente em «Definições → Bateria». Volte a ligar ao Wi-Fi e depois no adb toolbox.

- [Consumo em segundo plano e acesso à rede na vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Interrupções sem fios no modo de suspensão da vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### O telemóvel passa para dados móveis quando a depuração cai

OriginOS com «Assistente de rede» e «Mudar automaticamente a rede de dados» ativo.

1. Em «Definições → WLAN → Assistente de rede», desative temporariamente «Mudar automaticamente a rede de dados». Volte ao Wi-Fi anterior e ligue novamente no adb toolbox.

- [Mudança automática da rede de dados na vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### A captura do ecrã de palavra-passe fica preta

OriginOS 4 (Android 14), com «Introdução segura» ou proteção contra capturas e gravações de ecrã ativa.

1. Introduza a palavra-passe no telemóvel e faça a captura depois de sair desse ecrã.

- vivo S18

- [Especificações do sistema do vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### O USB está ligado, mas os toques simulados não funcionam

Alguns telemóveis OriginOS ou Funtouch OS têm «Simular toques por USB» nas opções de programador.

1. Ative «Simular toques por USB» nas opções de programador e experimente tocar novamente.
2. Depois da depuração, reponha o estado anterior da opção.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### As opções de programador desaparecem após uma análise pelo Gestor do telefone

1. Abra «Acerca do telefone» e toque repetidamente na versão do OS ou MIUI.
2. Volte a «Definições adicionais», abra «Opções de programador» e verifique «Depuração USB».
3. Deixe a análise ou otimização pelo Gestor do telefone para depois da depuração.

- [Modelos e versões do sistema](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funcionalidades do Gestor do telefone](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Opções de programador ocultas após otimização](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Como aceder às opções de programador](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### O emparelhamento falha imediatamente após introduzir o código

Procure «Definições de apresentação de notificações» na gestão de notificações do MIUI.

1. Abra «Gestão de notificações → Definições de apresentação de notificações» e escolha «Estilo nativo».
2. Reabra a janela do código e introduza o novo código de seis dígitos na notificação de emparelhamento.
3. Quando surgir um novo registo em «Depuração sem fios → Dispositivos emparelhados», ligue pelo adb toolbox.


<a id="xiaomi-network-switching"></a>

##### A depuração cai depois de uma mudança automática de rede

Se o telemóvel mudou de rede quando a ligação caiu, procure «Mudança de rede» nas definições.

1. Abra «Definições → Wi-Fi → Aceleração de rede» e encontre «Mudança de rede».
2. Desative «Mudança de rede» temporariamente e volte ao Wi-Fi de confiança utilizado para depuração. Se ainda não conseguir ligar, consulte [mudança de Wi-Fi ou reinício do telemóvel](#adb-reconnect-after-network).

- [Mudança de rede na Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### O telemóvel está ligado, mas as teclas simuladas não respondem

Android 12, com «Depuração USB (Definições de segurança)» nas opções de programador.

1. Ative «Depuração USB» e «Depuração USB (Definições de segurança)» nas opções de programador.
2. Se o sistema pedir confirmação da conta ou do cartão SIM, conclua primeiro a confirmação no telemóvel.
3. Reinicie o telemóvel, volte a ligar no adb toolbox e teste as teclas.

- Mi 11X

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### O telemóvel está ligado, mas a operação indica falta de permissão

Procure «Depuração USB (Definições de segurança)» nas opções de programador.

1. Ative «Depuração USB» e «Depuração USB (Definições de segurança)» nas opções de programador.
2. Se o telemóvel pedir confirmação da conta ou do cartão SIM, siga as instruções no ecrã.
3. Volte a ligar e repita a operação que indicou falta de permissão. Os ficheiros privados de outras aplicações podem continuar inacessíveis.
4. Se as teclas simuladas continuarem sem responder, reinicie o telemóvel. Volte a ligar e teste as teclas.


<a id="miui-debugging-sim-account"></a>

##### O telemóvel pede para iniciar sessão na conta ou inserir um cartão SIM ao ativar a depuração

Este aviso surge em alguns telemóveis MIUI ou HyperOS ao ativar «Depuração USB (Definições de segurança)» ou «Instalar por USB».

1. Mantenha o telemóvel ligado à Internet e siga as instruções para iniciar sessão na sua Conta Xiaomi ou confirmar que o seu cartão SIM foi reconhecido.
2. Volte às opções de programador e tente ativar novamente. Se continuar a surgir «Temporariamente limitado», contacte o apoio da Xiaomi.

- [Restrição do cartão SIM na instalação por USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Tenta abrir a aplicação duplicada, mas abre a original

Telemóvel com MIUI ou HyperOS e a opção «Aplicações duplas» ativa.

1. No ecrã inicial do telemóvel de destino, toque no ícone com a marca de aplicação duplicada.
2. Confirme que aparece a conta da aplicação duplicada antes de continuar.

- [Aplicações duplas da Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Iniciar aplicações por utilizador no Android](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### O ADB está ligado, mas a instalação do APK por USB é bloqueada

MIUI com a opção separada «Instalar por USB» nas opções de programador e erro INSTALL_FAILED_USER_RESTRICTED na instalação.

1. Confirme primeiro que o pacote é de uma origem de confiança. Desbloqueie o telemóvel e verifique se há um pedido de instalação à espera de confirmação.
2. Se «Instalar por USB» estiver inativo, ative e instale o APK. Também pode instalar diretamente pela loja original.
3. Se ativar «Instalar por USB» exigir iniciar sessão na conta ou reconhecer um cartão SIM, consulte [o telemóvel pede para iniciar sessão na conta ou inserir um cartão SIM](#miui-debugging-sim-account).

- [Restrições de instalação por USB na Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Escolher sistema

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### A firewall bloqueia a ligação sem fios

Se limitou o Wi-Fi ou o acesso à rede em segundo plano do adb toolbox na «Firewall», verifique essa definição.

1. Abra a firewall do CalyxOS, permita ao adb toolbox utilizar a rede atual e volte a emparelhar.

- [Permitir acesso à rede na firewall do CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Não é possível iniciar a depuração USB com o ecrã bloqueado

Nas definições USB predefinidas, o bloqueio do ecrã restringe novos dispositivos USB. Se o Fairphone 5 ainda aceitar novos dispositivos USB enquanto está bloqueado, atualize para CalyxOS 6.4.1 ou posterior.

1. Desbloqueie primeiro o telemóvel e volte a ligar ao seu computador.
2. Se continuar apenas a carregar após desbloquear, verifique em «Definições → Segurança e privacidade → Restringir USB» se está definido para recusar sempre. Se já permite a ligação mas não surge a autorização, consulte [o pedido «Permitir depuração USB» não aparece](#usb-authorization-missing).

- [Restrições USB predefinidas do CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Restrições de ligação USB do Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### O botão «Depuração sem fios» desapareceu das definições rápidas

O botão pode desaparecer após atualizar de uma versão anterior para Android 17.

1. Ative «Depuração sem fios» em «Definições → Sistema → Opções de programador».

- [Definições de depuração sem fios do Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Os dispositivos deixam de ser encontrados depois de desativar a permissão de rede da aplicação

Se desativou a permissão «Rede» do adb toolbox, a aplicação também não consegue ligar ao próprio telemóvel pelo endereço local.

1. Ative a permissão «Rede» nas informações do adb toolbox e volte a emparelhar. Se continuar sem encontrar dispositivos, consulte [procura contínua do serviço de emparelhamento](#pairing-service-search).

- [Permissão de rede no GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### O telemóvel continua apenas a carregar após desbloquear

Verifique se «Porta USB-C» está definida como «Apenas carregar».

1. Abra «Definições → Segurança → Proteção contra exploits → Porta USB-C» e consulte o modo da porta.
2. Para utilizar depuração USB, escolha a predefinição «Apenas carregar quando bloqueado», desbloqueie o telemóvel e ligue ao seu computador. Se não surgir a autorização, consulte [o pedido «Permitir depuração USB» não aparece](#usb-authorization-missing).

- [Definições da porta USB-C no GrapheneOS](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## Falha no emparelhamento sem fios


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Não encontro «Depuração sem fios»

1. A ligação por código de emparelhamento exige Android 11 ou posterior. Consulte a versão em «Definições → Acerca do telefone» e procure «Depuração sem fios» nas opções de programador.
2. Se o telemóvel só tem o ponto de acesso ativo ou está ligado por cabo de rede, ligue primeiro a um Wi-Fi de confiança. Se a opção existir mas não puder ser ativada, consulte [opção de depuração a cinzento ou bloqueada](#debugging-switch-blocked).
3. Se o telemóvel não tiver esta opção, pode [ativar a depuração sem fios pelo computador](open-wireless-debugging.md).

- [Depuração sem fios no Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### A procura do serviço de emparelhamento não termina

1. No dispositivo de destino, abra «Emparelhar dispositivo com código de emparelhamento» e mantenha a janela aberta. Nas definições do telemóvel, encontre o adb toolbox e permita a execução em segundo plano. No Android 17 ou posterior, permita o acesso à rede local se for solicitado. Se recusou anteriormente, ative a permissão de rede local em «Permissões» nas informações do adb toolbox.
2. Para ligar outro dispositivo, coloque ambos na mesma rede Wi-Fi de confiança. Se a rede de convidados impedir a comunicação entre dispositivos, utilize outra rede.
3. Se já houver um registo de emparelhamento no telemóvel, consulte [aparece emparelhado, mas não liga](#adb-paired-no-connection).

- [Depuração sem fios no Android](https://developer.android.com/tools/adb#wireless)
- [Permissão de rede local no Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Isolamento de clientes no router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### O telemóvel mostra o código, mas a notificação não aparece

1. Desbloqueie o telemóvel e procure a notificação de emparelhamento do adb toolbox no painel de notificações. Com o «Arrefecimento de notificações» ativo, a notificação pode aparecer apenas no painel.
2. No Android 13 ou posterior, permita notificações em «Definições → Aplicações → adb toolbox → Notificações» e volte a emparelhar.
3. Se acabou de parar o adb toolbox, volte a abri-lo. Se estiver no espaço privado ou no perfil de trabalho, desbloqueie o espaço ou reative o perfil antes de abrir a aplicação. Se a partilha de ecrã ocultar o conteúdo das notificações, termine a partilha e volte a emparelhar.

- [Permissão de notificações do Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Partilha de ecrã no Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### O código expira ou o emparelhamento falha logo após o introduzir

1. Volte à depuração sem fios e reabra a janela do código de emparelhamento.
2. Mantenha a janela do código aberta. Para ligar o próprio telemóvel pela notificação, introduza nela o novo código de seis dígitos. Se não encontrar a notificação, consulte [o telemóvel mostra o código, mas a notificação não aparece](#pairing-notification-missing). Para outro dispositivo, atualize o código e a porta de emparelhamento no formulário do adb toolbox.
3. Se a janela do código desaparecer ao fechar ou sair das definições, volte a abri-la e siga os [passos de emparelhamento local](local-connection.md#section-2) ou [remoto](remote-connection.md#section-2), conforme o dispositivo.

- [Emparelhamento sem fios no Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Restabelecer a ligação após uma interrupção


<a id="adb-background-disconnect"></a>

### A ligação cai ao bloquear o ecrã ou deixar a aplicação em segundo plano

1. Desbloqueie o telemóvel, confirme que o Wi-Fi está ligado e a depuração sem fios ativa e volte a ligar.
2. Se a ligação cair assim que sai do adb toolbox, permita a execução em segundo plano nas definições da bateria da aplicação.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Mudou de Wi-Fi ou o telemóvel reiniciou

1. Nos dispositivos que utilizam a depuração sem fios do sistema, desbloqueie e ligue ao Wi-Fi, abra «Depuração sem fios» e volte a ligar com o IP e a porta de ligação atuais.
2. Ao ligar outro dispositivo pela porta fixa 5555, confirme o IP dele se mudou de Wi-Fi. Normalmente precisa de reativar a porta fixa após reiniciar. Se a ativou pelo emparelhamento na notificação, siga os [passos de recuperação local](local-connection.md#tcpip-reconnect). Se utilizou o computador, siga os [passos de ativação pelo computador](open-wireless-debugging.md#after-restart).

- [Resolução de problemas de ligação na depuração sem fios do Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Aparece emparelhado, mas não liga

1. Se o emparelhamento continuar registado, utilize o IP e a porta de ligação atuais da página «Depuração sem fios». Para o próprio telemóvel, siga os [passos para voltar a estabelecer a ligação local](local-connection.md#connection-check); para outro dispositivo, siga os [passos para voltar a estabelecer a ligação remota](remote-connection.md#already-paired).
2. Se só não conseguir ligar com a VPN ativa, verifique se a VPN permite acesso à rede local.
3. Se faltar autorização ou o registo anterior não existir, volte a emparelhar. Se acabou de limpar o armazenamento do adb toolbox, elimine primeiro o emparelhamento antigo no telemóvel de destino e volte a emparelhar.

- [Resolução de problemas de ligação na depuração sem fios do Android](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## Permissões ADB limitadas


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### A opção de depuração está a cinzento ou não pode ser ativada

1. Se o telemóvel estiver numa conta de convidado ou noutro utilizador, volte à conta do proprietário antes de abrir as opções de programador.
2. Se o telemóvel é gerido pelos pais, pela escola ou pela empresa, peça ao responsável ou administrador para confirmar se pode ativar a depuração.

- [Políticas de gestão do Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Definições de dispositivos Android no Family Link](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### O dispositivo está ligado, mas a operação continua sem permissão

1. Se apenas as aplicações com ícone de pasta de trabalho não funcionarem, peça ao administrador para confirmar se o perfil de trabalho permite depuração.
2. Se não conseguir desativar ou desinstalar uma aplicação do sistema, procure «Desativar» ou «Desinstalar» em «Definições → Aplicações» no telemóvel. Para problemas com ficheiros ou capturas, consulte [alguns ficheiros não podem ser lidos ou a captura fica preta](#adb-files-and-screenshots).
3. Se conseguir introduzir números, mas não texto em chinês ou emojis, volte ao «Modo de entrada de texto (predefinido)» no adb toolbox e introduza o texto novamente.

- [Políticas de depuração do perfil de trabalho Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Alguns ficheiros não podem ser lidos ou a captura fica preta

1. Se o telemóvel acabou de reiniciar, desbloqueie-o uma vez antes de aceder ao armazenamento partilhado. Se o ficheiro estiver noutro utilizador ou perfil de trabalho, abra a aplicação original nesse utilizador ou perfil e utilize as opções de partilha ou exportação permitidas pelo sistema. Mudar de utilizador não dá automaticamente ao ADB acesso aos ficheiros desse utilizador.
2. No Android 11 ou posterior, «Ficheiros locais» do adb toolbox não abre a pasta `Android/data` de outras aplicações. Se precisar desses ficheiros, exporte-os pela aplicação original.
3. Se a captura ficar preta, volte ao ecrã inicial do telemóvel e faça outra captura. Se o ecrã inicial for capturado normalmente, volte à aplicação anterior e procure uma opção de partilha ou exportação do conteúdo pretendido.

- [Restrições de captura de janelas seguras no Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Restrições de acesso ao armazenamento de outros utilizadores no Android](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Falha ao instalar ou atualizar um APK

1. Encontre abaixo o código de erro apresentado no adb toolbox. Se o telemóvel pedir confirmação da instalação, verifique primeiro o nome da aplicação e a origem do pacote.

<a id="apk-signature-mismatch"></a>

#### Assinaturas diferentes

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

A assinatura do novo pacote é diferente da da aplicação instalada. Atualize pela loja original ou peça ao responsável um pacote com a mesma assinatura. Se tiver de desinstalar primeiro, faça uma cópia de segurança dos dados da aplicação.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Versão do sistema incompatível

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK indica que o pacote exige um Android mais recente. Utilize uma versão compatível com o sistema atual do telemóvel. DEPRECATED_SDK_VERSION indica que o sistema bloqueou uma aplicação desenvolvida para um Android antigo. Obtenha uma versão atualizada junto do responsável pela aplicação.

<a id="apk-missing-split"></a>

#### Pacote incompleto

- `INSTALL_FAILED_MISSING_SPLIT`

Esta aplicação utiliza vários ficheiros de instalação e falta algum deles. Instale pela loja original ou peça o pacote completo ao responsável pela aplicação.

<a id="apk-version-downgrade"></a>

#### Não é possível instalar uma versão anterior sobre a atual

- `INSTALL_FAILED_VERSION_DOWNGRADE`

O pacote é anterior à versão instalada no telemóvel. Utilize um pacote da mesma versão ou de uma versão mais recente.

<a id="apk-verification-failed"></a>

#### Falha na verificação da instalação

- `INSTALL_FAILED_VERIFICATION_FAILURE`

O pacote não passou na verificação do sistema. Leia o aviso no telemóvel e obtenha o pacote na loja original ou junto do responsável pela aplicação.

<a id="apk-install-confirmation-cancelled"></a>

#### Confirmação de instalação cancelada

- `INSTALL_FAILED_ABORTED: User rejected permissions`

O pedido de instalação foi recusado no telemóvel. Desbloqueie e volte a instalar. Quando surgir o aviso, confirme o nome da aplicação antes de autorizar.

- [Regras de atualização de aplicações Android](https://developer.android.com/google/play/app-updates)
- [Versão mínima do Android para aplicações](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Restrições à instalação de aplicações antigas a partir do Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Restrições à instalação de pacotes divididos do Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## Interrupções da depuração USB


<a id="usb-authorization-missing"></a>

### O pedido «Permitir depuração USB» não aparece

1. Desbloqueie o telemóvel e confirme que a depuração USB está ativa nas opções de programador. Um computador já autorizado pode não gerar um novo pedido. Se a lista do Open Wireless Debugging no computador mostrar «Ready» (Pronto), pode continuar.
2. Se tiver uma pen USB, teclado ou outro acessório na porta USB do telemóvel, desligue-o primeiro. Num telemóvel gerido pela empresa ou escola, se a opção estiver a cinzento, peça ao administrador para verificar se é permitida a transferência de dados por USB.


<a id="usb-locked-charge-only"></a>

### O telemóvel apenas carrega com o ecrã bloqueado

1. Desbloqueie primeiro o telemóvel e confirme se o computador o reconhece.


<a id="usb-mode-disconnect"></a>

### A ligação cai depois de mudar o modo USB

1. Desbloqueie o telemóvel e reponha o modo USB utilizado antes da interrupção.
2. Quando surgir a autorização, confirme que é o seu computador e toque em «Permitir». Se não surgir, consulte [o pedido «Permitir depuração USB» não aparece](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação da televisão](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação pelo computador](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação da televisão](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação pelo computador](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação pelo computador](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação pelo computador](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Consulte os [passos de resolução de problemas no tutorial de ligação pelo computador](open-wireless-debugging.md#chromebook-usb-debugging-port).
