<a id="tutorial-open-wireless-debugging"></a>

# Activer le débogage sans fil depuis un ordinateur (Android 5.0 ou version ultérieure)

Avec Open Wireless Debugging et un câble USB de données, activez le port fixe 5555 sur un téléphone compatible ADB sous Android 5.0 ou version ultérieure, puis connectez-le à adb toolbox.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Télécharger et extraire l'application](#download)
- [Activer le débogage USB sur le téléphone](#prepare-phone)
- [Activer le débogage sans fil depuis l'ordinateur](#run-tool)
- [Connecter le téléphone dans adb toolbox](#connect-in-adb-toolbox)
  - [Connecter votre propre téléphone](#connect-own-phone)
  - [Connecter un autre téléphone](#connect-another-phone)
- [Confirmer la connexion](#connection-check)
- [Problèmes fréquents](#common-problems)
  - [L'application ne s'ouvre pas sur l'ordinateur ou le téléphone n'est pas détecté](#computer-usb-problems)
  - [Le débogage sans fil ne s'active pas](#enable-problems)
  - [Le débogage est activé, mais la connexion échoue ou se coupe](#connection-problems)
  - [Appareils particuliers](#device-debugging-restrictions)

Branchez d'abord le téléphone à l'ordinateur avec un câble USB de données, puis utilisez Open Wireless Debugging pour activer le port ADB `5555`. Vous pourrez ensuite débrancher le câble et connecter le téléphone dans adb toolbox. Il doit fonctionner sous Android 5.0 ou version ultérieure, prendre en charge ADB et permettre l'activation du débogage USB.

1. [Choisissez la version pour votre ordinateur](#download), puis téléchargez et extrayez Open Wireless Debugging.

   [Télécharger la v1.0.6 sur GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Voir le projet sur GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Branchez le téléphone par USB, puis [activez le débogage USB et autorisez l'ordinateur](#prepare-phone).

3. Dans **USB devices**, attendez que l’état **Ready** s’affiche, sélectionnez le téléphone et cliquez sur **Enable wireless debugging**. Débranchez après la confirmation d'activation.

4. Dans adb toolbox, connectez [votre téléphone](#connect-own-phone) ou [un autre téléphone](#connect-another-phone) sur le port `5555`.


adb toolbox nécessite Android 7.0 ou version ultérieure. Pour connecter un téléphone sous Android 5 ou 6, installez adb toolbox sur un autre téléphone et suivez les [étapes de connexion distante](#connect-another-phone).

<a id="preparation-title"></a>

## Avant de commencer

- Préparez un ordinateur et un câble USB permettant le transfert de données.
- Gardez le téléphone déverrouillé et surveillez la demande d’autorisation du débogage USB.

<a id="download"></a>

## Télécharger et extraire l'application

1. Choisissez x64 pour Windows. Sur Mac, choisissez la version Apple Silicon ou Intel selon la puce de votre ordinateur ; sous Linux, choisissez x64 ou ARM64 selon son processeur. Après le téléchargement, décompressez tous les fichiers du ZIP ou de l’archive .tar.xz dans un même dossier.


[Télécharger la v1.0.6 sur GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Voir le projet sur GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Télécharger la v1.0.6 sur le site officiel

- [Télécharger pour Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Pour les ordinateurs x64 sous Windows 10 ou 11. Sous Windows 11 ARM64, essayez le mode de compatibilité x64. · 17.0 MiB

  Après extraction, ouvrez `Open Wireless Debugging.exe`

- [Télécharger pour macOS (Apple Silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Pour les Mac avec puce Apple sous macOS 12 ou version ultérieure. · 13.6 MiB

  Après extraction, ouvrez `Open Wireless Debugging.app`

- [Télécharger pour macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Pour les Mac Intel sous macOS 12 ou version ultérieure. · 14.8 MiB

  Après extraction, ouvrez `Open Wireless Debugging.app`

- [Télécharger pour Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Nécessite un environnement de bureau graphique sous Linux, GTK 3 et l’autorisation d’accéder aux périphériques USB. · 10.5 MiB

  Après extraction, ouvrez `open-wireless-debugging`

- [Télécharger pour Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Nécessite un environnement de bureau graphique sous Linux, GTK 3 et l’autorisation d’accéder aux périphériques USB. · 9.2 MiB

  Après extraction, ouvrez `open-wireless-debugging`

<a id="prepare-phone"></a>

## Activer le débogage USB sur le téléphone

1. Ouvrez **Paramètres → À propos du téléphone** et cherchez **Numéro de build** (Build number), parfois appelé **Numéro de version**. Sur Samsung Galaxy, il se trouve généralement dans **À propos du téléphone → Informations sur le logiciel → Numéro de version**. Sinon, cherchez le numéro de build dans les Paramètres.

   ![Build number (numéro de build) se trouve en bas de la page À propos du téléphone.](../assets/tutorials/t2.webp)

   Build number (numéro de build) se trouve en bas de la page À propos du téléphone.

2. Appuyez sept fois sur le numéro de build. Saisissez le code PIN ou le mot de passe de verrouillage demandé. Quand Android indique que le mode développeur est activé, ou affiche un message similaire, revenez aux Paramètres.

3. Revenez aux **Paramètres** et ouvrez **Options pour les développeurs** (Developer options), généralement sous **Système**. Vous pouvez aussi chercher ce nom directement dans les Paramètres.

   ![Dans les paramètres système, ouvrez Developer options (options pour les développeurs).](../assets/tutorials/t3.webp)

   Dans les paramètres système, ouvrez Developer options (options pour les développeurs).

4. Descendez jusqu'à **Débogage** et activez **Débogage USB** (USB debugging). Si une confirmation apparaît, appuyez sur **OK**.

   ![Le réglage USB debugging (débogage USB) est activé dans les options pour les développeurs.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Le réglage USB debugging (débogage USB) est activé dans les options pour les développeurs.

5. Déverrouillez le téléphone et branchez-le à l'ordinateur avec un câble USB de données. Lancez **Open Wireless Debugging** depuis le dossier extrait.

6. Sur le téléphone, vérifiez **Autoriser le débogage USB ?** et l'empreinte RSA. Si vous reconnaissez l'ordinateur branché, appuyez sur **Autoriser**.

   Un ordinateur déjà autorisé peut se connecter sans nouvelle demande. Si l'application ne trouve pas le téléphone ou demande toujours une autorisation, consultez [les étapes à suivre si l’ordinateur ne détecte pas le téléphone](#computer-usb-problems).


- Si le téléphone n’est toujours pas connecté, [vérifiez l'autorisation USB et l'état de l'appareil](usb-debugging.md#connection-check).
- Si le débogage USB est absent ou grisé, consultez les [instructions propres à la marque ou au système](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Activer le débogage sans fil depuis l'ordinateur

1. Lancez l'application depuis le dossier extrait : `Open Wireless Debugging.exe` sous Windows, `Open Wireless Debugging.app` sous macOS, ou `open-wireless-debugging` sous Linux. Pour les étapes sur le téléphone, consultez [Activer le débogage USB et autoriser l’ordinateur](#prepare-phone).

   ![L'application affiche « Plug in your Android device » (branchez votre appareil Android) jusqu'à la détection de la connexion USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   L'application affiche « Plug in your Android device » (branchez votre appareil Android) jusqu'à la détection de la connexion USB.

2. Trouvez le téléphone dans **USB devices** (appareils USB). Attendez l’état **Ready** (prêt), cochez ce téléphone, puis cliquez sur **Enable wireless debugging** (activer le débogage sans fil). Si plusieurs téléphones sont branchés, cochez uniquement celui sur lequel vous voulez activer le débogage sans fil.

   Si l'état **Ready** n'apparaît pas, consultez [les étapes à suivre si l’ordinateur ne détecte pas le téléphone](#computer-usb-problems).

   ![Cochez le téléphone, puis cliquez sur Enable wireless debugging en bas à droite.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Cochez le téléphone, puis cliquez sur Enable wireless debugging en bas à droite.

3. Pendant **Enabling…** (activation en cours), gardez le câble branché jusqu'à confirmation.

   ![Enabling… indique que le débogage sans fil est en cours d'activation.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling… indique que le débogage sans fil est en cours d'activation.

4. Lorsque le message vert **Wireless debugging is on** apparaît à côté du téléphone, vous pouvez débrancher le câble. Certaines versions affichent **Wireless debugging enabled**.

   Utilisez ensuite adb toolbox pour [connecter votre téléphone](#connect-own-phone) ou [un autre téléphone](#connect-another-phone).

   ![L'adresse IP et le port du téléphone apparaissent sous le message vert.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   L'adresse IP et le port du téléphone apparaissent sous le message vert.


<a id="connect-in-adb-toolbox"></a>

## Connecter le téléphone dans adb toolbox


<a id="connect-own-phone"></a>

### Connecter votre propre téléphone

1. Ouvrez adb toolbox sur le téléphone configuré. Dans **Appareils**, appuyez sur **Ajouter un nouvel appareil**, puis **Connexion locale**.

2. Choisissez **Méthode universelle**, puis **Continuer**. Si le **Guide du débutant** s’affiche, appuyez sur **OK**, puis remontez en haut de la page. Désactivez **Code d'appairage** (Pairing code).

3. Saisissez `127.0.0.1` comme adresse et `5555` comme port, puis **Connecter**. Cette connexion à votre propre téléphone ne nécessite pas le Wi-Fi.


<a id="connect-another-phone"></a>

### Connecter un autre téléphone

1. Connectez les deux téléphones au même réseau Wi-Fi.

2. Relevez l'adresse IP de l'autre téléphone dans l'application de bureau. Si elle est absente, consultez les paramètres Wi-Fi de cet autre téléphone.

3. Ouvrez adb toolbox sur votre téléphone. Dans **Appareils**, appuyez sur **Ajouter un nouvel appareil**, puis **Connexion à distance**.

4. Choisissez **Méthode universelle**, puis **Continuer**. Si le **Guide du débutant** s’affiche, appuyez sur **OK**, puis remontez en haut de la page. Désactivez **Code d'appairage** (Pairing code).

5. Dans **Adresse IP ou domaine** (IP address or domain), saisissez l'adresse relevée. Dans **Numéro de port de connexion** (Connection port), saisissez `5555`, puis appuyez sur **Connecter** (Connect). La capture utilise `192.0.2.10:5555` comme exemple ; saisissez l'adresse IP réelle du téléphone à connecter.

   ![Saisissez l'adresse IP de l'autre téléphone et le port de connexion 5555.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Saisissez l'adresse IP de l'autre téléphone et le port de connexion 5555.


<a id="connection-check"></a>

## Confirmer la connexion

1. Revenez à **Appareils** et vérifiez que le téléphone affiche **Connecté**.

2. Appuyez sur son engrenage et choisissez **Sélectionner cet appareil**. Lorsque le message **Appareil sélectionné** s’affiche, ouvrez Terminal.

3. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de cet appareil. Si son terminal est déjà ouvert, passez à son onglet. Saisissez `pwd` et envoyez la commande. Un chemin de dossier, même simplement `/`, indique que le terminal de cet appareil répond.

   Si la commande ne renvoie rien, consultez [le dépannage des commandes ADB](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Problèmes fréquents


<a id="computer-usb-problems"></a>

### L'application ne s'ouvre pas sur l'ordinateur ou le téléphone n'est pas détecté

#### Votre Mac ne peut pas vérifier le développeur de l'application

1. Essayez d'ouvrir l'application une fois. Ouvrez ensuite **Réglages Système → Confidentialité et sécurité**, cliquez sur **Ouvrir quand même** et confirmez. Si le Mac est géré par une organisation, contactez l'administrateur.

- [Guide Apple pour ouvrir des applications sur Mac](https://support.apple.com/102445)

#### Le téléphone n’apparaît pas dans la liste, ou une autorisation de débogage USB est demandée

1. Déverrouillez le téléphone et vérifiez que le **Débogage USB** est activé. Si une demande **Autoriser le débogage USB ?** apparaît, appuyez sur **Autoriser**.
2. Si le téléphone reste absent, débranchez et rebranchez le câble. Essayez un autre câble de données ou un autre port USB si nécessaire.


#### Windows ne détecte toujours pas le téléphone, ou Linux indique une erreur d'autorisation USB

1. Sous Windows, installez le [pilote USB du fabricant](https://developer.android.com/studio/run/oem-usb). Windows sur ARM nécessite un pilote compatible ARM64.
2. Pour une erreur d'autorisation USB sous Linux, suivez les [instructions Android de configuration USB](https://developer.android.com/studio/run/device#setting-up) afin d'autoriser votre compte à accéder à l'appareil USB.
3. Après installation du pilote ou correction des autorisations, rebranchez le câble USB et rouvrez l'application.


#### La liste s'actualise sans cesse ou le téléphone disparaît

1. Si d'autres outils de débogage de téléphone sont ouverts sur l'ordinateur, fermez-les, puis rouvrez Open Wireless Debugging. Si le téléphone se déconnecte encore à répétition, vérifiez si des mises à jour sont disponibles pour les outils de débogage de l'ordinateur.


<a id="samsung-older-adb-detection"></a>

#### Une ancienne version d'ADB ne détecte pas un téléphone Samsung

1. Si l'outil de débogage inclut ADB, mettez d’abord l’outil à jour, puis réessayez. Si Google Platform-Tools est installé séparément, utilisez la version 36.0.2 ou ultérieure.

- [Notes de version Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Le débogage sans fil ne s'active pas

#### Le bouton d'activation est indisponible

1. Si **Enabling…** apparaît, attendez la fin. Si le bouton reste indisponible, vérifiez qu'un téléphone à l'état **Ready** est sélectionné.


#### L'activation échoue après le clic sur Enable wireless debugging

1. Lisez l'erreur de l'appareil. Si **Unauthorized** apparaît, acceptez la demande de débogage sur le téléphone avec **Autoriser**. Si la connexion s'est coupée, rebranchez le câble USB.
2. Cliquez sur **Retry** (réessayer) à côté de l'appareil. Pour plusieurs échecs, **Retry failed devices** relance tous les appareils concernés.
3. Si le téléphone est sous Android 11 ou version ultérieure et propose le **Débogage sans fil**, vous pouvez aussi [l'associer directement sur le téléphone](local-connection.md).


<a id="connection-problems"></a>

### Le débogage est activé, mais la connexion échoue ou se coupe

#### L'ordinateur confirme la réussite, mais adb toolbox ne se connecte pas

1. Pour votre téléphone, vérifiez l'adresse et le port avec les [étapes de connexion locale](#connect-own-phone). **Code d'appairage** doit être désactivé.
2. Pour un autre téléphone, vérifiez son adresse IP et son port en suivant les [étapes de connexion distante](#connect-another-phone). Utilisez le même Wi-Fi ; un réseau invité peut bloquer les communications entre appareils.


<a id="after-restart"></a>

#### Le téléphone a redémarré ou changé de réseau Wi-Fi

1. Après un redémarrage, il faut généralement rebrancher le téléphone par USB et [réactiver le débogage sans fil](#run-tool) dans l'application de bureau.
2. Si seul le réseau Wi-Fi a changé, connectez les deux téléphones au même réseau et utilisez la nouvelle adresse IP de l'autre téléphone avec le même port. Tant que le port fixe reste actif, l'ordinateur n'est pas nécessaire.


<a id="device-debugging-restrictions"></a>

### Appareils particuliers

<a id="chromebook-144-develop-android-apps-missing"></a>

#### « Développer des applications Android » disparaît après une mise à jour Chromebook

1. Vérifiez les mises à jour dans **Paramètres → À propos de ChromeOS**, puis cherchez **Développer des applications Android** dans les réglages de l’environnement de développement Linux.


<a id="managed-chromebook-adb"></a>

#### ADB est indisponible sur un Chromebook géré

1. Si votre Chromebook est géré par une école ou une entreprise, demandez à l'administrateur si le débogage ADB peut être activé.

- [Restrictions ChromeOS sur le débogage ADB](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Un autre ordinateur ne détecte pas le Chromebook en USB

1. Cherchez votre modèle de Chromebook dans la liste des modèles pris en charge pour vérifier si le débogage USB est possible et quel port utiliser. Si vous devez passer à une connexion réseau, suivez les étapes de débogage réseau de ChromeOS.

- [Liste Chromium des modèles et ports de débogage USB](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Guide ChromeOS du débogage réseau](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### L'ordinateur peut se connecter à Waydroid, mais pas le téléphone

1. Avec le réseau Waydroid par défaut, le téléphone ne peut pas atteindre l'adresse IP affichée. Sur l'ordinateur Linux exécutant Waydroid, suivez les [étapes officielles de connexion](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Guide officiel ADB Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Si vous ne trouvez pas le réglage de débogage ou si l'association par code échoue, consultez les [restrictions de débogage selon l'appareil](device-debugging-restrictions.md) pour votre modèle.
- Si une commande indique des autorisations insuffisantes alors que l’appareil est connecté, consultez [les vérifications en cas de Permission denied](FAQ.md#faq-permission-denied).
