<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Restrições de depuração por dispositivo

Encontre soluções por modelo Android ou mensagem de erro: depuração USB ou sem fio ausente, emparelhamento sem conexão, quedas e falta de permissão.

[README](../../../README.md) · [Central de ajuda](README.md) · [Perguntas frequentes](FAQ.md) · [Tutoriais](tutorials.md) · [Languages](../README.md)

## Índice de seções

- [Procurar por modelo](#device-brands)
  - [Selecionar marca](#choose-debugging-brand)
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
  - [Selecionar sistema](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Falha no emparelhamento sem fio](#wireless-pairing)
  - [Não encontro “Depuração sem fio”](#wireless-setting-missing)
  - [A busca pelo serviço de emparelhamento não termina](#pairing-service-search)
  - [O celular mostra o código, mas a notificação não aparece](#pairing-notification-missing)
  - [O código expira ou o emparelhamento falha logo após digitá-lo](#pairing-code-fails)
- [Restabelecer a conexão após uma queda](#reconnect-adb)
  - [A conexão cai ao bloquear a tela ou deixar o aplicativo em segundo plano](#adb-background-disconnect)
  - [A rede Wi-Fi mudou ou o celular reiniciou](#adb-reconnect-after-network)
  - [Aparece como emparelhado, mas não conecta](#adb-paired-no-connection)
- [Permissões ADB restritas](#adb-permissions)
  - [A opção de depuração está acinzentada ou não pode ser ativada](#debugging-switch-blocked)
  - [O dispositivo está conectado, mas a operação continua sem permissão](#adb-operation-denied)
  - [Alguns arquivos não podem ser lidos ou a captura fica preta](#adb-files-and-screenshots)
  - [Falha ao instalar ou atualizar um APK](#adb-apk-installation)
    - [Assinaturas diferentes](#apk-signature-mismatch)
    - [Versão do sistema incompatível](#apk-android-version)
    - [Pacote incompleto](#apk-missing-split)
    - [Não é possível instalar uma versão anterior por cima da atual](#apk-version-downgrade)
    - [Falha na verificação da instalação](#apk-verification-failed)
    - [Confirmação da instalação cancelada](#apk-install-confirmation-cancelled)
- [Interrupções na depuração USB](#usb-debugging)
  - [A solicitação “Permitir depuração USB” não aparece](#usb-authorization-missing)
  - [O celular só carrega com a tela bloqueada](#usb-locked-charge-only)
  - [A conexão cai após mudar o modo USB](#usb-mode-disconnect)

Se não encontrar a depuração USB ou sem fio, consulte as [instruções para a marca do celular ou tablet](#device-brands). Se a conexão falhar, veja as [verificações de emparelhamento sem fio](#wireless-pairing). Se o dispositivo conectar, mas [desconectar com frequência](#reconnect-adb) ou [informar falta de permissão](#adb-permissions), abra as etapas correspondentes.

<a id="device-brands"></a>

## Procurar por modelo


<a id="choose-debugging-brand"></a>

### Selecionar marca

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### O computador não encontra o tablet Fire mesmo com a depuração USB ativada

Fire OS 7, com o modo USB definido como “Câmera” (PTP) ou outro modo.

1. Abra a área de notificações, toque na notificação USB e selecione “Transferência de arquivos”. Se não houver notificação, altere em “Configurações → Opções do dispositivo → Opções do desenvolvedor → Conexão USB com computador”.
2. Quando aparecer “Permitir depuração USB”, confirme que é o seu computador e permita.

- [Conexão ADB em tablets Amazon Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### O computador não reconhece o celular quando há um acessório na porta lateral

Quando as duas portas USB-C são usadas juntas, a lateral normalmente tem prioridade e as funções da porta inferior podem ficar limitadas.

1. Desconecte o acessório USB-C lateral e mantenha apenas o cabo de dados que liga a porta inferior ao computador.
2. Confira se o celular aparece na lista de dispositivos do computador.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Duas portas USB-C da ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Tocar no número da versão não faz nada e as opções do desenvolvedor não abrem

Android 14, versão do sistema 2.4.8.

1. Abra a loja de aplicativos Bigme, encontre “Sistema → Configurações” e atualize o aplicativo “Configurações”.
2. Após atualizar, volte a “Sobre o telefone”, toque novamente no número da versão e confira se as opções do desenvolvedor aparecem.

- Bigme HiBreak Pro

- [Especificações do sistema do HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### A busca de emparelhamento para assim que saio do adb toolbox

Android 14, firmware 3.0.6, com a opção “Atualização de apps em segundo plano” (Background App Refresh) nas configurações.

1. Em “Configurações → Atualização de apps em segundo plano”, permita que o adb toolbox funcione em segundo plano. Abra o adb toolbox e emparelhe novamente.

- Bigme HiBreak Pro Color

- [Especificações do sistema do HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### O Wi-Fi desconecta quando o leitor entra em suspensão

Android 12.

1. Abra “Configurações → Energia” e aumente o tempo até desconectar a rede após a suspensão. Você também pode manter a tela ativa durante a depuração.
2. Ative a tela do leitor, confirme que o Wi-Fi está conectado e a depuração sem fio ativada e conecte pelo adb toolbox.

- Note Air3 C

- [Energia e suspensão no BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Especificações oficiais do sistema BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### O adb toolbox reinicia ao voltar das configurações

Android 15, versão do sistema anterior à FP5.VT2P.C.089.

1. Abra “Configurações → Sistema → Atualização do sistema” e instale FP5.VT2P.C.089 ou superior.
2. Após reiniciar o celular, emparelhe novamente no adb toolbox.

- Fairphone 5

- [Histórico de versões do Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Não consigo conectar à rede Wi-Fi de 6 GHz usada na depuração sem fio

Fairphone 5 com Android 15 original e versão do sistema anterior à FP5.VT31.C.114. O problema foi corrigido na FP5.VT31.C.114.

1. Conecte primeiro os dois dispositivos à mesma rede Wi-Fi confiável de 2,4 GHz ou 5 GHz e emparelhe novamente.
2. Se precisar usar 6 GHz, instale FP5.VT31.C.114 ou superior em “Configurações → Sistema → Atualização do sistema”.

- [Correção do Wi-Fi de 6 GHz no Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### A depuração USB está ativada, mas o celular só carrega

/e/OS 4.2, com “Restringir USB” em “Trust” configurado para sempre recusar conexões USB.

1. Confira “Restringir USB” (Restrict USB) em “Configurações → Segurança e privacidade → Mais configurações de segurança e privacidade → Trust”.
2. Se o celular é seu, permita temporariamente conexões USB apenas enquanto ele estiver desbloqueado. Desbloqueie e confira se o computador reconhece o celular. Após a depuração, restaure a configuração anterior.

- Fairphone 5

- [Versões do /e/OS compatíveis com Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### A autorização de depuração USB não aparece mesmo após selecionar “Transferência de arquivos”

Android 15.

1. Abra “Opções do desenvolvedor → Configuração USB padrão” e selecione “Sem transferência de dados”.
2. Mantenha o celular desbloqueado. Quando aparecer “Permitir depuração USB”, confirme que é o seu computador antes de autorizar.

- Fairphone 6（The Fairphone Gen. 6）

- [Versões do Android compatíveis com Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### A notificação de emparelhamento desaparece após limpar a memória

Versão au, Android 16.

1. Abra o adb toolbox novamente e inicie o emparelhamento.
2. Antes de digitar o código, não toque em “メモリクリーナー” (Limpeza de memória).

- arrows We2

- [Manual do usuário do arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### O celular está na tela Fastboot mode e o ADB não o encontra

1. Use as teclas de volume para selecionar “Start” e confirme com o botão de energia.
2. Depois de iniciar o Android e desbloquear, confira as opções de depuração e conecte novamente.

- [Modo Fastboot do Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### A notificação de emparelhamento não aparece com a Economia extrema de bateria ativada

Pixel 3 ou modelos posteriores com Economia extrema de bateria.

1. Abra “Configurações → Bateria → Economia de bateria → Economia extrema de bateria”.
2. Inclua o adb toolbox entre os aplicativos que podem continuar funcionando e inicie o emparelhamento.

- [Economia extrema de bateria do Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### O teclado desaparece assim que toco na notificação de emparelhamento

Celular com Android 14 e Edge Gestures instalado.

1. Pause o Edge Gestures, expanda a notificação de emparelhamento do adb toolbox e toque no campo para digitar o código de seis dígitos.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### O emparelhamento falha após digitar o código em uma rede Wi-Fi 7

Android 15, com Wi-Fi 7 usando as bandas de 5 GHz e 6 GHz ao mesmo tempo.

1. Conecte o celular à rede confiável de 2,4 GHz do mesmo roteador. Se o emparelhamento for feito por outro dispositivo, conecte-o também a essa rede.
2. Abra uma nova janela de código de emparelhamento no celular e use o novo código de seis dígitos.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### O celular aparece como emparelhado, mas não conecta

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Confira o número da versão em “Configurações → Sobre o telefone”.
2. Se for essa versão, instale primeiro as atualizações do sistema disponíveis e emparelhe novamente.

- [Notas de versão do Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### A depuração desconecta após tocar no botão rápido de Wi-Fi

Android 17 (CP3A.261005.005). Mesmo com o Wi-Fi ativado, o celular pode ter desconectado da rede anterior.

1. Mantenha pressionado o botão rápido de Wi-Fi para abrir a lista de redes.
2. Reconecte à rede Wi-Fi confiável que você usava para depuração. Quando aparecer “Conectado”, volte à depuração sem fio para conferir o endereço.

- Google Pixel 10a

- [Configurações de conexão Wi-Fi do Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Os aplicativos ou arquivos originais não aparecem no modo de reparo

Pixel compatível com modo de reparo, com a atualização de dezembro de 2023 do Android 14 ou posterior instalada.

1. Após o reparo, o proprietário deve abrir “Configurações → Sistema → Modo de reparo”, sair desse modo e confirmar a identidade quando solicitado.
2. Espere o celular reiniciar e abra o adb toolbox para conferir os aplicativos ou arquivos originais.

- [Modo de reparo do Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### Um APK de 32 bits não instala

Esses dois modelos Pixel aceitam apenas aplicativos de 64 bits desde o Android 13 instalado de fábrica. Ao instalar um APK de 32 bits, pode aparecer INSTALL_FAILED_NO_MATCHING_ABIS.

1. Peça uma versão de 64 bits ao responsável pelo aplicativo e instale essa versão.

- Google Pixel 7
- Google Pixel 7 Pro

- [Compatibilidade com aplicativos Android de 64 bits](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Há um aviso de líquido ou detritos na porta USB e o computador não encontra o celular

1. Desconecte o cabo USB. Se a porta estiver úmida, desligue o celular e deixe secar em temperatura ambiente.
2. Espere o sistema informar que a porta USB pode ser usada antes de conectar ao computador.

- [Avisos da porta USB do Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Não é possível estabelecer novas conexões USB com a tela bloqueada

Android 16 ou superior, com “Proteção USB” ativada na Proteção Avançada.

1. Desbloqueie o celular e conecte ao seu computador.

- [Modelos Pixel e datas de lançamento](https://support.google.com/pixelphone/answer/15738422)
- [Versões do Android com proteção USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Proteção USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Não encontro um número da versão em que possa tocar na página “Sobre o telefone”

Sistema Android 11 original da Hisense.

1. Abra “Configurações → Sobre o telefone” e toque várias vezes em “Versão do kernel” até aparecer o aviso de modo de desenvolvedor.
2. Volte às configurações e abra “Opções do desenvolvedor” para procurar a depuração.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### As opções do desenvolvedor não aparecem com “Uso por criança” ativado

Magic UI 4–6 ou MagicOS 7–11, com modo infantil ativado em “Balanço digital” do celular ou tablet.

1. Abra “Balanço digital” nas configurações do celular ou tablet e confira se o modo infantil está ativado.
2. Peça ao responsável para confirmar se a depuração é permitida. Se essa proteção precisar ser mantida, use outro dispositivo em que a depuração seja permitida.

- [Restrições ADB do modo infantil da HONOR e versões afetadas](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Restrições de dispositivos do HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### “Depuração sem fio” não aparece nas opções do desenvolvedor

HONOR 50 com Magic UI 5.0 ou HONOR X30 com Magic UI 6.1 (Android 12).

1. Confira a versão em “Configurações → Sobre o telefone”. No HONOR 50, procure uma atualização para MagicOS 7.0 ou superior em “Sistema e atualizações → Atualização de software”.
2. Se a opção continuar sem aparecer após atualizar, você pode [ativar a depuração sem fio pelo computador](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### O dispositivo já está emparelhado, mas a primeira conexão aparece como não autorizada

Android 14, ao usar um endereço encontrado automaticamente.

1. Confirme que o registro ainda aparece em “Dispositivos emparelhados”. Volte à página “Depuração sem fio” e anote o IP e a porta de conexão atuais.
2. Preencha o endereço e a porta manualmente no adb toolbox. Se a primeira tentativa indicar falta de autorização, tente conectar novamente com os mesmos dados.
3. Se continuar sem conectar, você pode [ativar a depuração sem fio pelo computador](open-wireless-debugging.md) e usar a porta fixa.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### A conexão e o Wi-Fi caem quando a tela apaga

Magic UI 4 a 6 ou MagicOS 7 a 11, com a opção “Permanecer conectado durante a suspensão” disponível no sistema.

1. Pesquise e ative “Permanecer conectado durante a suspensão” nas configurações e reconecte no adb toolbox.

- [Configuração de quedas de Wi-Fi da HONOR e versões afetadas](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Conexão durante a suspensão na HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### O sistema fecha o aplicativo quando a tela apaga ou ele fica em segundo plano

MagicOS com “Inicialização de aplicativos”, com o adb toolbox ainda gerenciado automaticamente pelo sistema.

1. Pesquise “Inicialização de aplicativos” nas configurações, encontre o adb toolbox e desative “Gerenciar automaticamente” para ele.
2. Ative “Executar em segundo plano”. Abra o adb toolbox novamente e teste com a tela bloqueada.

- [Execução de aplicativos em segundo plano na HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Após reiniciar, a depuração sem fio aparece ativada, mas não conecta

MagicOS 11 (Android 17).

1. Desbloqueie o celular e conecte à rede Wi-Fi confiável que você usava para depuração.
2. Abra “Opções do desenvolvedor → Depuração sem fio”, desative e reative a opção. Volte ao adb toolbox e conecte usando o endereço e a porta atuais da página.

- HONOR Magic8 Pro（BKQ-N49）

- [Modelo e atualizações do HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Os dados originais não aparecem após entrar no modo de reparo

Em versões de Magic UI ou MagicOS com modo de reparo, os dados pessoais do proprietário ficam ocultos durante o reparo.

1. Após o reparo, o proprietário deve abrir “My HONOR → Serviços → Mais → Reparo do dispositivo → Modo de reparo”.
2. Faça primeiro um backup dos arquivos criados durante o reparo que você quer manter. Desative o modo de reparo, digite a senha da tela de bloqueio e volte ao adb toolbox para conectar.

- [Como sair do modo de reparo da HONOR e versões compatíveis](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Como o modo de reparo da HONOR protege os dados pessoais](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### O USB está conectado, mas o celular não pede autorização de depuração

MagicOS 7.0, com o modo USB “Somente carregar”.

1. Confirme que a depuração USB está ativada. Em “Opções do desenvolvedor → Selecionar configuração USB”, selecione temporariamente “Fonte de áudio”, se estiver disponível.
2. Quando a autorização aparecer, confirme que é o seu computador, toque em “Permitir” e confira a lista de dispositivos. Após a depuração, você pode restaurar o modo USB anterior.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### A depuração USB desativa ao sair das opções do desenvolvedor ou após algum tempo sem uso

1. Volte às opções do desenvolvedor e ative “Permitir depuração ADB no modo somente carregamento”.
2. Ative novamente a depuração USB e confira se o computador reconhece o celular.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### As opções do desenvolvedor não têm “Depuração sem fio”

Algumas versões de EMUI 10–13, EMUI 15.0 e HarmonyOS 2–4, além do EMUI 14.2 do Mate X3.

1. Abra “Configurações → Sobre o telefone”, anote a versão completa e compare com as instruções da Huawei abaixo.
2. Se essa versão não tiver uma opção de emparelhamento sem fio, a Huawei recomenda conectar o celular ao computador por USB para depuração.

- [Versões do sistema Huawei sem depuração sem fio](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [EMUI 14.2 do Huawei Mate X3](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### As opções do desenvolvedor ou a depuração USB não abrem no modo infantil

Celular ou tablet Huawei com modo infantil ativado em “Balanço digital”.

1. Peça ao responsável para confirmar se esse dispositivo pode ser usado para depuração.

- [Verificações da opção de depuração USB na Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### O HarmonyOS NEXT não mostra um código de emparelhamento sem fio do Android

O adb toolbox não conecta por ADB a celulares com HarmonyOS NEXT. Esses celulares usam depuração HDC.

1. Primeiro, confira a versão do sistema em “Configurações → Sobre o telefone”.
2. Se tocar em “Opções do desenvolvedor” no “卓易通” não fizer nada e não houver código de seis dígitos, use outro dispositivo Android compatível com ADB.

- [Modelos e versões do sistema](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modelos e versões do produto](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Sistemas que usam ADB ou HDC](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Depuração HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Aplicativos compatíveis com HarmonyOS da Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### A busca de emparelhamento para ao abrir as configurações

EMUI 9.0 ou superior, com “Inicialização de aplicativos” no Gerenciador do telefone.

1. Abra “Gerenciador do telefone → Inicialização de aplicativos” e encontre o adb toolbox.
2. Selecione o gerenciamento manual, permita a execução em segundo plano e volte ao adb toolbox para emparelhar.

- [Execução em segundo plano na Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### A depuração cai quando o celular troca o Wi-Fi fraco pelos dados móveis

Celular com “Wi-Fi+” nas configurações.

1. Abra as opções adicionais em “Configurações → Wi-Fi” e encontre “Wi-Fi+”.
2. Desative “Wi-Fi+” temporariamente e reconecte à rede Wi-Fi confiável usada na depuração. Para reconectar, siga as verificações de [mudança de Wi-Fi ou reinicialização do celular](#adb-reconnect-after-network).

- [Wi-Fi+ da Huawei](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### As opções do desenvolvedor funcionam, mas os aplicativos e arquivos desapareceram

Celular ou tablet Huawei no “Modo de manutenção”. Essa opção está disponível em alguns celulares com EMUI 12 a 15.

1. Após o reparo, o proprietário deve abrir a notificação de “Modo de manutenção” e selecionar “Desativar”. Também é possível desativar em “My HUAWEI → Serviços → Serviços rápidos → Mais → Modo de manutenção”.
2. Digite a senha de bloqueio quando solicitado e reconecte após sair. Se quiser manter arquivos criados durante o reparo, faça um backup antes de sair.

- [Restrições de aplicativos e arquivos no modo de manutenção da Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Versões do EMUI com modo de manutenção Huawei](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### O HiSuite conecta, mas a ferramenta ADB do computador não encontra o celular

Para celulares já conectados pelo HDB do HiSuite e que aceitam “Depuração USB”.

1. O HDB do HiSuite e a depuração USB do celular são opções diferentes. Ative “Depuração USB” nas opções do desenvolvedor do celular.
2. Quando aparecer “Permitir depuração USB”, confirme que é o seu computador confiável e toque em “Permitir”.

- [Conexões HDB e ADB do Huawei HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### O ADB não funciona no modo somente carregamento

Celular com EMUI ou HarmonyOS 4.x compatível com ADB. Primeiro, procure nas opções do desenvolvedor a opção que permite depuração ADB no modo somente carregamento.

1. Ative nas opções do desenvolvedor a depuração ADB no modo “Somente carregar”.
2. Confirme que “Depuração USB” está ativada.

- [Modelos e versões do sistema](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Depuração ADB no modo somente carregamento](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Ao instalar um APK por ADB pela primeira vez, o celular mostra “Instalar via USB”

XOS 16 (Android 16).

1. Leia o aviso no celular onde o aplicativo será instalado e confirme que corresponde à instalação que você acabou de iniciar.
2. Se o pacote veio de uma fonte confiável, confirme no celular e volte ao adb toolbox para conferir o resultado da instalação.

- Infinix HOT 60 Pro+（X6886）

- [Disponibilidade da atualização XOS 16 para o Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### O ADB está conectado, mas a instalação do APK é recusada

Modelo X678B com Android 14.

1. Procure primeiro o aplicativo na loja de aplicativos.
2. Se ele só estiver disponível em APK, confirme que o arquivo veio do responsável pelo aplicativo e abra-o no gerenciador de arquivos do celular de destino. Se continuar bloqueado, leia o aviso e pergunte ao responsável qual versão é compatível.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### O aplicativo para de procurar o serviço de emparelhamento ao abrir as configurações

Se a busca parar ao abrir as configurações, procure “Alto consumo em segundo plano” ou “Gerenciamento de consumo em segundo plano” nas configurações de bateria. Alguns dispositivos com OriginOS 6 também têm essa opção.

1. Abra “Configurações → Bateria → Alto consumo em segundo plano” ou “Gerenciamento de consumo em segundo plano”, encontre o adb toolbox, permita a execução em segundo plano e reinicie o emparelhamento.


<a id="iqoo-usb-simulated-touch"></a>

##### O USB está conectado, mas os toques simulados não funcionam

Alguns celulares com OriginOS ou Funtouch OS têm “Simular toques por USB” nas opções do desenvolvedor.

1. Ative “Simular toques por USB” nas opções do desenvolvedor e tente tocar novamente.
2. Após a depuração, restaure a opção ao estado anterior.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Um celular gerenciado não permite abrir as opções do desenvolvedor ou a depuração USB

Se o celular é gerenciado pelo Kyocera Device Control 6.0, o administrador pode desativar as opções do desenvolvedor ou a depuração USB. Isso também pode ocorrer no DuraForce EX com Android 13 a 15.

1. Se toda a página de opções do desenvolvedor estiver bloqueada, peça ao administrador para conferir “Desativar funções de depuração” (デバッグ機能の無効化) no Device Control.
2. Se apenas a depuração USB estiver bloqueada, peça ao administrador para conferir “Desativar depuração USB” (USB デバッグの無効化) em “Restrições USB”.

- [Dispositivos e sistemas compatíveis com Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Políticas de depuração do Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### O computador não reconhece o tablet quando as duas portas USB-C estão em uso

Se as duas portas USB-C tiverem acessórios ou cabos conectados, o tablet dará prioridade à porta lateral de 10 Gbps.

1. Desconecte o acessório da outra porta USB-C e mantenha apenas o cabo para o computador.
2. Se o computador estiver conectado na porta inferior, use a porta lateral de 10 Gbps e confira se o tablet aparece no computador.

- Lenovo Legion Tab（TB320FC）

- [Diagrama e prioridade das portas USB-C do Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### O celular Flyme está conectado, mas a operação informa falta de permissão

Primeiro, procure “Proteção de pagamentos Flyme” nas opções do desenvolvedor.

1. Se confirmar que a proteção de pagamentos Flyme bloqueou a operação, anote o estado da opção antes de desativá-la temporariamente. A proteção de pagamentos ficará suspensa enquanto ela estiver desativada.
2. Reconecte e repita a operação bloqueada. Após a depuração, restaure a opção ao estado anterior.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### O modo de desenvolvedor está ativado, mas não encontro a depuração USB

Android 11, versão do sistema MAS_EPD305_L81B804_T44_V09.

1. Abra “Configurações → Gerenciamento de aplicativos” no próprio leitor e ative “Depuração USB” ali.
2. Confira se o dispositivo aparece no computador. Se continuar sem aparecer, veja [interrupções na depuração USB](#usb-debugging).

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Após usar depuração USB e reiniciar, a depuração sem fio mostra apenas o IP, sem porta

Android 15, após usar a depuração USB e reiniciar o celular.

1. Nas opções do desenvolvedor do celular de destino, desative e reative “Depuração sem fio”.
2. Espere que “Endereço IP e porta” mostre os dois valores e volte ao adb toolbox para conectar pela nova porta.

- motorola edge 40 neo

- [Manual do Android 15 do motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### O aplicativo na Pasta segura não recebe a notificação de emparelhamento

No Android 13, 14 ou 16, se o adb toolbox estiver na “Pasta segura” do Moto Secure, confira se as notificações estão ocultas na pasta.

1. Você pode emparelhar diretamente pelo adb toolbox instalado fora da Pasta segura.
2. Para emparelhar dentro da pasta, desbloqueie-a e abra “Gerenciador de notificações” no menu. Em versões recentes, toque primeiro em “Mais configurações”. Permita a exibição de notificações e emparelhe novamente.

- [Notificações do Moto Secure no Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Notificações do Moto Secure no Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Notificações do Moto Secure no Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### A notificação de emparelhamento não aparece com Moto Unplugged ativado

No Android 14 e 16, o Moto Unplugged oculta as notificações da área de notificações.

1. Encerre o Moto Unplugged pelas configurações rápidas ou pelo widget da tela inicial.
2. Abra o adb toolbox e emparelhe novamente. Abra a área de notificações e confira se a notificação de emparelhamento aparece.

- [Manual do Moto Unplugged no Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Manual do Moto Unplugged no Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### O ícone do adb toolbox fica cinza e a notificação de emparelhamento desaparece ao ativar a economia de bateria

Android 16, com “Economia máxima de bateria” (Maximum battery saver) ativada.

1. Abra as configurações rápidas, mantenha pressionado “Economia de bateria” e volte à economia padrão ou desative temporariamente a economia de bateria.
2. Espere o ícone do adb toolbox voltar ao normal e abra o aplicativo para emparelhar.

- [Economia máxima de bateria no Android 16 da Motorola](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### A conexão funciona com a tela ligada, mas cai quando ela apaga

Android 16.

1. Abra “Configurações → Bateria → Otimização de apps em espera” e selecione o adb toolbox.
2. Desative a otimização automática desse aplicativo, defina “Otimização de suspensão em espera” (Standby sleep optimization) como “Não otimizar” e teste novamente com a tela apagada.

- moto g35 5G

- [Otimização em espera do moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### A notificação de emparelhamento não abre durante o compartilhamento de tela

Modelo CPH2451, com OxygenOS 15.0.0.203.

1. Encerre o compartilhamento de tela e emparelhe novamente. Se a notificação continuar sem aparecer, veja [código de emparelhamento disponível, mas sem notificação](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### A depuração desconecta brevemente ao bloquear ou desbloquear a tela

Android 16, usando conexão pela porta fixa 5555.

1. Espere o dispositivo voltar a ficar on-line antes de continuar a operação interrompida.
2. Se ele continuar off-line, conecte novamente no adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Permissões ADB restritas

OnePlus Nord CE5 (OxygenOS 16.0.0) conectado, mas sem permissão para a operação, ou OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) sem a opção “Monitoramento de permissões”.

1. Abra as opções do desenvolvedor e procure uma das opções abaixo. Antes de alterar, anote se ela está ativada ou desativada.
2. Se o nome for “Monitoramento de permissões”, desative. Se for “Desativar monitoramento de permissões” ou “Desativar otimização do sistema” (Disable system optimization), ative temporariamente.
3. Reconecte no adb toolbox e confira se a operação bloqueada funciona. Após a depuração, restaure a opção ao estado anterior.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### A transferência de arquivos funciona, mas o computador não encontra um dispositivo de depuração USB

Celular com OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) e computador com Windows 10.

1. Se houver “Desativar monitoramento de permissões” nas opções do desenvolvedor, ative temporariamente, reinicie o celular e selecione “Transferência de arquivos” como modo USB.
2. Confira a lista de dispositivos. Após restabelecer a autorização, restaure “Desativar monitoramento de permissões” ao estado anterior e confirme que a conexão continua funcionando.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### As opções do desenvolvedor desaparecem após uma otimização pelo Gerenciador do telefone

1. Abra “Configurações → Sobre o dispositivo → Versão” e toque 7 vezes em “Número da versão”.
2. Volte às opções do desenvolvedor e confira se a depuração sem fio está ativada.

- [Opções do desenvolvedor na OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### O celular está no Wi-Fi, mas só o adb toolbox não conecta a outro dispositivo

ColorOS 7 ou superior, com controle individual de acesso à rede por aplicativo.

1. Abra “Configurações → Rede móvel” ou “Cartão SIM e dados móveis” e entre em “Uso de dados → Permissões de rede”.
2. Encontre o adb toolbox e permita o uso de Wi-Fi. Se continuar sem encontrar dispositivos, veja [busca contínua pelo serviço de emparelhamento](#pairing-service-search).

- [Permissões de rede na OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### O TCP/IP pode parar de funcionar ao desconectar ou apagar a tela

Em alguns celulares OPPO, a porta TCP/IP pode parar de funcionar após a desconexão ou quando a tela apaga. Se não conseguir se conectar de novo, reative o TCP/IP.

1. Conecte o celular ao computador com um cabo USB e reative o TCP/IP seguindo o tutorial [Ativar a depuração sem fio pelo computador](open-wireless-debugging.md).
2. Volte ao adb toolbox e conecte o dispositivo novamente.


<a id="oppo-adb-permissions"></a>

##### Permissões ADB restritas

Se uma operação informar falta de permissão, procure primeiro “Monitoramento de permissões” nas opções do desenvolvedor.

1. Anote o estado original. Desative a opção se ela se chamar “Monitoramento de permissões” ou ative se ela se chamar “Desativar monitoramento de permissões”.
2. Reconecte e repita a operação bloqueada. Após a depuração, restaure a opção ao estado anterior.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### As opções do desenvolvedor desaparecem após uma verificação pelo Gerenciador do telefone

1. Abra “Sobre o telefone” e toque várias vezes na versão do OS ou MIUI.
2. Volte a “Configurações adicionais”, abra “Opções do desenvolvedor” e confira “Depuração USB”.
3. Deixe a verificação ou otimização pelo Gerenciador do telefone para depois da depuração.

- [As opções do desenvolvedor desaparecem após uma otimização pelo Gerenciador do telefone](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### O emparelhamento falha assim que digito o código

Procure “Configurações de exibição de notificações” no gerenciamento de notificações do MIUI.

1. Abra “Gerenciamento de notificações → Configurações de exibição de notificações” e selecione “Estilo nativo”.
2. Abra novamente a janela do código e digite o novo código de seis dígitos na notificação de emparelhamento.
3. Quando aparecer um novo registro em “Depuração sem fio → Dispositivos emparelhados”, conecte pelo adb toolbox.


<a id="poco-adb-permissions"></a>

##### O celular está conectado, mas a operação informa falta de permissão

Procure “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.

1. Ative “Depuração USB” e “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.
2. Se o celular pedir confirmação da conta ou do SIM, siga as instruções na tela.
3. Reconecte e repita a operação que informou falta de permissão. Os arquivos privados de outros aplicativos ainda podem ficar inacessíveis.


<a id="poco-miui-debugging-account"></a>

##### O celular pede para entrar na conta ou inserir um cartão SIM ao ativar a depuração

Esse aviso aparece em alguns celulares com MIUI ou HyperOS ao ativar “Depuração USB (Configurações de segurança)” ou “Instalar via USB”.

1. Mantenha o celular conectado à internet e siga as instruções para entrar na sua Conta Xiaomi ou confirmar que seu SIM foi reconhecido.
2. Volte às opções do desenvolvedor e tente ativar novamente. Se ainda aparecer “Restrito temporariamente”, entre em contato com o suporte da Xiaomi.

- [Restrição de SIM na instalação via USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### O celular está conectado, mas as teclas simuladas não funcionam

Android 12, com “Depuração USB (Configurações de segurança)” disponível nas opções do desenvolvedor.

1. Ative “Depuração USB” e “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.
2. Se o sistema pedir confirmação da conta ou do SIM, conclua a confirmação no celular primeiro.
3. Reinicie o celular, reconecte no adb toolbox e teste as teclas novamente.

- POCO F3

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### O dispositivo está conectado por depuração sem fio, mas a operação continua sem permissão

Android 13 (realme UI 4.0), com “Desativar monitoramento de permissões” nas opções do desenvolvedor.

1. Nas opções do desenvolvedor, role até “Apps” e ative “Desativar monitoramento de permissões” no fim dessa seção.
2. Volte ao adb toolbox e repita a operação que informou falta de permissão. Após a depuração, restaure a opção ao estado anterior.

- realme GT 2 Pro

- [Android 13 no realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Após atualizar, o USB só carrega e a janela para escolher o modo não aparece

REDMAGICOS10.0.6MR1_EU, com depuração USB ativada, mas o dispositivo apenas carrega.

1. Salve o que estiver fazendo. Desligue o celular completamente e ligue novamente pelo botão de energia.
2. Se o problema se repetir, procure atualizações em “Atualização do sistema”.

- REDMAGIC 9S Pro（NX769J）

- [Histórico oficial de atualizações do REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### O dispositivo não é encontrado com a tela apagada, mas volta ao acendê-la

HyperOS OS4.0.5 (Android 16).

1. Ative a tela do celular de destino e confira o IP e a porta de conexão atuais na página principal de “Depuração sem fio”.
2. Se o emparelhamento anterior ainda estiver registrado, reconecte no adb toolbox com esses dados.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### O celular desliga em um horário definido e interrompe a depuração

Se a conexão sempre cai no mesmo horário, confira primeiro se há um desligamento programado no celular.

1. Abra “Configurações → Bateria → Recursos adicionais → Programar ligar/desligar” e confira o horário de desligamento.
2. Adie o desligamento para depois da depuração. Se o celular já desligou, ligue e desbloqueie, confira a depuração sem fio e reconecte.

- REDMI Note 13 Pro 5G

- [Programação de ligar e desligar do REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### O celular está conectado, mas as teclas simuladas não funcionam

Android 12, com “Depuração USB (Configurações de segurança)” disponível nas opções do desenvolvedor.

1. Ative “Depuração USB” e “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.
2. Se o sistema pedir confirmação da conta ou do SIM, conclua a confirmação no celular primeiro.
3. Reinicie o celular, reconecte no adb toolbox e teste as teclas novamente.

- Redmi K40

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### O celular pede para entrar na conta ou inserir um cartão SIM ao ativar a depuração

Esse aviso aparece em alguns celulares com MIUI ou HyperOS ao ativar “Depuração USB (Configurações de segurança)” ou “Instalar via USB”.

1. Mantenha o celular conectado à internet e siga as instruções para entrar na sua Conta Xiaomi ou confirmar que seu SIM foi reconhecido.
2. Volte às opções do desenvolvedor e tente ativar novamente. Se ainda aparecer “Restrito temporariamente”, entre em contato com o suporte da Xiaomi.

- [Restrição de SIM na instalação via USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### As opções do desenvolvedor estão completamente bloqueadas

Celular Samsung gerenciado por uma organização, com Android 11 ou superior.

1. Peça ao administrador para conferir se o Knox Guard desativou o ADB e o modo de desenvolvedor.

- [Políticas de depuração do Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### A depuração não funciona com o Bloqueador Automático ativado

One UI 6.0 ou superior. Se as duas opções de depuração do Galaxy S23 Ultra estiverem acinzentadas, confira também o Bloqueador Automático.

1. Abra “Configurações → Segurança e privacidade → Bloqueador Automático” e confira se está ativado.
2. Confirme que o dispositivo é seu e que os dispositivos e a rede ao redor são confiáveis antes de desativar temporariamente o Bloqueador Automático. Volte às opções do desenvolvedor e ative a depuração necessária. Reative a proteção após terminar.
3. Se a depuração funcionava e voltou a ser bloqueada, confira “Ativar automaticamente”. Na One UI 8.5 ou superior, com essa opção ativada, o Bloqueador Automático volta a ser ativado após cerca de 30 minutos.
4. Se um dispositivo gerenciado pela empresa ou escola não permitir alterar essa opção, peça ao administrador para conferir as configurações do bloqueador.

- [Modelos e versões da One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Modelos e anúncios de atualização da One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Bloqueador Automático e restrições USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Reativação do Bloqueador Automático Samsung após 30 minutos](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Políticas do Bloqueador Automático Samsung em dispositivos de organizações](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### O celular mostra o código, mas a notificação não tem campo para digitá-lo

1. Abra “Configurações → Notificações → Configurações avançadas” e ative “Gerenciar categorias de notificação para cada app”.
2. Em “Configurações → Apps → adb toolbox → Notificações → Categorias de notificação”, ative “Descoberta de emparelhamento sem fio” e tente emparelhar novamente. Se a notificação continuar sem aparecer, veja [código de emparelhamento disponível, mas sem notificação](#pairing-notification-missing).

- [Categorias de notificação de aplicativos Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### O adb toolbox na Pasta Segura não recebe a notificação de emparelhamento

adb toolbox instalado na “Pasta Segura” da Samsung.

1. Abra “Pasta Segura → Mais opções → Configurações → Notificações → Notificações de aplicativos” e confirme que o adb toolbox pode enviar notificações.
2. Se isso ocorrer apenas com a Pasta Segura bloqueada, desbloqueie-a e abra o adb toolbox dentro dela para emparelhar novamente.

- [Notificações da Pasta Segura Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### A notificação de emparelhamento também fica oculta no painel com Não perturbe ativado

“Ocultar tudo” ou “Ocultar do painel de notificações” selecionado em “Não perturbe”.

1. Nas configurações rápidas, mantenha pressionado “Não perturbe” e abra “Permitido durante Não perturbe → Notificações de aplicativos”.
2. Adicione o adb toolbox aos aplicativos com notificações permitidas e inicie o emparelhamento.

- [Notificações no modo Não perturbe da Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### O adb toolbox para de buscar ao abrir as configurações

1. Abra “Configurações → Bateria → Limites de uso em segundo plano → Aplicativos em suspensão profunda”.
2. Se o adb toolbox estiver na lista, remova-o e abra o aplicativo para emparelhar. Se ainda não encontrar o serviço, veja [busca contínua pelo serviço de emparelhamento](#pairing-service-search).

- [Aplicativos em suspensão profunda na Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### O celular reinicia sozinho quando está sem uso e a depuração cai

Se o celular reinicia sozinho, confira se “Reiniciar quando necessário” ou “Reiniciar conforme programado” está ativado em “Assistência do aparelho”.

1. Confira em “Configurações → Assistência do aparelho → Otimização automática → Reinício automático”.
2. Durante a depuração, desative temporariamente “Reiniciar quando necessário” ou adie o reinício programado.
3. Se o celular já reiniciou, desbloqueie, confira a depuração sem fio e reconecte.

- [Otimização e reinício automáticos da Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### A depuração cai após digitar o PIN da tela de bloqueio

Android 16, com conexão por porta fixa via Wi-Fi ou por USB.

1. Desbloqueie o celular e espere a tela inicial aparecer antes de conectar pelo adb toolbox.
2. Quando o dispositivo ficar on-line, continue a operação interrompida.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Modelo e manual do Android 16 do Samsung Galaxy S21 FE](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Os aplicativos ou arquivos originais não aparecem no modo de manutenção

One UI 5 ou superior.

1. Após o reparo, o proprietário deve abrir “Configurações → Assistência do aparelho → Modo de manutenção”, escolher sair e reiniciar e confirmar a identidade quando solicitado.
2. Após reiniciar, volte à sua conta e abra o adb toolbox para conferir os aplicativos ou arquivos originais.

- [Modo de manutenção Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Os arquivos salvos pelo aplicativo de mensagens duplicado não aparecem no adb toolbox

No Galaxy Note10+ com Android 11, os arquivos baixados pelo “Dual Messenger” ficam em um local separado.

1. No celular, abra “Meus Arquivos → Armazenamento interno → DualApp → DCIM” e entre na pasta do aplicativo de mensagens.
2. Se “Meus Arquivos” permitir copiar ou compartilhar, salve os arquivos em uma pasta comum da conta do proprietário, como “Download”, e volte ao adb toolbox para acessá-los.

- Samsung Galaxy Note10+

- [Dual Messenger da Samsung](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Vários aplicativos não permitem capturas de tela em um Samsung gerenciado pela empresa ou escola

Android 8 ou superior, com Knox Manage e permissão de captura de tela desativada pelo administrador.

1. Abra algumas páginas comuns no celular ou no perfil de trabalho e teste a captura de tela do próprio celular.
2. Se o celular informar que o administrador restringiu as capturas, peça a ele para conferir a permissão no Knox Manage.

- [Permissão de captura de tela no Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### A conexão cai ao conectar ao computador ou alterar o modo USB

Galaxy S20 (One UI 5.1, Android 13) ao conectar ao computador, ou Galaxy S23 (One UI 9, Android 17) ao mudar o modo USB para “Transferência de arquivos”.

1. Espere o celular reaparecer na lista de dispositivos.
2. Reconecte e continue a operação interrompida.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Versão do sistema Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### A depuração pelo computador encerra o DeX quando o celular está na DeX Station

Celular executando DeX pela base DeX Station.

1. Para continuar usando o DeX, conecte o celular e o dispositivo de depuração à mesma rede confiável.
2. Se o celular aceitar depuração sem fio, você pode continuar pela conexão sem fio.

- [Depuração na Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Após uma hora com a tela bloqueada, uma nova conexão USB só carrega o celular

One UI 7, com “Bloquear conexões USB com o dispositivo bloqueado” ativado. Após uma hora com a tela bloqueada, novas conexões USB ficam restritas.

1. Se o sistema pedir para desbloquear e reconectar, desbloqueie o celular primeiro.
2. Reconecte o computador e confira se a depuração USB voltou a funcionar.

- [Restrições USB com a tela bloqueada na Samsung One UI 7](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### O serviço de emparelhamento não é encontrado no modo de economia de bateria

Com “長エネスイッチ” ativado.

1. Desative “長エネスイッチ” temporariamente e mantenha a conexão com a mesma rede Wi-Fi.
2. Volte ao adb toolbox e emparelhe novamente.

- AQUOS sense8

- [Economia de bateria do AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### O celular desliga sozinho pouco depois de sair da base de carregamento

Android 14, com a opção “Economia de energia USB” configurada para desligar automaticamente ao desconectar a alimentação.

1. Ligue e desbloqueie o celular e encontre “Economia de energia USB” (USB Power Saving) em “Configurações → Bateria”.
2. Confira o desligamento automático após desconectar a alimentação (Automatic power OFF). Se você configurou essa opção, aumente o tempo de espera ou desative-a e volte ao adb toolbox para conectar.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Economia de energia USB do Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Economia de energia USB do Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Com STAMINA ativado, o serviço de emparelhamento deixa de ser encontrado ao abrir as configurações

Confirme primeiro que o STAMINA está ativado e que o sistema permite configurar o consumo em segundo plano de cada aplicativo.

1. Abra “Configurações → Apps → adb toolbox → Uso da bateria pelo app”.
2. Ative “Permitir uso em segundo plano”, selecione “Sem restrições” e volte ao adb toolbox para emparelhar.

- [Configurações do Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Uso da bateria por aplicativo na Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Uma janela de escolha do modo aparece ao conectar o USB

1. Mantenha o modo atual e feche a janela.
2. Se também aparecer “Permitir depuração USB”, confirme que é o seu computador antes de permitir.
3. Volte ao computador e confira se o celular continua na lista de dispositivos.

- [Conexão USB do Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Não encontro o número da versão e pressionar confirmar não ativa as opções do desenvolvedor

Android 11, com “SVN” em “Informações do software”.

1. No celular, abra “Configurações → Sobre o telefone → Informações do software” e mova o cursor até “SVN”.
2. Pressione várias vezes a tecla de função esquerda abaixo da tela até aparecer o aviso de ativação do modo de desenvolvedor. Volte às configurações e confira se as opções do desenvolvedor aparecem.

- TCL FLIP Go（4058W）

- [Modelo e suporte oficial do TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### A busca de emparelhamento para quando a tela apaga

Jelly 2 (Android 11) e Jelly Star (Android 13). Se a busca continuar parando com a tela apagada mesmo após ajustar a otimização de bateria, confira as duas configurações abaixo.

1. Abra “Configurações → DuraSpeed” e permita que o adb toolbox funcione em segundo plano.
2. Em “Configurações → Assistência inteligente → App blocker”, confirme que o adb toolbox não está bloqueado e emparelhe novamente.

- [Execução em segundo plano no Android 11](https://www.unihertz.com/products/jelly-2)
- [Execução em segundo plano no Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### A busca para ao abrir as configurações ou apagar a tela

OriginOS com “Gerenciamento de consumo em segundo plano” nas configurações de bateria.

1. Se apenas o adb toolbox parar de buscar, selecione-o em “Configurações → Bateria → Gerenciamento de consumo em segundo plano” e ative “Permitir alto consumo em segundo plano”.
2. Se o “Modo de suspensão” também desconectar o Wi-Fi, desative-o temporariamente em “Configurações → Bateria”. Reconecte ao Wi-Fi e depois pelo adb toolbox.

- [Consumo em segundo plano e acesso à rede na vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Desconexões sem fio no modo de suspensão da vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### O celular muda para dados móveis quando a depuração cai

OriginOS com “Assistente de rede” e “Alternar automaticamente a rede de dados” ativado.

1. Em “Configurações → WLAN → Assistente de rede”, desative temporariamente “Alternar automaticamente a rede de dados”. Volte à rede Wi-Fi anterior e reconecte no adb toolbox.

- [Troca automática da rede de dados na vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### A captura da tela de senha fica preta

OriginOS 4 (Android 14), com “Entrada segura” ou proteção contra capturas e gravação de tela ativada.

1. Digite a senha no celular. Faça a captura depois de sair da tela de senha.

- vivo S18

- [Especificações do sistema do vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### O USB está conectado, mas os toques simulados não funcionam

Alguns celulares com OriginOS ou Funtouch OS têm “Simular toques por USB” nas opções do desenvolvedor.

1. Ative “Simular toques por USB” nas opções do desenvolvedor e tente tocar novamente.
2. Após a depuração, restaure a opção ao estado anterior.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### As opções do desenvolvedor desaparecem após uma verificação pelo Gerenciador do telefone

1. Abra “Sobre o telefone” e toque várias vezes na versão do OS ou MIUI.
2. Volte a “Configurações adicionais”, abra “Opções do desenvolvedor” e confira “Depuração USB”.
3. Deixe a verificação ou otimização pelo Gerenciador do telefone para depois da depuração.

- [Modelos e versões do sistema](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funções do Gerenciador do telefone](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Opções do desenvolvedor ocultas após otimização](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Como acessar as opções do desenvolvedor](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### O emparelhamento falha assim que digito o código

Procure “Configurações de exibição de notificações” no gerenciamento de notificações do MIUI.

1. Abra “Gerenciamento de notificações → Configurações de exibição de notificações” e selecione “Estilo nativo”.
2. Abra novamente a janela do código e digite o novo código de seis dígitos na notificação de emparelhamento.
3. Quando aparecer um novo registro em “Depuração sem fio → Dispositivos emparelhados”, conecte pelo adb toolbox.


<a id="xiaomi-network-switching"></a>

##### A depuração cai após uma troca automática de rede

Se o celular mudou de rede quando a conexão caiu, procure “Alternância de rede” nas configurações.

1. Abra “Configurações → Wi-Fi → Aceleração de rede” e encontre “Alternância de rede”.
2. Desative “Alternância de rede” temporariamente e volte à rede Wi-Fi confiável usada na depuração. Se continuar sem conectar, veja [mudança de Wi-Fi ou reinicialização do celular](#adb-reconnect-after-network).

- [Alternância de rede na Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### O celular está conectado, mas as teclas simuladas não funcionam

Android 12, com “Depuração USB (Configurações de segurança)” disponível nas opções do desenvolvedor.

1. Ative “Depuração USB” e “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.
2. Se o sistema pedir confirmação da conta ou do SIM, conclua a confirmação no celular primeiro.
3. Reinicie o celular, reconecte no adb toolbox e teste as teclas novamente.

- Mi 11X

- [Configuração oficial de depuração de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### O celular está conectado, mas a operação informa falta de permissão

Procure “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.

1. Ative “Depuração USB” e “Depuração USB (Configurações de segurança)” nas opções do desenvolvedor.
2. Se o celular pedir confirmação da conta ou do SIM, siga as instruções na tela.
3. Reconecte e repita a operação que informou falta de permissão. Os arquivos privados de outros aplicativos ainda podem ficar inacessíveis.
4. Se as teclas simuladas continuarem sem resposta, reinicie o celular. Reconecte e teste as teclas novamente.


<a id="miui-debugging-sim-account"></a>

##### O celular pede para entrar na conta ou inserir um cartão SIM ao ativar a depuração

Esse aviso aparece em alguns celulares com MIUI ou HyperOS ao ativar “Depuração USB (Configurações de segurança)” ou “Instalar via USB”.

1. Mantenha o celular conectado à internet e siga as instruções para entrar na sua Conta Xiaomi ou confirmar que seu SIM foi reconhecido.
2. Volte às opções do desenvolvedor e tente ativar novamente. Se ainda aparecer “Restrito temporariamente”, entre em contato com o suporte da Xiaomi.

- [Restrição de SIM na instalação via USB da Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Tento abrir o aplicativo duplicado, mas abre o original

Celular com MIUI ou HyperOS e a opção “Apps duplos” ativada.

1. Na tela inicial do celular de destino, toque no ícone com a marca de aplicativo duplicado.
2. Confira se a conta do aplicativo duplicado aparece antes de continuar.

- [Apps duplos da Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Iniciar aplicativos por usuário no Android](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### O ADB está conectado, mas a instalação do APK por USB é bloqueada

MIUI com a opção separada “Instalar via USB” nas opções do desenvolvedor e erro INSTALL_FAILED_USER_RESTRICTED na instalação.

1. Confirme primeiro que o pacote vem de uma fonte confiável. Desbloqueie o celular e veja se há uma solicitação de instalação aguardando confirmação.
2. Se “Instalar via USB” estiver desativado, ative e instale o APK. Você também pode instalar diretamente pela loja original.
3. Se ativar “Instalar via USB” exigir entrar na conta ou reconhecer um cartão SIM, veja [o celular pede para entrar na conta ou inserir um cartão SIM](#miui-debugging-sim-account).

- [Restrições de instalação via USB na Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Selecionar sistema

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### O firewall bloqueia a conexão sem fio

Se você restringiu o Wi-Fi ou o acesso à rede em segundo plano do adb toolbox no “Firewall”, confira essa configuração.

1. Abra o firewall do CalyxOS, permita que o adb toolbox use a rede atual e emparelhe novamente.

- [Permitir acesso à rede no firewall do CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Não é possível iniciar a depuração USB com a tela bloqueada

Na configuração USB padrão, a tela bloqueada restringe novos dispositivos USB. Se o Fairphone 5 ainda aceitar novos dispositivos USB enquanto estiver bloqueado, atualize para CalyxOS 6.4.1 ou superior.

1. Desbloqueie o celular antes de reconectar ao seu computador.
2. Se continuar apenas carregando após desbloquear, confira se “Configurações → Segurança e privacidade → Restringir USB” está definido para sempre recusar. Se a conexão for permitida, mas a autorização não aparecer, veja [a solicitação “Permitir depuração USB” não aparece](#usb-authorization-missing).

- [Restrições USB padrão do CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Restrições de conexão USB do Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### O botão “Depuração sem fio” desapareceu das configurações rápidas

O botão pode desaparecer após atualizar uma versão anterior para Android 17.

1. Ative “Depuração sem fio” em “Configurações → Sistema → Opções do desenvolvedor”.

- [Configurações de depuração sem fio do Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Os dispositivos não são encontrados após desativar a permissão de rede do aplicativo

Se a permissão “Rede” do adb toolbox estiver desativada, o aplicativo também não consegue conectar ao próprio celular pelo endereço local.

1. Ative a permissão “Rede” nas informações do adb toolbox e emparelhe novamente. Se continuar sem encontrar dispositivos, veja [busca contínua pelo serviço de emparelhamento](#pairing-service-search).

- [Permissão de rede no GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### O celular continua apenas carregando após desbloquear

Confira se a opção “Porta USB-C” está definida como “Somente carregar”.

1. Abra “Configurações → Segurança → Proteção contra exploits → Porta USB-C” e confira o modo da porta.
2. Para depuração USB, selecione o padrão “Somente carregar quando bloqueado”, desbloqueie o celular e conecte ao seu computador. Se a autorização não aparecer, veja [a solicitação “Permitir depuração USB” não aparece](#usb-authorization-missing).

- [Configurações da porta USB-C no GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## Falha no emparelhamento sem fio


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Não encontro “Depuração sem fio”

1. A conexão por código de emparelhamento exige Android 11 ou superior. Confira a versão em “Configurações → Sobre o telefone” e procure “Depuração sem fio” nas opções do desenvolvedor.
2. Se o celular estiver apenas com o ponto de acesso ativado ou conectado por cabo de rede, conecte primeiro a uma rede Wi-Fi confiável. Se a opção aparecer, mas não puder ser ativada, veja [opção de depuração acinzentada ou bloqueada](#debugging-switch-blocked).
3. Se o celular não tiver essa opção, você pode [ativar a depuração sem fio pelo computador](open-wireless-debugging.md).

- [Depuração sem fio no Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### A busca pelo serviço de emparelhamento não termina

1. No dispositivo que você quer conectar, abra “Emparelhar dispositivo com código de emparelhamento” e mantenha a janela aberta. Nas configurações do celular, encontre o adb toolbox e permita a execução em segundo plano. No Android 17 ou superior, permita o acesso à rede local se solicitado. Se você recusou antes, ative a permissão de rede local em “Permissões” nas informações do adb toolbox.
2. Para conectar outro dispositivo, conecte os dois à mesma rede Wi-Fi confiável. Se a rede de convidados bloquear a comunicação entre dispositivos, use outra rede.
3. Se já houver um emparelhamento registrado no celular, veja [aparece como emparelhado, mas não conecta](#adb-paired-no-connection).

- [Depuração sem fio no Android](https://developer.android.com/tools/adb#wireless)
- [Permissão de rede local no Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Isolamento de clientes no roteador](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### O celular mostra o código, mas a notificação não aparece

1. Desbloqueie o celular e procure a notificação de emparelhamento do adb toolbox na área de notificações. Com o “Resfriamento de notificações” ativado, a notificação pode aparecer apenas nessa área.
2. No Android 13 ou superior, permita notificações em “Configurações → Apps → adb toolbox → Notificações” e emparelhe novamente.
3. Se você acabou de parar o adb toolbox, abra-o novamente. Se ele estiver no espaço privado ou no perfil de trabalho, desbloqueie o espaço ou reative o perfil antes de abrir. Se o compartilhamento de tela ocultar o conteúdo da notificação, encerre o compartilhamento e emparelhe novamente.

- [Permissão de notificações do Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Compartilhamento de tela no Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### O código expira ou o emparelhamento falha logo após digitá-lo

1. Volte à depuração sem fio e abra novamente a janela do código de emparelhamento.
2. Mantenha a janela do código aberta. Para conectar o próprio celular pela notificação, digite nela o novo código de seis dígitos. Se a notificação não aparecer, veja [o celular mostra o código, mas a notificação não aparece](#pairing-notification-missing). Para conectar outro dispositivo, atualize o código e a porta de emparelhamento no formulário do adb toolbox.
3. Se a janela do código desaparecer ao fechar ou sair das configurações, abra-a novamente e siga as [etapas de emparelhamento local](local-connection.md#section-2) ou [remoto](remote-connection.md#section-2), conforme o dispositivo.

- [Emparelhamento sem fio no Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Restabelecer a conexão após uma queda


<a id="adb-background-disconnect"></a>

### A conexão cai ao bloquear a tela ou deixar o aplicativo em segundo plano

1. Desbloqueie o celular, confirme que o Wi-Fi está conectado e a depuração sem fio ativada e conecte novamente.
2. Se a conexão cair assim que você sair do adb toolbox, permita a execução em segundo plano nas configurações de bateria do aplicativo.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### A rede Wi-Fi mudou ou o celular reiniciou

1. Em dispositivos que usam a depuração sem fio do sistema, desbloqueie e conecte ao Wi-Fi, abra a página “Depuração sem fio” e reconecte com o IP e a porta de conexão atuais.
2. Ao conectar outro dispositivo pela porta fixa 5555, confira o IP dele se a rede Wi-Fi mudou. Normalmente é preciso reativar a porta fixa após reiniciar. Se você a ativou pelo emparelhamento na notificação, siga as [etapas de recuperação local](local-connection.md#tcpip-reconnect). Se usou o computador, siga as [etapas de ativação pelo computador](open-wireless-debugging.md#after-restart).

- [Problemas de conexão na depuração sem fio do Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Aparece como emparelhado, mas não conecta

1. Se o emparelhamento ainda estiver registrado, use o IP e a porta de conexão atuais da página “Depuração sem fio”. Para o próprio celular, siga as [etapas de reconexão local](local-connection.md#connection-check); para outro dispositivo, siga as [etapas de reconexão remota](remote-connection.md#already-paired).
2. Se a conexão falhar apenas com a VPN ativada, confira se ela permite acesso à rede local.
3. Se faltar autorização ou o emparelhamento anterior não estiver registrado, emparelhe novamente. Se você acabou de limpar o armazenamento do adb toolbox, exclua primeiro o emparelhamento antigo no celular de destino e emparelhe novamente.

- [Problemas de conexão na depuração sem fio do Android](https://developer.android.com/tools/adb#wireless)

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

## Permissões ADB restritas


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### A opção de depuração está acinzentada ou não pode ser ativada

1. Se o celular estiver usando uma conta de convidado ou outro usuário, volte à conta do proprietário antes de abrir as opções do desenvolvedor.
2. Se o celular for gerenciado pelos pais, pela escola ou pela empresa, peça ao responsável ou administrador para confirmar se a depuração pode ser ativada.

- [Políticas de gerenciamento do Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Configurações de dispositivos Android no Family Link](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### O dispositivo está conectado, mas a operação continua sem permissão

1. Se apenas os aplicativos com ícone de maleta não puderem ser usados, peça ao administrador para confirmar se o perfil de trabalho permite depuração.
2. Se um aplicativo do sistema não puder ser desativado ou desinstalado, procure os botões “Desativar” ou “Desinstalar” em “Configurações → Apps” no celular. Para problemas com arquivos ou capturas, veja [alguns arquivos não podem ser lidos ou a captura fica preta](#adb-files-and-screenshots).
3. Se números funcionarem, mas texto em chinês ou emojis não, volte ao “Modo de entrada de texto (padrão)” no adb toolbox e digite o texto novamente.

- [Políticas de depuração do perfil de trabalho Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Alguns arquivos não podem ser lidos ou a captura fica preta

1. Se o celular acabou de reiniciar, desbloqueie-o uma vez antes de acessar o armazenamento compartilhado. Se o arquivo estiver em outro usuário ou perfil de trabalho, abra o aplicativo original nesse usuário ou perfil e use as opções de compartilhar ou exportar permitidas pelo sistema. Trocar de usuário não concede automaticamente ao ADB acesso aos arquivos dele.
2. No Android 11 ou superior, “Arquivos locais” do adb toolbox não abre a pasta `Android/data` de outros aplicativos. Exporte os arquivos pelo aplicativo original se precisar deles.
3. Se a captura ficar preta, volte à tela inicial do celular e faça outra. Se a tela inicial for capturada normalmente, volte ao aplicativo anterior e procure uma opção de compartilhar ou exportar o conteúdo necessário.

- [Restrições de captura de janelas seguras no Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Restrições de acesso ao armazenamento de outros usuários no Android](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Falha ao instalar ou atualizar um APK

1. Encontre abaixo o código de erro mostrado no adb toolbox. Se o celular pedir confirmação da instalação, confira primeiro o nome do aplicativo e a origem do pacote.

<a id="apk-signature-mismatch"></a>

#### Assinaturas diferentes

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

A assinatura do novo pacote é diferente da do aplicativo instalado. Atualize pela loja original ou peça ao responsável um pacote com a mesma assinatura. Se precisar desinstalar primeiro, faça um backup dos dados do aplicativo.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Versão do sistema incompatível

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK indica que o pacote exige uma versão mais recente do Android. Use uma versão compatível com o sistema atual do celular. DEPRECATED_SDK_VERSION indica que o sistema bloqueou um aplicativo desenvolvido para Android antigo. Baixe uma versão atualizada com o responsável pelo aplicativo.

<a id="apk-missing-split"></a>

#### Pacote incompleto

- `INSTALL_FAILED_MISSING_SPLIT`

O aplicativo usa vários arquivos de instalação e algum está faltando. Instale pela loja original ou peça o pacote completo ao responsável pelo aplicativo.

<a id="apk-version-downgrade"></a>

#### Não é possível instalar uma versão anterior por cima da atual

- `INSTALL_FAILED_VERSION_DOWNGRADE`

O pacote é mais antigo que a versão instalada no celular. Use um pacote da mesma versão ou de uma versão mais recente.

<a id="apk-verification-failed"></a>

#### Falha na verificação da instalação

- `INSTALL_FAILED_VERIFICATION_FAILURE`

O pacote não passou pela verificação do sistema. Leia o aviso no celular e obtenha o pacote na loja original ou com o responsável pelo aplicativo.

<a id="apk-install-confirmation-cancelled"></a>

#### Confirmação da instalação cancelada

- `INSTALL_FAILED_ABORTED: User rejected permissions`

A instalação foi recusada no celular. Desbloqueie e tente instalar novamente. Quando aparecer o aviso, confira o nome do aplicativo e confirme.

- [Regras de atualização de aplicativos Android](https://developer.android.com/google/play/app-updates)
- [Versão mínima do Android para aplicativos](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Restrições à instalação de aplicativos antigos a partir do Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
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

## Interrupções na depuração USB


<a id="usb-authorization-missing"></a>

### A solicitação “Permitir depuração USB” não aparece

1. Desbloqueie o celular e confirme que “Depuração USB” está ativada nas opções do desenvolvedor. Um computador já autorizado pode não gerar outra solicitação. Se a lista do Open Wireless Debugging no computador mostrar “Ready” (Pronto), você pode continuar.
2. Se houver um pendrive, teclado ou outro acessório na porta USB do celular, desconecte-o primeiro. Em celulares gerenciados pela empresa ou escola, se a opção estiver acinzentada, peça ao administrador para conferir se a transferência de dados por USB é permitida.


<a id="usb-locked-charge-only"></a>

### O celular só carrega com a tela bloqueada

1. Desbloqueie o celular e confira se o computador o reconhece.


<a id="usb-mode-disconnect"></a>

### A conexão cai após mudar o modo USB

1. Desbloqueie o celular e restaure o modo USB usado antes da queda.
2. Quando a autorização aparecer, confirme que é o seu computador e toque em “Permitir”. Se não aparecer, veja [a solicitação “Permitir depuração USB” não aparece](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Consulte as [verificações do tutorial de conexão da TV](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Consulte as [verificações do tutorial de conexão pelo computador](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Consulte as [verificações do tutorial de conexão da TV](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Consulte as [verificações do tutorial de conexão pelo computador](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Consulte as [verificações do tutorial de conexão pelo computador](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Consulte as [verificações do tutorial de conexão pelo computador](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Consulte as [verificações do tutorial de conexão pelo computador](open-wireless-debugging.md#chromebook-usb-debugging-port).
