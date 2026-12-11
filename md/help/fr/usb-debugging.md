<a id="tutorial-usb-debugging"></a>

# Activer le débogage USB sur un téléphone Android

Trouvez le numéro de build et les options pour les développeurs sur votre téléphone Android, activez le débogage USB et autorisez l’ordinateur. Le guide comprend les captures d’écran complètes et les étapes à suivre si le téléphone n’est pas autorisé ou n’est pas détecté par l’ordinateur.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Activer les options pour les développeurs](#enable-developer-options)
- [Activer le débogage USB](#turn-on-usb-debugging)
- [Connecter et autoriser l'ordinateur](#authorize-computer)
- [Vérifier la connexion USB](#connection-check)
- [Résoudre les problèmes de débogage USB](#troubleshoot-usb-debugging)

Pour exécuter des commandes ADB depuis un ordinateur, activez le débogage USB sur votre téléphone Android et autorisez cet ordinateur.

<a id="preparation-title"></a>

## Avant de commencer

- Un câble USB permettant le transfert de données.
- Un téléphone Android et un ordinateur de confiance.

<a id="enable-developer-options"></a>

## Activer les options pour les développeurs

1. Ouvrez **Paramètres → À propos du téléphone** et cherchez **Numéro de build** (Build number), parfois appelé **Numéro de version**. Sur Samsung Galaxy, il se trouve généralement dans **À propos du téléphone → Informations sur le logiciel → Numéro de version**. Sinon, cherchez le numéro de build dans les Paramètres.

   ![Build number (numéro de build) se trouve en bas de la page À propos du téléphone.](../assets/tutorials/t2.webp)

   Build number (numéro de build) se trouve en bas de la page À propos du téléphone.

2. Appuyez sept fois sur le numéro de build. Saisissez le code PIN ou le mot de passe de verrouillage demandé. Quand Android indique que le mode développeur est activé, ou affiche un message similaire, revenez aux Paramètres.


- Le [guide Android des options développeur](https://developer.android.com/studio/debug/dev-options) indique l'emplacement du numéro de build sur d'autres appareils.

<a id="turn-on-usb-debugging"></a>

## Activer le débogage USB

1. Revenez aux **Paramètres** et ouvrez **Options pour les développeurs** (Developer options), généralement sous **Système**. Vous pouvez aussi chercher ce nom directement dans les Paramètres.

   ![Dans les paramètres système, ouvrez Developer options (options pour les développeurs).](../assets/tutorials/t3.webp)

   Dans les paramètres système, ouvrez Developer options (options pour les développeurs).

2. Descendez jusqu'à **Débogage** et activez **Débogage USB** (USB debugging). Si une confirmation apparaît, appuyez sur **OK**.

   ![Le réglage USB debugging (débogage USB) est activé dans les options pour les développeurs.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Le réglage USB debugging (débogage USB) est activé dans les options pour les développeurs.


<a id="authorize-computer"></a>

## Connecter et autoriser l'ordinateur

1. Déverrouillez le téléphone et branchez-le à l'ordinateur avec un câble USB de données. Lancez **Open Wireless Debugging** sur l'ordinateur, ou exécutez `adb devices` si ADB est déjà installé.

2. Quand **Autoriser le débogage USB ?** apparaît, vérifiez qu'il s'agit de l'ordinateur branché, puis appuyez sur **Autoriser**. La demande affiche son empreinte RSA.


<a id="connection-check"></a>

## Vérifier la connexion USB

1. Dans Open Wireless Debugging, trouvez le téléphone dans la liste **USB devices** (appareils USB). L'état **Ready** (prêt) confirme la connexion USB. Vous pouvez ensuite [activer le port fixe 5555 depuis l'ordinateur](open-wireless-debugging.md#run-tool).

2. Si Android Platform Tools est installé sur l'ordinateur, exécutez `adb devices`. Si la commande est introuvable, ouvrez un terminal dans le dossier Platform Tools. Utilisez `.\adb.exe devices` dans Windows PowerShell ou `./adb devices` sous macOS ou Linux. Si `device` apparaît à côté du numéro de série du téléphone, la connexion est établie. La [documentation ADB](https://developer.android.com/tools/adb) explique les états de la liste.


<a id="troubleshoot-usb-debugging"></a>

## Résoudre les problèmes de débogage USB


- **Le réglage est absent ou grisé.** Vérifiez l'activation des options développeur, puis [les réglages propres à votre marque ou système](device-debugging-restrictions.md#device-brands).
- **Aucune demande d'autorisation.** Déverrouillez le téléphone, ouvrez l'application de bureau, puis débranchez et rebranchez le câble. Si **Ready** ou `device` est déjà affiché, vous pouvez continuer.
- **ADB affiche `unauthorized`.** Consultez la demande d’autorisation sur le téléphone et appuyez sur **Autoriser**. Si l’appareil reste non autorisé, appuyez sur **Révoquer les autorisations de débogage USB** dans les options pour les développeurs. Cette action efface les autorisations de débogage USB de tous les ordinateurs. Rebranchez le téléphone, puis appuyez à nouveau sur **Autoriser**.
- **L'ordinateur ne détecte pas le téléphone.** Essayez un autre câble USB de données ou un autre port USB directement sur l'ordinateur. Sinon, [vérifiez les pilotes et autorisations USB](open-wireless-debugging.md#computer-usb-problems).
