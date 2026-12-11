<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Restrictions de débogage selon l’appareil

Cherchez les solutions par modèle Android ou message d’erreur : débogage USB ou sans fil absent, appareil associé mais non connecté, déconnexions et autorisations insuffisantes.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Rechercher par modèle](#device-brands)
  - [Choisir une marque](#choose-debugging-brand)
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
  - [Choisir un système](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Problèmes d'association sans fil](#wireless-pairing)
  - [Le débogage sans fil est absent](#wireless-setting-missing)
  - [adb toolbox reste bloqué sur la recherche du service d'association](#pairing-service-search)
  - [Le code d'association est visible, mais la notification est absente](#pairing-notification-missing)
  - [Le code d’association n’est plus valable, ou l’association échoue dès sa saisie](#pairing-code-fails)
- [Rétablir la connexion après une déconnexion](#reconnect-adb)
  - [L'appareil se déconnecte au verrouillage de l'écran ou en arrière-plan](#adb-background-disconnect)
  - [Vous avez changé de Wi-Fi ou redémarré le téléphone](#adb-reconnect-after-network)
  - [L'appareil est associé, mais ne se connecte pas](#adb-paired-no-connection)
- [Autorisations ADB limitées](#adb-permissions)
  - [Le réglage de débogage est grisé ou ne peut pas être activé](#debugging-switch-blocked)
  - [L’appareil est connecté, mais une action échoue faute d’autorisations](#adb-operation-denied)
  - [Certains fichiers sont inaccessibles ou les captures sont noires](#adb-files-and-screenshots)
  - [Un APK ne s'installe pas ou ne se met pas à jour](#adb-apk-installation)
    - [Les signatures diffèrent](#apk-signature-mismatch)
    - [Version d'Android incompatible](#apk-android-version)
    - [Fichiers d’installation incomplets](#apk-missing-split)
    - [Impossible de remplacer la version installée par une version antérieure](#apk-version-downgrade)
    - [Échec de vérification de l'installation](#apk-verification-failed)
    - [Confirmation d’installation annulée](#apk-install-confirmation-cancelled)
- [Le débogage USB ne fonctionne plus](#usb-debugging)
  - [Aucune demande « Autoriser le débogage USB ? »](#usb-authorization-missing)
  - [Le téléphone ne fait que charger lorsqu'il est verrouillé](#usb-locked-charge-only)
  - [La connexion se coupe après un changement de mode USB](#usb-mode-disconnect)

Si vous ne trouvez pas le débogage USB ou sans fil, consultez les [indications pour la marque de votre téléphone ou tablette](#device-brands). Si la connexion échoue, consultez [le dépannage de l'association sans fil](#wireless-pairing). Si les [déconnexions fréquentes](#reconnect-adb) ou les [erreurs d'autorisation](#adb-permissions) surviennent après la connexion, accédez directement aux étapes correspondantes.

<a id="device-brands"></a>

## Rechercher par modèle


<a id="choose-debugging-brand"></a>

### Choisir une marque

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### L'ordinateur ne détecte pas la tablette Fire malgré le débogage USB

Fire OS 7 avec USB réglé sur **Appareil photo (PTP)** ou un autre mode.

1. Ouvrez le volet des notifications, touchez la notification USB et choisissez **Transfert de fichiers**. Si cette notification n’apparaît pas, ouvrez **Paramètres → Options de l'appareil → Options pour les développeurs → Connexion USB à l'ordinateur**.
2. À la demande **Autoriser le débogage USB ?**, vérifiez qu'il s'agit de votre ordinateur avant d'accepter.

- [Guide Amazon de connexion ADB aux tablettes Fire](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### L'ordinateur ne détecte pas le téléphone lorsqu'un accessoire utilise le port latéral

Quand les deux ports USB-C sont utilisés, le port latéral est généralement prioritaire. Le port inférieur peut avoir des fonctions limitées.

1. Débranchez l'accessoire du port USB-C latéral et gardez uniquement le câble de données de l'ordinateur sur le port inférieur.
2. Vérifiez si le téléphone apparaît maintenant dans la liste des appareils de l'ordinateur.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Guide ASUS des deux ports USB-C](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Appuyer sur le numéro de build n'active pas les options développeur

Android 14, système version 2.4.8.

1. Dans la boutique Bigme, ouvrez **Système → Paramètres** et mettez à jour l'application Paramètres.
2. Revenez à **À propos du téléphone**, appuyez à nouveau sur le numéro de build et cherchez les **Options pour les développeurs**.

- Bigme HiBreak Pro

- [Caractéristiques système HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### La recherche du service d’association s'arrête lorsque vous quittez adb toolbox

Android 14, micrologiciel 3.0.6, avec le réglage **Actualisation des applications en arrière-plan** (Background App Refresh) dans les Paramètres.

1. Dans **Paramètres → Actualisation des applications en arrière-plan**, autorisez adb toolbox à fonctionner en arrière-plan. Ouvrez adb toolbox et recommencez l'association.

- Bigme HiBreak Pro Color

- [Caractéristiques système HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Le Wi-Fi se déconnecte à la mise en veille de la liseuse

Android 12.

1. Dans **Paramètres → Alimentation**, augmentez le délai avant la coupure du Wi-Fi en veille. Vous pouvez aussi garder l'écran allumé pendant le débogage.
2. Réveillez la liseuse, vérifiez qu’elle est connectée au Wi-Fi et que le **Débogage sans fil** est activé, puis connectez-vous dans adb toolbox.

- Note Air3 C

- [Réglages BOOX d'alimentation et de veille](https://help.boox.com/653d4/bf180/f6bee)
- [Caractéristiques officielles BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox redémarre lorsque vous revenez des Paramètres

Android 15 sur une version antérieure à FP5.VT2P.C.089.

1. Ouvrez **Paramètres → Système → Mise à jour du système** et installez FP5.VT2P.C.089 ou version ultérieure.
2. Après le redémarrage, recommencez l'association dans adb toolbox.

- Fairphone 5

- [Notes de version Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Connexion impossible au réseau Wi-Fi 6 GHz utilisé pour le débogage sans fil

Fairphone 5 sous Android 15 d'origine, version antérieure à FP5.VT31.C.114. Cette version corrige le problème.

1. Connectez les deux appareils au même réseau de confiance en 2,4 ou 5 GHz et recommencez l'association.
2. Pour utiliser 6 GHz, ouvrez **Paramètres → Système → Mise à jour du système** et installez FP5.VT31.C.114 ou version ultérieure.

- [Correctif Fairphone 5 pour le Wi-Fi 6 GHz](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Le débogage USB est activé, mais le téléphone ne fait que charger

Sous /e/OS 4.2, **Restreindre l'USB** dans **Trust** est réglé pour toujours refuser les connexions USB.

1. Ouvrez **Paramètres → Sécurité et confidentialité → Autres paramètres de sécurité et confidentialité → Trust** et vérifiez **Restreindre l'USB** (Restrict USB).
2. Sur votre téléphone, vous pouvez autoriser temporairement l'USB uniquement lorsqu'il est déverrouillé. Déverrouillez-le et vérifiez sa détection par l'ordinateur. Rétablissez le réglage initial après utilisation.

- Fairphone 5

- [Prise en charge de /e/OS sur Fairphone 5](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Aucune demande d’autorisation du débogage USB après sélection du transfert de fichiers

Android 15.

1. Ouvrez **Options pour les développeurs → Configuration USB par défaut** et choisissez **Aucun transfert de données**.
2. Gardez le téléphone déverrouillé. À la demande **Autoriser le débogage USB ?**, vérifiez qu'il s'agit de votre ordinateur avant d'autoriser la connexion.

- Fairphone 6 (The Fairphone Gen. 6)

- [Versions Android compatibles Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### La notification d'association disparaît après nettoyage de la mémoire

Version « au », sous Android 16.

1. Rouvrez adb toolbox et recommencez l'association.
2. N'ouvrez pas **メモリクリーナー** (nettoyeur de mémoire) avant d'avoir saisi le code d'association.

- arrows We2

- [Manuel arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Le téléphone est en mode Fastboot et ADB ne le détecte pas

1. Avec les touches de volume, sélectionnez **Start**, puis appuyez sur Marche/Arrêt.
2. Après le démarrage d'Android, déverrouillez le téléphone, vérifiez le débogage et reconnectez-vous.

- [Guide Android du mode Fastboot](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### La notification d'association n'apparaît pas avec l'ultra économiseur de batterie

Un Pixel 3 ou un modèle plus récent prenant en charge l’ultra économiseur de batterie.

1. Ouvrez **Paramètres → Batterie → Économiseur de batterie → Ultra économiseur de batterie**.
2. Sélectionnez adb toolbox parmi les applications autorisées à continuer de fonctionner, puis commencez l’association.

- [Réglages de l'ultra économiseur Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Le clavier se ferme dès que vous touchez la notification d'association

Le téléphone utilise Android 14 avec Edge Gestures installé.

1. Suspendez d’abord Edge Gestures, puis développez la notification d’association d’adb toolbox. Appuyez sur le champ de saisie et entrez le code à six chiffres.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### L’association échoue après la saisie du code en Wi-Fi 7

Android 15 avec Wi-Fi 7 utilisant à la fois 5 et 6 GHz.

1. Connectez le téléphone au réseau de confiance 2,4 GHz du routeur. Pour une association depuis un autre appareil, connectez-le au même réseau.
2. Ouvrez une nouvelle fenêtre d’association et utilisez son nouveau code à six chiffres.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Le téléphone est associé, mais ne se connecte pas

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Vérifiez le numéro de build dans **Paramètres → À propos du téléphone**.
2. Si le numéro correspond, installez les mises à jour système disponibles et recommencez l'association.

- [Notes de version Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### La connexion de débogage se coupe après un appui sur le bouton Wi-Fi des paramètres rapides

Sous Android 17 (CP3A.261005.005), le téléphone peut quitter le réseau précédent même si le Wi-Fi reste activé.

1. Appuyez longuement sur le bouton Wi-Fi des paramètres rapides pour ouvrir la liste des réseaux.
2. Reconnectez-vous au Wi-Fi de confiance utilisé pour le débogage. Lorsque l’état **Connecté** s’affiche, relevez à nouveau l'adresse dans **Débogage sans fil**.

- Google Pixel 10a

- [Réglages de connexion Wi-Fi Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Les applications ou fichiers d’origine sont introuvables en mode réparation

Pixel prenant en charge le mode réparation, avec la mise à jour Android 14 de décembre 2023 ou une version ultérieure installée.

1. Après réparation, le propriétaire peut quitter le mode réparation depuis **Paramètres → Système → Mode réparation**, puis confirmer son identité lorsque le téléphone le demande.
2. Après le redémarrage, ouvrez adb toolbox et vérifiez les applications ou fichiers d'origine.

- [Guide du mode réparation Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### Un APK 32 bits ne s'installe pas

Ces deux modèles Pixel n'acceptent que les applications 64 bits depuis leur lancement sous Android 13. Un APK 32 bits peut produire INSTALL_FAILED_NO_MATCHING_ABIS.

1. Demandez à l'éditeur une version 64 bits et installez-la.

- Google Pixel 7
- Google Pixel 7 Pro

- [Compatibilité des applications Android 64 bits](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Un avertissement signale du liquide ou des débris dans le port USB et l’ordinateur ne détecte pas le téléphone

1. Débranchez le câble USB. Si le port est humide, éteignez le téléphone et laissez-le sécher à température ambiante.
2. Rebranchez l'ordinateur lorsque le système indique que le port USB peut être utilisé.

- [Aide Pixel sur les avertissements du port USB](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Les nouvelles connexions USB échouent lorsque le téléphone est verrouillé

Android 16 ou version ultérieure avec **Protection USB** activée dans la protection avancée.

1. Déverrouillez le téléphone, puis connectez-le à votre ordinateur.

- [Modèles Pixel et dates de commercialisation](https://support.google.com/pixelphone/answer/15738422)
- [Versions Android compatibles avec la protection USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Protection USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Aucun numéro de build à sélectionner dans « À propos du téléphone »

Version Android 11 d'origine Hisense.

1. Ouvrez **Paramètres → À propos du téléphone** et appuyez plusieurs fois sur **Version du noyau** pour activer le mode développeur.
2. Revenez aux Paramètres et ouvrez **Options pour les développeurs** pour trouver les réglages de débogage.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Les options développeur sont absentes sur un appareil configuré pour un enfant

Magic UI 4–6 ou MagicOS 7–11, avec le mode enfant de l'équilibre digital activé sur téléphone ou tablette.

1. Ouvrez **Équilibre digital** dans les Paramètres et vérifiez si le mode enfant est activé.
2. Demandez au parent de confirmer si le débogage est autorisé. Si cette protection doit être maintenue, utilisez un autre appareil autorisant le débogage.

- [Restrictions ADB du mode enfant HONOR et versions concernées](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Restrictions HONOR Équilibre digital](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Le débogage sans fil est absent des options développeur

HONOR 50 sous Magic UI 5.0 ou HONOR X30 sous Magic UI 6.1 (Android 12).

1. Vérifiez la version dans **Paramètres → À propos du téléphone**. Sur HONOR 50, cherchez MagicOS 7.0 ou version ultérieure dans **Système et mises à jour → Mise à jour logicielle**.
2. Si le réglage reste absent après mise à jour, [activez le débogage sans fil depuis un ordinateur](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### La première connexion indique « Unauthorized » après association

Android 14 avec une adresse découverte automatiquement.

1. Vérifiez la présence de l'entrée dans **Appareils associés**. Revenez au **Débogage sans fil** et relevez l'adresse IP et le port de connexion actuels.
2. Saisissez manuellement l'adresse et le port dans adb toolbox. Si la première connexion est non autorisée, réessayez avec les mêmes valeurs.
3. Si l'échec persiste, [activez le débogage sans fil depuis un ordinateur](open-wireless-debugging.md) et utilisez un port fixe.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### Le débogage et le Wi-Fi se déconnectent lorsque l’écran s’éteint

Magic UI 4–6 ou MagicOS 7–11 proposant **Rester connecté pendant la veille**.

1. Cherchez **Rester connecté pendant la veille** dans les Paramètres, activez-le et reconnectez-vous dans adb toolbox.

- [Réglages de déconnexion Wi-Fi HONOR et versions concernées](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Accès réseau HONOR pendant la veille](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Android ferme l'application écran éteint ou en arrière-plan

MagicOS proposant **Lancement d'applications**, avec adb toolbox encore géré automatiquement.

1. Cherchez **Lancement d'applications**, trouvez adb toolbox et désactivez **Gérer automatiquement**.
2. Activez **Exécution en arrière-plan**, rouvrez adb toolbox et verrouillez l'écran pour vérifier.

- [Réglages HONOR des applications en arrière-plan](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Le débogage sans fil est indiqué comme activé après le redémarrage, mais la connexion échoue

MagicOS 11 (Android 17).

1. Déverrouillez le téléphone et reconnectez-le au Wi-Fi de confiance utilisé pour le débogage.
2. Dans **Options pour les développeurs → Débogage sans fil**, désactivez puis réactivez le réglage. Revenez dans adb toolbox et reconnectez-vous avec l’adresse et le port actuellement affichés sur cette page.

- HONOR Magic8 Pro (BKQ-N49)

- [Modèles et mises à jour HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Vos données d'origine ne sont plus visibles en mode maintenance

Sur les versions compatibles de Magic UI ou MagicOS, le mode maintenance masque les données personnelles pendant une réparation.

1. Après réparation, le propriétaire peut ouvrir **My HONOR → Services → Plus → Réparation de l'appareil → Mode maintenance**.
2. Sauvegardez d'abord les fichiers créés pendant la réparation que vous souhaitez conserver. Désactivez le mode maintenance, saisissez le code ou le mot de passe de verrouillage, puis reconnectez-vous dans adb toolbox.

- [Quitter le mode maintenance HONOR et versions concernées](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Protection des données personnelles par le mode maintenance HONOR](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### Le câble USB est branché, mais aucune demande d’autorisation du débogage n'apparaît

MagicOS 7.0 avec USB sur **Charge uniquement**.

1. Vérifiez que le **Débogage USB** est activé. Si **Source audio** figure dans **Options pour les développeurs → Sélectionner la configuration USB**, vous pouvez sélectionner temporairement cette option.
2. Quand la demande d'autorisation apparaît, vérifiez qu'il s'agit de votre ordinateur, puis appuyez sur **Autoriser** et consultez la liste des appareils. Après le débogage, vous pouvez rétablir le mode USB précédent.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Le débogage USB se désactive en quittant les options développeur ou après inactivité

1. Dans les **Options pour les développeurs**, activez **Autoriser le débogage ADB en mode charge uniquement**.
2. Réactivez le **Débogage USB** et vérifiez la détection par l'ordinateur.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### Le débogage sans fil est absent des options développeur

Certaines versions EMUI 10–13, EMUI 15.0 et HarmonyOS 2–4, ainsi qu'EMUI 14.2 sur Mate X3.

1. Ouvrez **Paramètres → À propos du téléphone** et relevez le numéro de build complet. Comparez-le aux guides Huawei ci-dessous.
2. Si cette version ne propose pas l'association sans fil, Huawei recommande le débogage USB avec un câble de données et un ordinateur.

- [Versions Huawei sans réglage de débogage sans fil](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Informations Huawei Mate X3 sous EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Les options développeur ou le débogage USB sont indisponibles en mode enfant

Le mode enfant est activé dans l'équilibre digital du téléphone ou de la tablette Huawei.

1. Demandez au parent si le débogage est autorisé sur cet appareil.

- [Dépannage Huawei du réglage de débogage USB](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT n'affiche pas de code d'association Android

adb toolbox ne peut pas se connecter en ADB aux téléphones HarmonyOS NEXT. Ils utilisent HDC pour le débogage.

1. Vérifiez la version du système dans **Paramètres → À propos du téléphone**.
2. Si rien ne se passe lorsque vous appuyez sur **Options pour les développeurs** dans **卓易通 (Zhuoyitong)** et qu’aucun code à six chiffres n’apparaît, utilisez un autre appareil Android prenant en charge ADB.

- [Modèles et versions système](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modèles et versions des produits](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Prise en charge d'ADB et HDC selon le système](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Guide de débogage HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Guide Huawei de compatibilité des applications HarmonyOS](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### La recherche du service d’association s'arrête lorsque vous ouvrez les Paramètres

EMUI 9.0 ou version ultérieure avec **Lancement d'applications** dans le gestionnaire système.

1. Ouvrez **Optimisation → Lancement d'applications** et trouvez adb toolbox.
2. Passez à la gestion manuelle et autorisez l'activité en arrière-plan. Revenez ensuite dans adb toolbox pour effectuer l'association.

- [Réglages Huawei des applications en arrière-plan](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Le téléphone passe aux données mobiles et coupe le débogage lorsque le Wi-Fi est faible

Le téléphone propose **Wi-Fi+** dans les Paramètres.

1. Ouvrez les options supplémentaires dans **Paramètres → Wi-Fi** et cherchez **Wi-Fi+**.
2. Désactivez temporairement **Wi-Fi+** et reconnectez-vous au Wi-Fi de confiance. Si nécessaire, consultez [la reconnexion après changement de Wi-Fi ou redémarrage](#adb-reconnect-after-network).

- [Guide Huawei Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Les options développeur fonctionnent, mais vos applications et fichiers sont absents

Le mode maintenance est actif sur un téléphone ou une tablette Huawei. Certains téléphones sous EMUI 12 à 15 proposent ce réglage.

1. Après réparation, le propriétaire peut ouvrir la notification **Mode maintenance** et choisir **Fermer**. Il peut aussi désactiver ce mode depuis **My HUAWEI → Services → Services rapides → Plus → Mode maintenance**.
2. Sauvegardez avant de quitter ce mode les fichiers créés pendant la réparation que vous souhaitez conserver. Saisissez le code ou le mot de passe de verrouillage lorsque le téléphone le demande, puis reconnectez-vous une fois le mode maintenance fermé.

- [Restrictions Huawei du mode maintenance sur applications et fichiers](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Mode maintenance Huawei et versions EMUI compatibles](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite se connecte, mais l'outil ADB de l'ordinateur ne trouve pas le téléphone

Ce cas concerne HiSuite connecté via HDB, sur un téléphone prenant aussi en charge le débogage USB.

1. Le réglage HDB de HiSuite est distinct du **Débogage USB**. Sur le téléphone, activez le **Débogage USB** dans les **Options pour les développeurs**.
2. Lorsque la demande **Autoriser le débogage USB ?** apparaît, assurez-vous qu'elle concerne votre ordinateur de confiance, puis appuyez sur **Autoriser**.

- [Guide Huawei des connexions HiSuite HDB et ADB](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB ne fonctionne pas en mode charge uniquement

Le téléphone utilise une version EMUI ou HarmonyOS 4.x compatible ADB. Cherchez dans les options développeur l'autorisation ADB en mode charge uniquement.

1. Dans les **Options pour les développeurs**, autorisez le débogage ADB en mode **Charge uniquement**.
2. Vérifiez que le **Débogage USB** est activé.

- [Modèles et versions système](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Débogage ADB en mode charge uniquement](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### À la première installation d’un APK par ADB, le téléphone affiche « Installer via USB »

XOS 16 (Android 16).

1. Lisez la demande **Installer via USB** sur le téléphone cible. Vérifiez qu’il s’agit bien de l’installation que vous venez de lancer.
2. Si la source de l'APK est fiable, confirmez sur le téléphone puis consultez le résultat dans adb toolbox.

- Infinix HOT 60 Pro+ (X6886)

- [Disponibilité de XOS 16 pour Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB est connecté, mais le téléphone refuse l'installation d'APK

Modèle X678B sous Android 14.

1. Vérifiez si l'application est disponible dans la boutique d'applications.
2. Si l’application n’est proposée qu’au format APK, vérifiez que le fichier provient de son éditeur, puis ouvrez-le avec le gestionnaire de fichiers du téléphone sur lequel vous souhaitez l’installer. Si l’installation reste bloquée, lisez attentivement le message, puis demandez à l’éditeur quelle version convient.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### La recherche du service d'association s'arrête à l'ouverture des Paramètres

Si la recherche s’arrête quand vous ouvrez les Paramètres, cherchez **Consommation élevée en arrière-plan** ou la gestion d'énergie en arrière-plan dans les réglages de batterie. Certains appareils sous OriginOS 6 proposent aussi cette option.

1. Ouvrez **Paramètres → Batterie → Consommation élevée en arrière-plan** ou **Gestion de la consommation en arrière-plan**, sélectionnez adb toolbox et autorisez son fonctionnement en arrière-plan. Recommencez ensuite l’association.


<a id="iqoo-usb-simulated-touch"></a>

##### La connexion USB est établie, mais les appuis simulés n’ont aucun effet

Certains téléphones OriginOS ou Funtouch OS proposent un réglage **Simulation d’appuis via USB** dans les **Options pour les développeurs**.

1. Activez **Simulation d’appuis via USB** dans les **Options pour les développeurs**, puis réessayez.
2. Rétablissez le réglage initial après utilisation.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Les options développeur ou le débogage USB sont indisponibles sur un téléphone géré

Avec Kyocera Device Control 6.0, l'administrateur peut désactiver les options développeur ou le débogage USB. Cela peut aussi concerner DuraForce EX sous Android 13–15.

1. Si les **Options pour les développeurs** sont entièrement inaccessibles, demandez à l’administrateur de vérifier **Désactiver les fonctions de débogage (デバッグ機能の無効化)** dans Device Control.
2. Si le réglage du débogage USB ne peut pas être activé, demandez à l’administrateur de vérifier **Désactiver le débogage USB (USB デバッグの無効化)** dans **Restrictions USB**.

- [Appareils et systèmes compatibles Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Règles de débogage Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### L'ordinateur ne détecte pas la tablette lorsque les deux ports USB-C sont utilisés

Si les deux ports USB-C sont occupés, la tablette donne priorité au port latéral 10 Gbit/s.

1. Débranchez l'accessoire de l'autre port USB-C. Gardez uniquement le câble relié à l'ordinateur.
2. Si le câble est sur le port inférieur, branchez-le au port latéral 10 Gbit/s et vérifiez à nouveau la liste des appareils.

- Lenovo Legion Tab (TB320FC)

- [Schéma et priorité des ports USB-C Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Le téléphone Flyme est connecté, mais une action échoue faute d’autorisations

Cherchez **Protection des paiements Flyme** dans les **Options pour les développeurs**.

1. Si elle bloque l'action, notez son état et désactivez-la temporairement. La protection des paiements est suspendue pendant cette désactivation.
2. Reconnectez-vous et réessayez l'action. Rétablissez le réglage initial après utilisation.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Le mode développeur est activé, mais le débogage USB est absent

Android 11, système MAS_EPD305_L81B804_T44_V09.

1. Sur la liseuse, ouvrez **Paramètres → Gestion des applications** et activez le **Débogage USB** à cet endroit.
2. Vérifiez la détection par l'ordinateur. Sinon, consultez [Le débogage USB ne fonctionne plus](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Après l’utilisation du débogage USB et un redémarrage, le débogage sans fil affiche une adresse IP sans port

Ce cas peut survenir sous Android 15 après un redémarrage suivant l'utilisation du débogage USB.

1. Sur le téléphone cible, désactivez puis réactivez **Débogage sans fil** dans les **Options pour les développeurs**.
2. Attendez les deux valeurs sous **Adresse IP et port**, puis reconnectez-vous dans adb toolbox avec le nouveau port.

- motorola edge 40 neo

- [Manuel Motorola Edge 40 Neo Android 15](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### L'application du dossier sécurisé n'affiche pas de notification d'association

Si adb toolbox est installé dans le **Dossier sécurisé** de Moto Secure sous Android 13, 14 ou 16, vérifiez si les notifications y sont masquées.

1. Vous pouvez utiliser une installation d'adb toolbox hors du dossier sécurisé pour l'association.
2. Pour effectuer l’association depuis le dossier, déverrouillez-le et ouvrez **Gestionnaire de notifications** dans son menu. Sur les versions récentes, ouvrez d'abord **Autres paramètres**. Autorisez les notifications puis recommencez.

- [Notifications Moto Secure sous Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Notifications Moto Secure sous Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Notifications Moto Secure sous Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### La notification d'association manque lorsque Moto Unplugged est actif

Sous Android 14 et 16, Moto Unplugged masque les notifications du volet.

1. Arrêtez Moto Unplugged depuis les réglages rapides ou son widget d'accueil.
2. Rouvrez adb toolbox et recommencez l'association. Ouvrez le volet et cherchez la notification.

- [Guide Moto Unplugged Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Guide Moto Unplugged Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### L’économiseur de batterie grise l’icône d’adb toolbox et masque la notification d’association

Android 16, avec **Économiseur de batterie maximal (Maximum battery saver)** activé.

1. Dans les réglages rapides, appuyez longuement sur **Économiseur de batterie**. Passez à **Standard** ou désactivez temporairement l'économiseur.
2. Attendez que l’icône d’adb toolbox retrouve son aspect habituel, puis ouvrez l'application pour l'association.

- [Économiseur de batterie maximal Motorola sous Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### La connexion se coupe uniquement écran éteint

Android 16.

1. Ouvrez **Paramètres → Batterie → Optimisation des applications en veille** et choisissez adb toolbox.
2. Désactivez l’optimisation automatique pour adb toolbox. Réglez **Optimisation de la veille écran éteint (Standby sleep optimization)** sur **Ne pas optimiser**, puis éteignez l’écran pour réessayer.

- moto g35 5G

- [Réglages de veille Moto G35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### La notification d'association ne s'ouvre pas pendant le partage d'écran

Modèle CPH2451 sous OxygenOS 15.0.0.203.

1. Arrêtez le partage d'écran et recommencez l'association. Si la notification manque encore, consultez [Code visible, notification absente](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Le débogage se coupe brièvement au verrouillage ou déverrouillage

Android 16 avec le port fixe 5555.

1. Attendez le retour en ligne du téléphone, puis reprenez votre tâche.
2. S'il reste hors ligne, reconnectez-vous dans adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Autorisations ADB limitées

Sur OnePlus Nord CE5 (OxygenOS 16.0.0), une action est refusée faute d’autorisations malgré la connexion. Sur OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)), l’option **Surveillance des autorisations** peut être absente.

1. Ouvrez les **Options pour les développeurs**, trouvez le réglage décrit ci-dessous et notez son état initial.
2. Si le réglage s’appelle **Surveillance des autorisations**, désactivez-le. S’il s’appelle **Désactiver la surveillance des autorisations** ou **Désactiver l’optimisation système (Disable system optimization)**, activez-le temporairement.
3. Reconnectez-vous dans adb toolbox et réessayez. Rétablissez le réglage initial après utilisation.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Le transfert de fichiers fonctionne, mais l’ordinateur ne détecte pas l’appareil pour le débogage USB

Le téléphone utilise OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) et l'ordinateur Windows 10.

1. Si **Désactiver la surveillance des autorisations** est proposé, activez-le temporairement. Redémarrez le téléphone et sélectionnez le mode USB **Transfert de fichiers**.
2. Vérifiez la liste des appareils. Après une nouvelle autorisation, rétablissez l'état initial de **Désactiver la surveillance des autorisations** et vérifiez la connexion.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Les options développeur disparaissent après optimisation dans le gestionnaire du téléphone

1. Ouvrez **Paramètres → À propos de l'appareil → Version** et appuyez sept fois sur **Numéro de build**.
2. Revenez aux **Options pour les développeurs** et vérifiez que le **Débogage sans fil** est activé.

- [Guide OPPO des options développeur](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Le téléphone est connecté au Wi-Fi, mais seul adb toolbox ne parvient pas à joindre un autre appareil

ColorOS 7 ou version ultérieure avec les réglages réseau par application.

1. Ouvrez **Paramètres → Réseau mobile** ou **Carte SIM et données mobiles**, puis les autorisations réseau des applications dans **Utilisation des données**.
2. Trouvez adb toolbox et autorisez le Wi-Fi. Si l’appareil reste introuvable, consultez [le dépannage de la recherche d'association](#pairing-service-search).

- [Autorisations réseau des applications OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP peut ne plus fonctionner après une déconnexion ou quand l’écran s’éteint

Sur certains téléphones OPPO, le port TCP/IP peut cesser de fonctionner après une déconnexion ou quand l’écran s’éteint. Si vous n’arrivez plus à vous connecter, réactivez TCP/IP.

1. Branchez le téléphone à l’ordinateur avec un câble USB, puis réactivez TCP/IP en suivant le guide [Activer le débogage sans fil depuis un ordinateur](open-wireless-debugging.md).
2. Revenez dans adb toolbox et reconnectez l’appareil.


<a id="oppo-adb-permissions"></a>

##### Autorisations ADB limitées

Si une action échoue faute d’autorisations, cherchez **Surveillance des autorisations** dans les **Options pour les développeurs**.

1. Notez l'état initial. Désactivez **Surveillance des autorisations**, ou activez **Désactiver la surveillance des autorisations** si le réglage porte ce nom.
2. Reconnectez-vous et réessayez l'action. Rétablissez le réglage initial après utilisation.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Les options développeur disparaissent après une analyse de l'application Sécurité

1. Ouvrez **À propos du téléphone** et appuyez plusieurs fois sur la version du système ou de MIUI.
2. Ouvrez **Paramètres supplémentaires → Options pour les développeurs** et vérifiez le **Débogage USB**.
3. Attendez la fin du débogage avant de lancer une nouvelle analyse ou optimisation.

- [Disparition des options développeur après optimisation dans Sécurité](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### L'association échoue dès la saisie du code

Vérifiez d’abord si **Gestion des notifications** de MIUI propose l’option **Paramètres d’affichage des notifications**.

1. Ouvrez **Gestion des notifications → Paramètres d’affichage des notifications** et choisissez **Style natif**.
2. Rouvrez la fenêtre d’association et saisissez le nouveau code à six chiffres dans la notification.
3. Quand une entrée apparaît dans **Débogage sans fil → Appareils associés**, connectez-vous dans adb toolbox.


<a id="poco-adb-permissions"></a>

##### Le téléphone est connecté, mais une action échoue faute d’autorisations

Cherchez **Débogage USB (paramètres de sécurité)** dans les **Options pour les développeurs**.

1. Activez **Débogage USB** et **Débogage USB (paramètres de sécurité)** dans les options développeur.
2. Si le téléphone demande une vérification du compte ou de la SIM, suivez les instructions.
3. Reconnectez-vous et réessayez. Les fichiers privés des autres applications peuvent rester inaccessibles en lecture.


<a id="poco-miui-debugging-account"></a>

##### Le téléphone demande une connexion au compte ou une carte SIM lors de l’activation du débogage

Certains téléphones MIUI ou HyperOS demandent un compte Xiaomi ou une carte SIM à l'activation de **Débogage USB (paramètres de sécurité)** ou **Installer via USB**.

1. Gardez le téléphone connecté à Internet, puis suivez les instructions affichées pour vous connecter à votre compte Xiaomi ou vérifier que le téléphone reconnaît votre carte SIM.
2. Revenez aux **Options pour les développeurs** et essayez de nouveau d’activer le réglage. Si le message indique encore une restriction temporaire, contactez l’assistance Xiaomi.

- [Restrictions Xiaomi liées à la SIM pour l'installation USB](https://privacy.mi.com/security-pad-global/en_US/)

##### Le téléphone est connecté, mais les appuis simulés sur les touches n’ont aucun effet

Android 12 avec **Débogage USB (paramètres de sécurité)** dans les options développeur.

1. Dans les options développeur, activez **Débogage USB** et **Débogage USB (paramètres de sécurité)**.
2. Effectuez les vérifications de compte ou de SIM demandées.
3. Redémarrez le téléphone, reconnectez-vous dans adb toolbox et réessayez la touche.

- POCO F3

- [Guide Android de configuration du débogage](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### La connexion sans fil est établie, mais une action échoue faute d’autorisations

Android 13 (realme UI 4.0) avec **Désactiver la surveillance des autorisations** dans les options développeur.

1. Dans les **Options pour les développeurs**, descendez à **Applications** et activez **Désactiver la surveillance des autorisations** en bas de cette section.
2. Revenez dans adb toolbox et réessayez. Rétablissez le réglage initial après utilisation.

- realme GT 2 Pro

- [Notes realme GT 2 Pro Android 13](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Après une mise à jour, l’USB ne sert plus qu’à charger et aucun choix de mode ne s’affiche

REDMAGICOS10.0.6MR1_EU : le débogage USB est activé, mais l’appareil ne fait que charger.

1. Enregistrez votre travail. Éteignez complètement le téléphone, puis rallumez-le avec le bouton Marche/Arrêt.
2. Si le problème se répète, vérifiez si une mise à jour est disponible dans **Mise à jour du système**.

- REDMAGIC 9S Pro (NX769J)

- [Notes officielles REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### L’appareil est introuvable lorsque l’écran est éteint, puis réapparaît lorsque l’écran se rallume

HyperOS OS4.0.5 (Android 16).

1. Réveillez le téléphone cible et relevez l'adresse IP et le port actuels sur l'écran principal **Débogage sans fil**.
2. Si l'appareil reste associé, saisissez ces valeurs dans adb toolbox pour vous reconnecter.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### L'arrêt programmé interrompt le débogage

Si les déconnexions surviennent toujours à la même heure, vérifiez si un arrêt est programmé.

1. Ouvrez **Paramètres → Batterie → Fonctions supplémentaires → Marche/arrêt programmés** et vérifiez l'heure d'arrêt.
2. Programmez l'arrêt après votre débogage. Si le téléphone est éteint, rallumez-le et déverrouillez-le. Vérifiez le **Débogage sans fil** et reconnectez-vous.

- REDMI Note 13 Pro 5G

- [Dépannage de la marche et de l’arrêt automatiques du REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Le téléphone est connecté, mais les appuis simulés sur les touches n’ont aucun effet

Android 12 avec **Débogage USB (paramètres de sécurité)** dans les options développeur.

1. Dans les options développeur, activez **Débogage USB** et **Débogage USB (paramètres de sécurité)**.
2. Effectuez les vérifications de compte ou de SIM demandées.
3. Redémarrez le téléphone, reconnectez-vous dans adb toolbox et réessayez la touche.

- Redmi K40

- [Guide Android de configuration du débogage](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Le téléphone demande une connexion au compte ou une carte SIM lors de l’activation du débogage

Certains téléphones MIUI ou HyperOS demandent un compte Xiaomi ou une carte SIM à l'activation de **Débogage USB (paramètres de sécurité)** ou **Installer via USB**.

1. Gardez le téléphone connecté à Internet, puis suivez les instructions affichées pour vous connecter à votre compte Xiaomi ou vérifier que le téléphone reconnaît votre carte SIM.
2. Revenez aux **Options pour les développeurs** et essayez de nouveau d’activer le réglage. Si le message indique encore une restriction temporaire, contactez l’assistance Xiaomi.

- [Restrictions Xiaomi liées à la SIM pour l'installation USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Les options développeur ne s'ouvrent pas du tout

Téléphone Samsung géré par une organisation sous Android 11 ou version ultérieure.

1. Demandez à l'administrateur si Knox Guard désactive ADB et le mode développeur.

- [Règles de débogage Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Le blocage automatique empêche le débogage

One UI 6.0 ou version ultérieure. Sur Galaxy S23 Ultra, vérifiez le blocage automatique si les deux réglages de débogage sont grisés.

1. Ouvrez **Paramètres → Sécurité et confidentialité → Blocage automatique** et vérifiez son état.
2. Désactivez temporairement **Blocage automatique**, uniquement sur votre propre appareil et avec un réseau et des appareils de confiance. Revenez aux **Options pour les développeurs** pour activer le débogage nécessaire. Réactivez le blocage automatique après utilisation.
3. Si le débogage fonctionne puis est de nouveau bloqué, vérifiez si **Activer automatiquement** est activé. Sous One UI 8.5 ou version ultérieure, cette option réactive le **Blocage automatique** au bout d’environ 30 minutes.
4. Si l'appareil est géré et que le réglage ne peut pas être modifié, demandez à l'administrateur de vérifier le blocage automatique.

- [Modèles et versions One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Modèles et annonces de mises à jour One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Blocage automatique et restrictions USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Réactivation du blocage automatique Samsung après 30 minutes](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Règles Samsung du blocage automatique pour appareils gérés](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Le téléphone affiche un code, mais la notification n'a pas de champ de saisie

1. Ouvrez **Paramètres → Notifications → Paramètres avancés** et activez **Gestion des catégories de notification pour chaque application**.
2. Ouvrez **Paramètres → Applications → adb toolbox → Notifications → Catégories de notification** et activez **Détection d’appairage sans fil**. Recommencez l’association. Si vous ne recevez toujours pas de notification, consultez [Le code d’association est visible, mais la notification est absente](#pairing-notification-missing).

- [Réglages des catégories de notification Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox ne reçoit pas de notification d’association dans le Dossier sécurisé

adb toolbox est installé dans le **Dossier sécurisé** Samsung.

1. Ouvrez **Dossier sécurisé → Autres options → Paramètres → Notifications → Notifications des applications** et vérifiez qu’adb toolbox est autorisé à afficher des notifications.
2. Si les notifications disparaissent seulement au verrouillage du dossier, déverrouillez-le, ouvrez adb toolbox à l'intérieur et recommencez.

- [Dépannage des notifications du Dossier sécurisé Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Ne pas déranger masque la notification d'association du volet

Dans **Ne pas déranger**, l’option **Tout masquer** ou **Masquer dans le volet des notifications** est sélectionnée.

1. Appuyez longuement sur **Ne pas déranger** dans les réglages rapides, puis ouvrez **Autorisé pendant Ne pas déranger → Notifications des applications**.
2. Ajoutez adb toolbox aux applications autorisées à afficher les notifications, puis recommencez l'association.

- [Réglages Samsung des notifications Ne pas déranger](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox arrête la recherche lorsque vous ouvrez les Paramètres

1. Ouvrez **Paramètres → Batterie → Limites d'utilisation en arrière-plan → Applications en veille profonde**.
2. Si adb toolbox y figure, retirez-le et rouvrez-le pour l'association. Si l’appareil reste introuvable, consultez [le dépannage de la recherche d'association](#pairing-service-search).

- [Réglages Samsung des applications en veille profonde](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Le téléphone redémarre lorsqu'il est inactif et coupe le débogage

Si le téléphone redémarre seul, vérifiez dans **Maintenance de l’appareil** si l’option **Redémarrer si nécessaire** ou **Redémarrage programmé** est activée.

1. Ouvrez **Paramètres → Maintenance de l'appareil → Optimisation automatique → Redémarrage automatique**.
2. Désactivez temporairement **Redémarrer si nécessaire** pendant le débogage ou reportez le redémarrage programmé.
3. Si le téléphone a déjà redémarré, déverrouillez-le, vérifiez le **Débogage sans fil** et reconnectez-vous.

- [Guide Samsung de l’optimisation et du redémarrage automatiques](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Le débogage se coupe après la saisie du code PIN de verrouillage

Android 16 en USB ou sur port Wi-Fi fixe.

1. Déverrouillez le téléphone et attendez l'écran d'accueil avant de vous reconnecter dans adb toolbox.
2. Après le retour en ligne, reprenez votre tâche.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Modèles Galaxy S21 FE et manuel Android 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Vos applications ou fichiers sont absents en mode maintenance

One UI 5 ou version ultérieure.

1. Après réparation, le propriétaire peut ouvrir **Paramètres → Maintenance de l'appareil → Mode maintenance**, choisir de quitter ce mode et de redémarrer, puis confirmer son identité selon les instructions affichées.
2. Après redémarrage, revenez au compte propriétaire et vérifiez les applications et fichiers d'origine dans adb toolbox.

- [Guide Samsung du mode maintenance](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Les fichiers enregistrés dans une application de messagerie clonée sont introuvables dans adb toolbox

Sur Galaxy Note10+ sous Android 11, les fichiers téléchargés via **Dual Messenger** sont stockés séparément.

1. Sur le téléphone, ouvrez **Mes fichiers → Stockage interne → DualApp → DCIM**, puis le dossier de la messagerie.
2. Si Mes fichiers autorise la copie ou le partage, enregistrez les éléments dans un dossier ordinaire comme **Download** du compte propriétaire, puis vérifiez dans adb toolbox.

- Samsung Galaxy Note10+

- [Guide Samsung Dual Messenger](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Les captures échouent dans plusieurs applications sur un Samsung géré par une organisation

Android 8 ou version ultérieure avec Knox Manage et captures désactivées par l'administrateur.

1. Ouvrez plusieurs écrans ordinaires sur le téléphone ou dans le profil professionnel et essayez la fonction de capture d’écran intégrée au téléphone.
2. Si le téléphone indique une restriction administrative, demandez à l'administrateur de vérifier l’autorisation de capture d’écran dans Knox Manage.

- [Autorisation de capture d’écran dans Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Le débogage se coupe au branchement d’un ordinateur ou au changement de mode USB

Sur Galaxy S20 (One UI 5.1, Android 13), cela peut arriver au branchement à un ordinateur. Sur Galaxy S23 (One UI 9, Android 17), cela peut arriver au passage en **Transfert de fichiers**.

1. Attendez le retour du téléphone dans la liste des appareils.
2. Reconnectez-vous avant de reprendre votre tâche.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Informations Samsung sur One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX s’interrompt quand le téléphone placé sur sa DeX Station est branché à un ordinateur pour le débogage

DeX fonctionne sur le téléphone via une station d’accueil DeX Station.

1. Pour conserver DeX, connectez le téléphone et l'appareil de débogage au même réseau de confiance.
2. Si le téléphone prend en charge le débogage sans fil, continuez en Wi-Fi.

- [Guide de débogage Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Après une heure de verrouillage, le téléphone branché à l’ordinateur ne fait que charger

One UI 7 avec **Bloquer les connexions USB lorsque l'appareil est verrouillé**. Ce réglage limite les nouvelles connexions USB après une heure de verrouillage.

1. Si Android demande de déverrouiller et rebrancher, déverrouillez d'abord le téléphone.
2. Rebranchez l'ordinateur et vérifiez le débogage USB.

- [Restrictions USB de One UI 7 pendant le verrouillage](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Le service d’association est introuvable en mode économie d’énergie

Le réglage d'économie d'énergie **長エネスイッチ** est activé.

1. Désactivez temporairement **長エネスイッチ** et restez sur le même Wi-Fi.
2. Revenez à adb toolbox et recommencez l'association.

- AQUOS sense8

- [Réglages d'économie d'énergie AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Le téléphone s’éteint automatiquement quelque temps après son retrait du socle de charge

Android 14, avec le réglage **Économie d’énergie USB** configuré pour éteindre le téléphone après débranchement de l’alimentation externe.

1. Allumez et déverrouillez le téléphone. Ouvrez **Paramètres → Batterie** et cherchez **Économie d’énergie USB (USB Power Saving)**.
2. Vérifiez le réglage d’arrêt automatique (**Automatic power OFF**) après la coupure de l’alimentation. Si vous avez défini ce réglage, augmentez le délai ou désactivez-le, puis reconnectez-vous dans adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Guide Sonim XP Pro sur l’économie d’énergie USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Guide Sonim XP Pro Thermal sur l’économie d’énergie USB](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Avec STAMINA activé, le service d’association est introuvable quand vous ouvrez les Paramètres

Vérifiez d’abord que STAMINA est activé et que le système permet de gérer la consommation d’énergie en arrière-plan par application.

1. Ouvrez **Paramètres → Applications → adb toolbox → Utilisation de la batterie**.
2. Activez **Autoriser l'utilisation en arrière-plan**, choisissez **Sans restriction**, puis revenez à adb toolbox pour l'association.

- [Réglages Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Réglages Sony de batterie par application](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Le téléphone demande quel mode USB utiliser

1. Conservez le mode actuel et fermez la boîte de dialogue.
2. Si la demande **Autoriser le débogage USB ?** s’affiche aussi, vérifiez qu’elle concerne votre propre ordinateur avant d’accepter.
3. Vérifiez si le téléphone figure toujours dans la liste de l'ordinateur.

- [Guide de connexion USB Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Aucun numéro de build et la touche de validation n'active pas les options développeur

Android 11 avec **SVN** dans **Informations sur le logiciel**.

1. Ouvrez **Paramètres → À propos du téléphone → Informations sur le logiciel** et sélectionnez **SVN**.
2. Appuyez plusieurs fois sur la touche contextuelle gauche sous l'écran jusqu'à l'activation du mode développeur. Revenez aux Paramètres et cherchez les **Options pour les développeurs**.

- TCL FLIP Go (4058W)

- [Modèles et assistance officiels TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### La recherche du service d’association s'arrête lorsque l'écran s'éteint

Jelly 2 (Android 11) ou Jelly Star (Android 13). Si vous avez déjà modifié l’optimisation de la batterie, mais que la recherche s’arrête toujours lorsque l’écran s’éteint, vérifiez les deux réglages ci-dessous.

1. Dans **Paramètres → DuraSpeed**, autorisez adb toolbox à fonctionner en arrière-plan.
2. Dans **Paramètres → Assistance intelligente → App blocker**, vérifiez qu’adb toolbox n’est pas bloqué, puis recommencez l’association.

- [Guide Android 11 des applications en arrière-plan](https://www.unihertz.com/products/jelly-2)
- [Guide Android 13 des applications en arrière-plan](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### La recherche s’arrête lorsque vous ouvrez les Paramètres ou que l’écran s’éteint

OriginOS, avec **Gestion de la consommation en arrière-plan** dans les paramètres de batterie.

1. Si seule la recherche d’adb toolbox s’interrompt, ouvrez **Paramètres → Batterie → Gestion de la consommation en arrière-plan**, sélectionnez adb toolbox et activez **Autoriser une consommation élevée en arrière-plan**.
2. Si le **Mode veille** coupe aussi le Wi-Fi, désactivez-le temporairement dans **Paramètres → Batterie**. Reconnectez le Wi-Fi puis adb toolbox.

- [Réglages vivo d'énergie et de réseau en arrière-plan](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Déconnexions Wi-Fi vivo en mode veille](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Le débogage se coupe au passage aux données mobiles

OriginOS avec **Changement automatique du réseau de données** activé dans l'**Assistant réseau**.

1. Ouvrez **Paramètres → WLAN → Assistant réseau** et désactivez temporairement **Changement automatique du réseau de données**. Rejoignez le Wi-Fi initial puis reconnectez-vous dans adb toolbox.

- [Dépannage vivo du changement automatique de réseau](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Les captures de l'écran de mot de passe sont noires

OriginOS 4 (Android 14), avec la saisie sécurisée ou une protection contre les captures d’écran et l’enregistrement d’écran activée.

1. Saisissez le mot de passe sur le téléphone. Faites la capture après avoir quitté cet écran.

- vivo S18

- [Caractéristiques système vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### La connexion USB est établie, mais les appuis simulés n’ont aucun effet

Certains téléphones OriginOS ou Funtouch OS proposent un réglage **Simulation d’appuis via USB** dans les **Options pour les développeurs**.

1. Activez **Simulation d’appuis via USB** dans les **Options pour les développeurs**, puis réessayez.
2. Rétablissez le réglage initial après utilisation.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Les options développeur disparaissent après une analyse de l'application Sécurité

1. Ouvrez **À propos du téléphone** et appuyez plusieurs fois sur la version du système ou de MIUI.
2. Ouvrez **Paramètres supplémentaires → Options pour les développeurs** et vérifiez le **Débogage USB**.
3. Attendez la fin du débogage avant de lancer une nouvelle analyse ou optimisation.

- [Modèles et versions système](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Fonctions de l'application Sécurité Xiaomi](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Les options développeur sont masquées après optimisation](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Trouver les options développeur](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### L'association échoue dès la saisie du code

Vérifiez d’abord si **Gestion des notifications** de MIUI propose l’option **Paramètres d’affichage des notifications**.

1. Ouvrez **Gestion des notifications → Paramètres d’affichage des notifications** et choisissez **Style natif**.
2. Rouvrez la fenêtre d’association et saisissez le nouveau code à six chiffres dans la notification.
3. Quand une entrée apparaît dans **Débogage sans fil → Appareils associés**, connectez-vous dans adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Le débogage se coupe lorsque le téléphone change de réseau

Si le téléphone change de réseau au moment de la coupure, cherchez le réglage **Changement de réseau**.

1. Ouvrez **Paramètres → Wi-Fi → Accélération réseau** et cherchez **Changement de réseau**.
2. Désactivez-le temporairement et reconnectez-vous au Wi-Fi de confiance utilisé pour le débogage. Si la connexion de débogage échoue encore, consultez [la reconnexion après changement de Wi-Fi ou redémarrage](#adb-reconnect-after-network).

- [Guide Xiaomi du changement de réseau](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Le téléphone est connecté, mais les appuis simulés sur les touches n’ont aucun effet

Android 12 avec **Débogage USB (paramètres de sécurité)** dans les options développeur.

1. Dans les options développeur, activez **Débogage USB** et **Débogage USB (paramètres de sécurité)**.
2. Effectuez les vérifications de compte ou de SIM demandées.
3. Redémarrez le téléphone, reconnectez-vous dans adb toolbox et réessayez la touche.

- Mi 11X

- [Guide Android de configuration du débogage](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Le téléphone est connecté, mais une action échoue faute d’autorisations

Cherchez **Débogage USB (paramètres de sécurité)** dans les **Options pour les développeurs**.

1. Activez **Débogage USB** et **Débogage USB (paramètres de sécurité)** dans les options développeur.
2. Si le téléphone demande une vérification du compte ou de la SIM, suivez les instructions.
3. Reconnectez-vous et réessayez. Les fichiers privés des autres applications peuvent rester inaccessibles en lecture.
4. Si les touches simulées ne fonctionnent toujours pas, redémarrez le téléphone, reconnectez-vous et réessayez.


<a id="miui-debugging-sim-account"></a>

##### Le téléphone demande une connexion au compte ou une carte SIM lors de l’activation du débogage

Certains téléphones MIUI ou HyperOS demandent un compte Xiaomi ou une carte SIM à l'activation de **Débogage USB (paramètres de sécurité)** ou **Installer via USB**.

1. Gardez le téléphone connecté à Internet, puis suivez les instructions affichées pour vous connecter à votre compte Xiaomi ou vérifier que le téléphone reconnaît votre carte SIM.
2. Revenez aux **Options pour les développeurs** et essayez de nouveau d’activer le réglage. Si le message indique encore une restriction temporaire, contactez l’assistance Xiaomi.

- [Restrictions Xiaomi liées à la SIM pour l'installation USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### L'ouverture d'une application clonée lance l'application d'origine

MIUI ou HyperOS avec **Applications clonées** activé.

1. Sur l'écran d'accueil, touchez l'icône portant le badge des applications clonées.
2. Vérifiez le compte connecté dans cette seconde copie avant de continuer.

- [Guide Xiaomi des applications clonées](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Lancer une application Android pour un utilisateur donné](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB est connecté, mais l’installation d’un APK par USB est bloquée

MIUI avec le réglage distinct **Installer via USB** dans les options développeur et l'erreur INSTALL_FAILED_USER_RESTRICTED.

1. Vérifiez d’abord que l’APK provient d’une source de confiance. Déverrouillez le téléphone et cherchez une demande d'installation en attente.
2. Si **Installer via USB** est désactivé, activez-le et réessayez. Vous pouvez aussi utiliser la boutique d'origine.
3. Si l’activation de **Installer via USB** demande de vous connecter à un compte ou indique que la carte SIM doit être reconnue, consultez [Le téléphone demande une connexion au compte ou une carte SIM](#miui-debugging-sim-account).

- [Restrictions Xiaomi sur l'installation USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Choisir un système

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Le pare-feu bloque la connexion sans fil

Si vous avez limité l’accès d’adb toolbox au Wi-Fi ou au réseau en arrière-plan dans **Pare-feu (Firewall)**, vérifiez ce réglage.

1. Ouvrez le pare-feu CalyxOS, autorisez adb toolbox sur le réseau actuel et recommencez l'association.

- [Autoriser une application à accéder au réseau dans le pare-feu CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Le débogage USB ne démarre pas lorsque le téléphone est verrouillé

Avec les réglages USB par défaut, le verrouillage limite les nouveaux appareils USB. Si votre Fairphone 5 accepte encore de nouveaux appareils USB lorsqu’il est verrouillé, vous pouvez passer à CalyxOS 6.4.1 ou version ultérieure.

1. Déverrouillez d’abord le téléphone, puis rebranchez votre propre ordinateur.
2. Si le téléphone ne fait que charger même après le déverrouillage, ouvrez **Paramètres → Sécurité et confidentialité → Restreindre l’USB** et vérifiez si **Toujours refuser** est sélectionné. Si les connexions USB sont autorisées mais qu’aucune demande d’autorisation du débogage ne s’affiche, consultez [Aucune demande d’autorisation USB](#usb-authorization-missing).

- [Restrictions USB CalyxOS par défaut](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Restrictions USB Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Le bouton Débogage sans fil a disparu des paramètres rapides

Ce bouton peut disparaître après la mise à niveau vers Android 17.

1. Ouvrez **Paramètres → Système → Options pour les développeurs** et activez le **Débogage sans fil**.

- [Réglages Android du débogage sans fil](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### adb toolbox ne trouve plus l'appareil après désactivation de l'autorisation Réseau

Sans l'autorisation **Réseau**, adb toolbox ne peut pas se connecter à votre propre téléphone, même via une adresse locale.

1. Dans les paramètres Android, ouvrez **Informations sur l'application** pour adb toolbox, activez **Réseau** et recommencez l'association. Si l’appareil reste introuvable, consultez [le dépannage de la recherche d'association](#pairing-service-search).

- [Autorisation Réseau GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### L'USB ne fait que charger même après déverrouillage

Vérifiez si **Port USB-C** est réglé sur **Charge uniquement**.

1. Ouvrez **Paramètres → Sécurité → Protection contre les exploits → Port USB-C** et vérifiez le mode.
2. Pour le débogage USB, choisissez le mode par défaut **Charge uniquement lorsque verrouillé**. Déverrouillez avant de brancher votre ordinateur. Si aucune demande d’autorisation ne s’affiche, consultez [Aucune demande d'autorisation USB](#usb-authorization-missing).

- [Réglages du port USB-C GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## Problèmes d'association sans fil


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Le débogage sans fil est absent

1. Sur téléphone, l'association par code nécessite Android 11 ou version ultérieure. Vérifiez la version dans **Paramètres → À propos du téléphone**, puis cherchez **Débogage sans fil** dans les **Options pour les développeurs**.
2. Si le téléphone sert uniquement de point d'accès ou n’est connecté que par Ethernet, connectez-le d'abord à un Wi-Fi de confiance. Si le réglage est visible mais indisponible, consultez [Le réglage de débogage est grisé](#debugging-switch-blocked).
3. Si ce réglage est absent, vous pouvez [activer le débogage sans fil depuis un ordinateur](open-wireless-debugging.md).

- [Guide Android du débogage sans fil](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### adb toolbox reste bloqué sur la recherche du service d'association

1. Sur l'appareil cible, ouvrez **Associer l'appareil avec un code d'association** et gardez la fenêtre ouverte. Sur le téléphone exécutant adb toolbox, autorisez son fonctionnement en arrière-plan dans les Paramètres. Sous Android 17 ou version ultérieure, acceptez l'accès au réseau local avec **Autoriser**. Si vous l'avez refusé auparavant, activez-le dans les **Autorisations** de l'application.
2. Pour un autre appareil, utilisez le même Wi-Fi de confiance. Changez de réseau si le réseau invité empêche les appareils de communiquer.
3. Si adb toolbox apparaît déjà sous **Appareils associés**, consultez [L’appareil est associé, mais ne se connecte pas](#adb-paired-no-connection).

- [Guide Android du débogage sans fil](https://developer.android.com/tools/adb#wireless)
- [Autorisations Android d'accès au réseau local](https://developer.android.com/privacy-and-security/local-network-permission)
- [Guide d'isolation des clients du routeur](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Le code d'association est visible, mais la notification est absente

1. Déverrouillez le téléphone et ouvrez le volet des notifications pour chercher adb toolbox. Avec l'**Atténuation des notifications**, la notification peut n'apparaître que dans le volet.
2. Sous Android 13 ou version ultérieure, ouvrez **Paramètres → Applications → adb toolbox → Notifications**, autorisez-les puis recommencez l'association.
3. Si vous venez d'arrêter adb toolbox, rouvrez-le. S'il est dans l'Espace privé ou un profil professionnel, déverrouillez l’espace ou réactivez le profil, puis ouvrez l’application. Si le partage d'écran masque la notification, arrêtez le partage puis recommencez.

- [Autorisations de notification Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Partage d'écran Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Le code d’association n’est plus valable, ou l’association échoue dès sa saisie

1. Revenez à **Débogage sans fil** et rouvrez la fenêtre d’association.
2. Gardez la fenêtre ouverte. Pour votre téléphone, saisissez le nouveau code à six chiffres dans la notification. Si elle manque, consultez [Code visible, notification absente](#pairing-notification-missing). Pour un autre appareil, mettez à jour le code et le port d'association dans le formulaire adb toolbox.
3. Si la fenêtre se ferme quand vous quittez les Paramètres, rouvrez-la et suivez les étapes de [votre téléphone](local-connection.md#section-2) ou d'[un autre appareil](remote-connection.md#section-2).

- [Instructions Android d'association sans fil](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Rétablir la connexion après une déconnexion


<a id="adb-background-disconnect"></a>

### L'appareil se déconnecte au verrouillage de l'écran ou en arrière-plan

1. Déverrouillez le téléphone, vérifiez qu’il est connecté au Wi-Fi et que le **Débogage sans fil** est activé, puis reconnectez-vous.
2. Si la déconnexion survient dès que vous quittez adb toolbox, autorisez son fonctionnement en arrière-plan dans ses paramètres de batterie.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Vous avez changé de Wi-Fi ou redémarré le téléphone

1. Pour le débogage sans fil intégré à Android, déverrouillez l'appareil et connectez-le au Wi-Fi. Ouvrez **Débogage sans fil** et utilisez l'adresse IP et le port actuellement affichés.
2. Pour un autre appareil sur port fixe 5555, vérifiez sa nouvelle adresse IP après un changement de Wi-Fi. Après un redémarrage, il faut généralement réactiver le port. Si vous avez activé ce port par une association depuis la notification, consultez [la reconnexion de votre téléphone](local-connection.md#tcpip-reconnect). Si vous l’avez activé depuis un ordinateur, suivez les [étapes correspondantes](open-wireless-debugging.md#after-restart).

- [Dépannage du débogage sans fil Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### L'appareil est associé, mais ne se connecte pas

1. Si adb toolbox figure encore sous **Appareils associés**, utilisez l'adresse IP et le port actuels du **Débogage sans fil**. Consultez la [reconnexion de votre téléphone](local-connection.md#connection-check) ou d'[un autre appareil](remote-connection.md#already-paired).
2. Si l'échec survient uniquement avec un VPN actif, vérifiez si celui-ci autorise l'accès au réseau local.
3. Refaites l’association si l’appareil est indiqué comme non autorisé ou si l’ancienne association est introuvable. Si vous avez effacé les données d'adb toolbox, oubliez l'ancienne association sur le téléphone cible avant de recommencer.

- [Dépannage du débogage sans fil Android](https://developer.android.com/tools/adb#wireless)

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

## Autorisations ADB limitées


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Le réglage de débogage est grisé ou ne peut pas être activé

1. Si vous utilisez le compte invité ou celui d’un autre utilisateur, revenez au compte du propriétaire avant d’ouvrir les **Options pour les développeurs**.
2. Si un parent, une école ou une entreprise gère l'appareil, demandez au responsable si le débogage est autorisé.

- [Restrictions Android de gestion des appareils](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Réglages Family Link pour appareils Android](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### L’appareil est connecté, mais une action échoue faute d’autorisations

1. Si seules les applications portant une icône en forme de mallette sont concernées, demandez à l'administrateur si le profil professionnel autorise le débogage.
2. Si vous ne pouvez pas désactiver ou désinstaller une application système, cherchez **Désactiver** ou **Désinstaller** dans **Paramètres → Applications** sur le téléphone. Pour les fichiers et captures, consultez [Fichiers inaccessibles ou captures noires](#adb-files-and-screenshots).
3. Si les chiffres fonctionnent mais pas les caractères chinois ou emoji, revenez au **Mode de saisie de texte (par défaut)** dans adb toolbox et réessayez.

- [Restrictions de débogage des profils professionnels Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Certains fichiers sont inaccessibles ou les captures sont noires

1. Après un redémarrage, déverrouillez le téléphone une fois avant d’accéder au stockage partagé. Si les fichiers appartiennent à un autre utilisateur ou à un profil professionnel, ouvrez l’application d’origine dans le compte ou le profil concerné, puis utilisez les fonctions de partage ou d’exportation autorisées par le système. Changer d’utilisateur ne donne pas automatiquement à ADB accès aux fichiers de cet utilisateur.
2. À partir d'Android 11, la page **Fichiers locaux** d'adb toolbox ne peut pas ouvrir le dossier `Android/data` d'une autre application. Exportez les fichiers depuis celle-ci si nécessaire.
3. Si une capture est noire, revenez à l’écran d’accueil du téléphone et faites une nouvelle capture. Si celle-ci fonctionne, retournez dans l’application concernée et vérifiez si vous pouvez partager ou exporter le contenu souhaité.

- [Restrictions Android des captures de fenêtres sécurisées](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Restrictions Android d’accès au stockage des autres utilisateurs](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Un APK ne s'installe pas ou ne se met pas à jour

1. Cherchez ci-dessous le code d'erreur affiché dans adb toolbox. Si le téléphone demande d'installer l'application, vérifiez son nom et la provenance de l'APK avant de confirmer.

<a id="apk-signature-mismatch"></a>

#### Les signatures diffèrent

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

La signature de l'APK diffère de celle de l'application installée. Mettez à jour depuis la boutique d'origine ou demandez un APK de même signature à l'éditeur. Si une désinstallation est nécessaire, sauvegardez d'abord les données.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Version d'Android incompatible

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK signifie que le fichier d’installation exige une version plus récente d’Android. Choisissez une version de l’application compatible avec le système actuel du téléphone. DEPRECATED_SDK_VERSION signifie que le système bloque une application conçue pour une ancienne version d’Android. Téléchargez une version récente auprès de l’éditeur.

<a id="apk-missing-split"></a>

#### Fichiers d’installation incomplets

- `INSTALL_FAILED_MISSING_SPLIT`

Cette application se compose de plusieurs fichiers d’installation et certains manquent. Installez-la depuis la boutique d’origine ou demandez l’ensemble des fichiers à l’éditeur.

<a id="apk-version-downgrade"></a>

#### Impossible de remplacer la version installée par une version antérieure

- `INSTALL_FAILED_VERSION_DOWNGRADE`

L'APK est plus ancien que la version installée. Obtenez la même version ou une plus récente.

<a id="apk-verification-failed"></a>

#### Échec de vérification de l'installation

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Le fichier d’installation n’a pas passé la vérification du système. Lisez d’abord le message sur le téléphone, puis obtenez le fichier auprès de la boutique d’origine ou de l’éditeur.

<a id="apk-install-confirmation-cancelled"></a>

#### Confirmation d’installation annulée

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Le téléphone a refusé la demande d'installation. Déverrouillez-le et réessayez. Vérifiez le nom de l'application avant de confirmer.

- [Règles Android de mise à jour des applications](https://developer.android.com/google/play/app-updates)
- [Version minimale d'Android d'une application](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Restrictions sur l’installation d’anciennes applications à partir d’Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Exigences des APK fractionnés Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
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

## Le débogage USB ne fonctionne plus


<a id="usb-authorization-missing"></a>

### Aucune demande « Autoriser le débogage USB ? »

1. Déverrouillez le téléphone et vérifiez que **Débogage USB** est activé dans les **Options pour les développeurs**. Un ordinateur déjà autorisé ne déclenche pas forcément une nouvelle demande. Si Open Wireless Debugging affiche **Ready** (prêt), poursuivez.
2. Débranchez les accessoires USB du téléphone, par exemple une clé ou un clavier. Si une organisation gère le téléphone et que le réglage est grisé, demandez à l'administrateur si le transfert USB est autorisé.


<a id="usb-locked-charge-only"></a>

### Le téléphone ne fait que charger lorsqu'il est verrouillé

1. Déverrouillez le téléphone et vérifiez si l'ordinateur le détecte.


<a id="usb-mode-disconnect"></a>

### La connexion se coupe après un changement de mode USB

1. Déverrouillez le téléphone et rétablissez le mode USB utilisé avant la coupure.
2. Quand la demande d'autorisation apparaît, vérifiez qu'elle concerne votre ordinateur puis appuyez sur **Autoriser**. Sinon, consultez [Aucune demande d'autorisation USB](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Consultez les [étapes de dépannage du téléviseur](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Consultez les [étapes de dépannage sur ordinateur](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Consultez les [étapes de dépannage du téléviseur](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Consultez les [étapes de dépannage sur ordinateur](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Consultez les [étapes de dépannage sur ordinateur](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Consultez les [étapes de dépannage sur ordinateur](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Consultez les [étapes de dépannage sur ordinateur](open-wireless-debugging.md#chromebook-usb-debugging-port).
