<a id="tutorial-android-tv"></a>

# Connecter un téléviseur Android TV

Activez le débogage ADB par réseau sur un téléviseur Android TV ou un boîtier TV compatible. Saisissez son code d’association ou son adresse et son port, puis contrôlez-le depuis votre téléphone.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Activer le débogage sur le téléviseur](#section-1)
- [Associer un téléviseur qui affiche un code](#section-2)
- [Si le téléviseur ne fournit qu'une adresse IP et un port](#section-3)
- [Confirmer la connexion](#connection-check)

Ce guide concerne les Android TV et les boîtiers TV compatibles avec le débogage ADB par réseau. Si le téléviseur affiche un code, commencez par l'associer depuis votre téléphone. Si le fabricant permet une connexion directe, saisissez son adresse et son port dans adb toolbox. Après la connexion, sélectionnez le téléviseur, ouvrez **Télécommande TV** et essayez de déplacer la sélection à l'écran.

<a id="preparation-title"></a>

## Avant de commencer

- Connectez le téléphone et le téléviseur au même Wi-Fi. Gardez la télécommande à portée de main.
- L'association standard à six chiffres sur Android TV nécessite Android 13 ou version ultérieure. Si **Associer l'appareil avec un code d'association** est proposé, suivez les [étapes d'association TV](#section-2). Consultez le [guide Android du débogage sans fil](https://developer.android.com/tools/adb#wireless).
- Si le débogage réseau est déjà activé sur le téléviseur et que la connexion ne nécessite qu’une adresse IP et un port, suivez [Connexion par adresse et port](#section-3).
- Si le téléviseur propose uniquement **Débogage USB**, vérifiez auprès du fabricant si ce modèle prend en charge le débogage réseau.
- Après connexion, vous pouvez [vérifier la réponse du téléviseur dans le terminal](#connection-check).
- Si votre TCL indique une adresse et un port indisponibles après redémarrage, consultez [la reconnexion TCL](#tcl-google-tv-debug-port-unavailable).
- Si Fire TV affiche le port 5555 mais ne se connecte pas, [vérifiez s'il utilise Fire OS ou Vega OS](#fire-tv-vega-os).

Les écrans de réglages peuvent varier selon la version du système. Pour l'adresse IP, les ports et le code d'association, utilisez les informations affichées sur l'appareil à connecter.

<a id="section-1"></a>

## Activer le débogage sur le téléviseur

1. Avec la télécommande, ouvrez les paramètres du téléviseur, puis **Device Preferences** (préférences relatives à l'appareil) et **About** (à propos).

   ![Ouvrez About (à propos) pour accéder aux informations de version.](../assets/tutorials/t101.webp)

   Ouvrez About (à propos) pour accéder aux informations de version.

2. Sélectionnez **Numéro de build** et appuyez plusieurs fois sur le bouton de validation jusqu'à l'activation des options développeur.

   ![Sélectionnez Android TV OS build (numéro de build) et appuyez plusieurs fois sur le bouton de validation de la télécommande.](../assets/tutorials/t102.webp)

   Sélectionnez Android TV OS build (numéro de build) et appuyez plusieurs fois sur le bouton de validation de la télécommande.

3. Revenez à **Préférences relatives à l'appareil** et ouvrez **Options pour les développeurs**.

   ![Ouvrez Developer options (options pour les développeurs).](../assets/tutorials/t103.webp)

   Ouvrez Developer options (options pour les développeurs).

4. Activez **Débogage USB** ou l'option **Débogage ADB** du téléviseur.

   ![Trouvez le débogage USB ou ADB dans les options développeur.](../assets/tutorials/t104.webp)

   Trouvez le débogage USB ou ADB dans les options développeur.

5. Si le téléviseur propose **Débogage sans fil**, ouvrez-le et activez-le.

   ![Sélectionnez Enabled (activé) pour activer le débogage sans fil.](../assets/tutorials/t105.webp)

   Sélectionnez Enabled (activé) pour activer le débogage sans fil.


<a id="sony-bravia-developer-options"></a>

### Les options développeur n'apparaissent pas après sept pressions sur le numéro de build d'un Sony BRAVIA

Ces étapes concernent les écrans professionnels Sony BRAVIA BZ40P, BZ35P et BZ30P.

1. Appuyez sur **Options** sur la télécommande. Ouvrez **Paramètres → À propos** et sélectionnez **Numéro de build d’Android TV**.
2. Appuyez dix fois sur le bouton de validation, puis ouvrez **Paramètres → Système → Options pour les développeurs** et activez le débogage sans fil.

- [Manuel des écrans professionnels Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### L'ordinateur ne détecte pas SHIELD TV malgré le débogage USB activé

Si votre SHIELD TV possède deux ports USB-A et aucun port Micro-USB de débogage, suivez ces étapes pour la connecter à un ordinateur.

1. Vérifiez que **Options pour les développeurs → Débogage USB** est activé, puis suivez le manuel NVIDIA : branchez l'ordinateur au port USB le plus éloigné du HDMI.
2. Après le débogage, si vous voulez brancher une clé USB, un clavier ou un autre périphérique sur ce même port, rétablissez d’abord le mode USB par défaut.

- [Guide NVIDIA des ports MTP et ADB de SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL affiche une adresse IP et un port sans option de code d'association

Ce cas peut concerner TCL 85Q9M Pro et 75Q9L Pro sous V8-0015T11-LF1V487.

1. Sur le téléviseur, ouvrez **Paramètres → À propos** et vérifiez le modèle et le micrologiciel.
2. Si l'activation d'ADB affiche seulement une adresse et un port, sans **Associer l'appareil avec un code d'association**, communiquez votre modèle et micrologiciel à TCL et demandez la procédure d'autorisation.


<a id="insignia-f30-developer-options-sign-in"></a>

### Les options développeur n'apparaissent pas après sept pressions sur le nom d'un Insignia F30

Si votre Insignia F30 utilise Fire OS et qu'aucun compte Amazon n'est connecté, connectez-vous d’abord, puis recherchez les **Options pour les développeurs**.

1. Connectez-vous à votre compte Amazon sur le téléviseur.
2. Ouvrez **Paramètres → Ma Fire TV → À propos**. Sélectionnez le nom du téléviseur et appuyez sept fois sur le bouton de validation. Revenez à l'écran précédent et cherchez **Options pour les développeurs**.

- [Notes Home Assistant pour Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Guide Amazon de configuration ADB pour Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV propose les options développeur, mais ADB ne se connecte pas

Ce cas concerne les modèles Fire TV sous Vega OS, notamment Fire TV Stick 4K Select (2025).

1. Vérifiez le système dans **Paramètres → Ma Fire TV → À propos**, ou cherchez votre modèle dans la liste des appareils Amazon.
2. Sous Vega OS, suivez les instructions de débogage VDA d'Amazon. Même si le port 5555 apparaît, les étapes ADB de ce guide ne permettent pas de vous connecter.

- [Modèles Fire TV et systèmes d'exploitation Amazon](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Guide Amazon du débogage sous Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Le téléviseur Fire TV possède un port USB, mais l’ordinateur ne détecte aucun appareil ADB

Pour les téléviseurs intégrant Fire OS, Amazon indique d’utiliser le Wi-Fi pour la connexion ADB.

1. Sur le téléviseur, activez **Débogage ADB** dans les **Options pour les développeurs**.
2. Connectez le téléviseur et l'appareil exécutant adb toolbox au même Wi-Fi de confiance, puis [utilisez l'adresse et le port du téléviseur](#section-3).

- [Guide Amazon du débogage des téléviseurs Fire TV](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Une clé USB ou un clavier ne fonctionne plus après l’activation du débogage USB sur Fire TV

Fire TV sous Fire OS, avec le réglage distinct **Débogage USB** activé.

1. Après le débogage USB, désactivez **Débogage USB** dans les **Options pour les développeurs** de Fire TV.
2. Rebranchez la clé ou le clavier et vérifiez son fonctionnement.

- [Guide Amazon du débogage USB Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Associer un téléviseur qui affiche un code

1. Sur l'écran principal **Débogage sans fil** du téléviseur, relevez l'adresse IP et le port de connexion.

   ![Saisissez l’adresse IP de la page principale dans le champ d’adresse et le port dans « Numéro de port de connexion ».](../assets/tutorials/t106.webp)

   Saisissez l’adresse IP de la page principale dans le champ d’adresse et le port dans « Numéro de port de connexion ».

2. Sur le téléviseur, ouvrez la fenêtre d’association, relevez son port et son code, et gardez-la ouverte.

3. Sur votre téléphone, ouvrez adb toolbox, puis **Appareils → Ajouter un nouvel appareil → Connexion à distance → Méthode universelle → Continuer**.

4. Activez **Code d'appairage** et désactivez **Activer TCP/IP 5555 (recommandé)**.

5. Sur le téléphone, saisissez l'adresse IP et le **Numéro de port de connexion** de l'écran principal **Débogage sans fil** du téléviseur. Renseignez le **Numéro de port d'appariement** et le **Code d'appairage** à six chiffres depuis sa fenêtre d’association.

   ![Saisissez le port de la fenêtre d’association dans « Numéro de port d’appariement » et les six chiffres dans « Code d’appairage ».](../assets/tutorials/t107.webp)

   Saisissez le port de la fenêtre d’association dans « Numéro de port d’appariement » et les six chiffres dans « Code d’appairage ».

6. Appuyez sur **Appairer** sur le téléphone et attendez le message **Appareil appairé. Vous pouvez maintenant vous connecter.**

7. Appuyez sur **Connecter**. Si la connexion échoue malgré l'association, ouvrez la page principale **Débogage sans fil** du téléviseur et vérifiez son adresse IP et son port de connexion actuels. Après un changement de Wi-Fi, connectez le téléphone au même réseau.


### L'association sans fil reste bloquée quand Chromecast utilise Ethernet

Si votre Chromecast avec Google TV utilise Android 14 et que l'association bloque en Ethernet, essayez le Wi-Fi.

1. Débranchez le câble Ethernet et connectez Chromecast et votre téléphone au même Wi-Fi de confiance.
2. Réactivez le **Débogage sans fil** et obtenez un nouveau code d'association.


<a id="section-3"></a>

## Si le téléviseur ne fournit qu'une adresse IP et un port

1. Vérifiez l'activation du débogage réseau. Si le réglage est absent, demandez au fabricant si le modèle le prend en charge.

2. Relevez l’adresse IP et le port dans les paramètres du téléviseur ou les instructions du fabricant. Le port est souvent 5555 ; fiez-vous au port réellement utilisé par le téléviseur.

3. Sur votre téléphone, choisissez **Ajouter un nouvel appareil → Connexion à distance → Méthode universelle**, puis **Continuer**.

4. Désactivez **Code d'appairage**.

5. Saisissez l'adresse IP et le port de connexion du téléviseur.

   ![Utilisez l'adresse IP et le port de votre propre téléviseur.](../assets/tutorials/t20.webp)

   Utilisez l'adresse IP et le port de votre propre téléviseur.

6. Appuyez sur **Connecter**.

7. Si le téléviseur demande d'autoriser le débogage, choisissez Autoriser avec la télécommande.


<a id="philips-tpm191e-network-adb"></a>

### Le téléviseur Philips ne propose pas de code d'association et indique une connexion non autorisée dès le premier essai

Ces modèles Philips peuvent indiquer une connexion non autorisée au premier essai lorsqu’ils sont reliés au réseau par Ethernet : 55OLED705/12, 43PUS7304/12 et 55PUS7334/12, sous Android TV 12 (STT2.230526.001, 4215).

1. Sur le téléviseur, activez **Débogage USB** dans les options développeur, puis relevez l'adresse IP dans les paramètres réseau.
2. Connectez le téléphone au réseau domestique du téléviseur, puis utilisez son adresse IP et le port 5555. À la demande **Autoriser le débogage USB ?**, confirmez avec la télécommande et réessayez.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant contrôle un TCL, mais adb toolbox ne se connecte pas

Si l'intégration **Android Debug Bridge** de Home Assistant contrôle votre TCL 55C61B (Google TV 12, micrologiciel V8-0008T01-LF1V548.002110), suspendez-la puis réessayez.

1. Suspendez l'intégration **Android Debug Bridge** du téléviseur dans Home Assistant.
2. Revenez à adb toolbox et reconnectez le téléviseur.

- [Dépannage ADB Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### L'adaptateur Ethernet USB du boîtier TV se déconnecte à l'activation du débogage USB

Si un Xiaomi TV Box S (3e génération, MiTV-AFMU0, Google TV 14) perd Ethernet dès l'activation du **Débogage USB**, utilisez le Wi-Fi.

1. Si vous souhaitez poursuivre le débogage, connectez d’abord le boîtier à un Wi-Fi de confiance, puis utilisez l’adresse IP actuelle affichée dans ses paramètres réseau.
2. Après utilisation, désactivez le **Débogage USB** et vérifiez la reconnexion de l'adaptateur Ethernet USB.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Un téléviseur Xiaomi ou REDMI ne se reconnecte pas après redémarrage

Sur Xiaomi ou REDMI MiTV-ASTP0 (mulan, Android 9), vérifiez si le **Débogage ADB** s'est désactivé au redémarrage.

1. Revenez aux options développeur du téléviseur et réactivez le **Débogage ADB**.
2. Relevez l'adresse IP actuelle dans les paramètres réseau, puis reconnectez-vous dans adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### La connexion ADB d’un Insignia F30 se coupe lorsque l’écran s’éteint

Ces étapes concernent la gamme Insignia F30 sous Fire OS. Le téléviseur doit proposer l'option **Commandes vocales lorsque l'écran du téléviseur est éteint**.

1. Réveillez le téléviseur avec la télécommande et reconnectez-vous dans adb toolbox.
2. Pour rester connecté lorsque l'écran est éteint, ouvrez **Paramètres → Affichage et sons → Commandes d'alimentation** et activez **Commandes vocales lorsque l'écran du téléviseur est éteint**.
3. Éteignez l'écran et réessayez. Ce réglage augmente la consommation en veille.

- [Notes Home Assistant sur les déconnexions Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Guide Amazon du mode basse consommation Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### L'association reste possible après un redémarrage, mais l'adresse IP et le port sont indisponibles

Ce cas peut concerner TCL 65Q7D Pro (V8-T653T01-LF1V641) et TCL 65T8C (V8-T653T01-LF1V643) sous Google TV (Android 14, UTT2.250416.001 AU02).

1. Attendez la reconnexion Wi-Fi du téléviseur. Désactivez puis réactivez le **Débogage sans fil**.
2. Si l'adresse et le port du 65T8C restent indisponibles, vérifiez qu'aucune mise à jour n'est en cours. Éteignez normalement le téléviseur, débranchez-le puis rallumez-le.
3. Attendez que **Adresse IP et port** affiche des valeurs, puis utilisez cette nouvelle adresse et ce port de connexion pour vous connecter dans adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Le projecteur indique un débogage actif, mais refuse la connexion réseau

Si vous avez auparavant désactivé ADB par une commande sur un Aurzen BOOM air (Google TV, Android 11, version RTMA.250416.043), mais que les paramètres indiquent toujours que le **Débogage USB** est activé, vous pouvez essayer de désactiver puis de réactiver ce réglage.

1. Dans les options développeur du projecteur, désactivez puis réactivez le **Débogage USB**, puis redémarrez le projecteur.
2. Connectez le téléphone et le projecteur au même Wi-Fi de confiance et [utilisez l'adresse et le port](#section-3). Sur cette version, vous pouvez essayer le port 5555.

- [Aide officielle BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Confirmer la connexion

1. Dans adb toolbox, vérifiez que le téléviseur affiche **Connecté** dans **Appareils**.
2. Appuyez sur l'engrenage du téléviseur, puis **Sélectionner cet appareil**. Attendez le message **Appareil sélectionné**.
3. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de cet appareil. Si son terminal est déjà ouvert, passez à son onglet. Saisissez `pwd` et envoyez la commande. Un chemin de dossier, même simplement `/`, indique que le terminal de cet appareil répond.
4. Si la commande ne renvoie rien, consultez [le dépannage des commandes ADB](FAQ.md#faq-command-not-working).
5. Ouvrez **Télécommande TV** et appuyez sur une direction. Vérifiez que la sélection se déplace sur le téléviseur.
