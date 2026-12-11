<a id="faq"></a>

# Questions fréquentes

[README](../../../README.md) · [Centre d’aide](README.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Catégories de questions

- [Connexion et association](#faq-group-connection-and-pairing)
- [Problèmes de connexion](#faq-group-connection-troubleshooting)
- [Problèmes de l'application et des outils](#faq-group-app-and-tool-troubleshooting)
- [Commandes et autorisations](#faq-group-commands-and-permissions)
- [Récupération de données](#faq-group-data-recovery)
- [Utilisation et apprentissage](#faq-group-features-and-learning)
- [Confidentialité et sécurité](#faq-group-privacy-and-security)

[Restrictions de débogage selon l’appareil](device-debugging-restrictions.md)

Cherchez les solutions par modèle Android ou message d’erreur : débogage USB ou sans fil absent, appareil associé mais non connecté, déconnexions et autorisations insuffisantes.

<a id="faq-group-connection-and-pairing"></a>

## Connexion et association

<a id="faq-connection-methods"></a>

### Quel appareil souhaitez-vous connecter ?

Dans adb toolbox, ouvrez **Appareils → Ajouter un nouvel appareil**. Choisissez **Connexion locale** pour le téléphone qui exécute adb toolbox, ou **Connexion à distance** pour un autre appareil. Pour activer le débogage sans fil depuis un ordinateur, préparez un ordinateur et un câble USB de données.

#### Connecter votre propre téléphone · Connexion locale

Dans adb toolbox, appuyez sur **Ajouter un nouvel appareil**, puis choisissez **Connexion locale**.

[Connecter votre propre téléphone](local-connection.md#section-1)

##### Shizuku · Recommandé

Convient aux téléphones sous Android 11 ou version ultérieure qui prennent en charge le débogage sans fil. Ouvrez la fenêtre d’association, puis déroulez le volet des notifications pour saisir le code, sans ordinateur.

[Voir en vidéo comment associer votre téléphone sans fil](https://youtube.com/shorts/5k7PbHxuu_8)

##### Méthode universelle

Saisissez l'adresse et le port de ce téléphone. Pour l'association manuelle, utilisez l'écran partagé afin de garder la fenêtre contenant le code ouverte.

[Voir la connexion locale en vidéo](https://youtube.com/shorts/ePioznkFEVg)

##### Méthode par terminal

Saisissez une commande ADB dans le terminal d'adb toolbox pour vous connecter à ce téléphone.

[Voir la connexion locale par terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Connecter un autre appareil · Connexion à distance

Connectez votre téléphone et l’autre téléphone, tablette ou téléviseur au même réseau Wi-Fi. Pour un système Android embarqué prenant en charge le débogage réseau, suivez le guide correspondant pour le connecter au point d’accès du téléphone.

[Connecter un autre téléphone ou une tablette](remote-connection.md#section-1)

[Connecter un téléviseur Android TV ou un boîtier TV](android-tv.md#section-1)

[Connecter le système Android de votre véhicule](automotive.md#section-1)

##### Méthode universelle · Recommandé

Saisissez l'adresse et le port de connexion de l'autre appareil. Si une association est nécessaire, saisissez aussi son port et son code d'association.

[Voir la connexion distante en vidéo](https://youtube.com/shorts/zF-EuqXL35c)

##### Méthode par terminal

Saisissez une commande ADB dans le terminal d'adb toolbox pour vous connecter à l'autre appareil.

[Voir la connexion distante par terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Activer le débogage sans fil depuis un ordinateur

La configuration depuis un ordinateur fonctionne à partir d'Android 5.0, y compris sous Android 11 et versions ultérieures. Le téléphone doit prendre en charge ADB et permettre le débogage USB. Activez le **Débogage USB**, branchez le téléphone à l'ordinateur avec un câble USB de données et appuyez sur **Autoriser** si une demande apparaît. Lorsque l'ordinateur confirme l'activation du débogage sans fil, débranchez le câble et choisissez **Méthode universelle** dans adb toolbox. Pour connecter un téléphone sous Android 5 ou 6, utilisez adb toolbox sur un autre téléphone sous Android 7.0 ou version ultérieure.

[Activer le débogage sans fil depuis un ordinateur](open-wireless-debugging.md#download)

**Port d'association et port de connexion** : le port et le code d'association se trouvent dans la fenêtre **Associer l'appareil avec un code d'association**. Pour le débogage sans fil intégré à Android, l'adresse IP et le port de connexion sont sur l'écran principal **Débogage sans fil**. Renseignez séparément les deux ports ; ne saisissez pas le port d'association dans le champ du port de connexion.

**Vous ne trouvez pas le débogage sans fil ?** Regardez d'abord dans les **Options pour les développeurs**. Si le téléphone ne propose pas ce réglage, vous pouvez l’activer depuis un ordinateur. Pour un téléviseur, consultez le guide Android TV afin de vérifier la prise en charge du débogage réseau.

**L'appareil est associé, mais ne se connecte pas ?** Si vous utilisez le débogage sans fil intégré à Android, vérifiez qu'il est toujours activé et relevez le port de connexion actuel sur l'écran principal. Pour connecter deux appareils, utilisez le même réseau Wi-Fi. Si le réseau invité bloque les communications entre appareils, essayez votre réseau principal.

<a id="faq-connection-setup"></a>

### De quoi ai-je besoin pour connecter un appareil ?

Cherchez le **Débogage sans fil** sur l'appareil à connecter. Pour un autre téléphone, une tablette ou un téléviseur, connectez les deux appareils au même réseau Wi-Fi. Pour un système embarqué connecté au point d'accès de votre téléphone, suivez le guide correspondant.

**Association sans ordinateur.** Utilisez un téléphone sous Android 11 ou version ultérieure proposant le **Débogage sans fil**. Connectez-le au Wi-Fi avant d'activer le débogage.

Pour votre propre téléphone, consultez [l'activation du débogage sans fil](local-connection.md#section-1).

Pour un autre téléphone ou une tablette, consultez [la configuration du débogage sur cet appareil](remote-connection.md#section-1).

**Activation depuis un ordinateur.** Préparez un ordinateur et un câble USB permettant le transfert de fichiers. Vous pouvez essayer cette méthode sur un téléphone sous Android 5.0 ou version ultérieure prenant en charge ADB.

Suivez les [étapes de débogage USB](open-wireless-debugging.md#prepare-phone) pour connecter le téléphone et autoriser l'ordinateur. Activez le débogage sans fil dans l’application de bureau. Une fois l’activation réussie, [saisissez l'adresse et le port dans adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Téléviseur ou système embarqué.** Vérifiez la compatibilité ADB et suivez le guide de l'appareil. La présence d'un réglage **Débogage USB** ne garantit pas la prise en charge des connexions réseau.

[Connecter un téléviseur Android TV](android-tv.md#section-1)

[Connecter le système Android de votre véhicule](automotive.md)

<a id="faq-local-connection"></a>

### Comment connecter mon propre téléphone ?

Si votre téléphone prend en charge ADB et fonctionne sous Android 5.0 ou version ultérieure, vous pouvez activer le port fixe 5555 depuis un ordinateur, sans code d'association pour la connexion. Cette méthode fonctionne aussi sous Android 11 et versions ultérieures. Si le téléphone propose le **Débogage sans fil**, vous pouvez aussi effectuer l'association directement dessus.

#### Sans ordinateur : si le téléphone prend en charge le débogage sans fil

1. Ouvrez **Appareils** dans adb toolbox et appuyez sur **Ajouter un nouvel appareil**.
2. Choisissez **Connexion locale → Shizuku**, puis appuyez sur **Continuer**.

Suivez le [guide de connexion à votre propre téléphone](local-connection.md) pour activer le débogage, accorder les autorisations et saisir le code d'association.

**Activation depuis un ordinateur.** Suivez d’abord le [guide de configuration sur ordinateur](open-wireless-debugging.md#download). Une fois l’activation réussie, les téléphones sous Android 7.0 ou version ultérieure peuvent suivre les [étapes de connexion locale](open-wireless-debugging.md#connect-own-phone). Pour un téléphone sous Android 5 ou 6, [connectez-vous à distance](open-wireless-debugging.md#connect-another-phone) depuis un autre téléphone.

Si le téléphone est associé mais ne se connecte pas, vérifiez si **Appareils** affiche **Mode d'appairage** ou **Mode sans fil TCP/IP** sous son nom. Suivez ensuite les [étapes de reconnexion de votre téléphone](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Comment connecter mon téléphone sans ordinateur ?

Vous pouvez vous connecter sans ordinateur si votre téléphone fonctionne sous Android 11 ou version ultérieure et prend en charge le débogage sans fil.

1. Connectez votre téléphone au Wi-Fi.
2. Suivez les [étapes d'association de votre téléphone](local-connection.md).

Sous Android 10 ou version antérieure, ou si le réglage **Débogage sans fil** est absent, la première activation nécessite généralement un ordinateur. Suivez les [étapes d'activation depuis un ordinateur](open-wireless-debugging.md#prepare-phone). Après le message de réussite, débranchez le câble et connectez-vous depuis le téléphone.

Si le port fixe 5555 est encore actif, [saisissez l'adresse et le port dans adb toolbox](open-wireless-debugging.md#connect-own-phone) pour vous reconnecter. Après un redémarrage du téléphone, il faut généralement réactiver ce port.

<a id="faq-wireless-pairing-code"></a>

### Où trouver le code d'association sans fil et où le saisir ?

Sur l’appareil à connecter, ouvrez **Options pour les développeurs → Débogage sans fil → Associer l’appareil avec un code d’association** pour voir le code à six chiffres. Pour connecter votre propre téléphone avec **Shizuku**, déroulez le volet des notifications, développez **Appairage sans fil**, puis appuyez sur **Saisir le code d’appairage**. Pour un autre téléphone ou une tablette, gardez la fenêtre d’association ouverte et saisissez les informations dans adb toolbox sur votre téléphone.

Si l'ordinateur a déjà confirmé l'activation du débogage sans fil, désactivez **Code d'appairage** dans adb toolbox. Utilisez l'adresse et le port indiqués dans les [étapes de connexion](open-wireless-debugging.md#connect-in-adb-toolbox).

[Saisir le code depuis le volet des notifications](local-connection.md#section-2)

Pour un autre téléphone ou une tablette, [saisissez manuellement les informations d'association](remote-connection.md#section-2).

Pour une association manuelle sur votre téléphone, affichez les Paramètres et adb toolbox en écran partagé. Si cette fonction est indisponible, utilisez la notification d'association.

Pour un autre téléphone, laissez le code affiché sur cet appareil pendant que vous remplissez les informations dans adb toolbox sur le vôtre. L'écran partagé n'est pas nécessaire.

#### Connecter votre téléphone en écran partagé

1. Dans adb toolbox, choisissez **Connexion locale → Méthode universelle**, puis **Continuer**.
2. Activez **Code d'appairage** et désactivez **Activer TCP/IP 5555 (recommandé)**. Utilisez le port de connexion de l'écran principal **Débogage sans fil**.
3. Affichez les Paramètres et adb toolbox en écran partagé pour les garder visibles.
4. Sur l'écran principal **Débogage sans fil** de votre téléphone, relevez l'adresse IP et le port de connexion.
5. Ouvrez la fenêtre d’association, relevez son port et son code, puis laissez-la ouverte.
6. Dans adb toolbox, saisissez l'adresse IP, le port de connexion, le port d'association et le code. Gardez la fenêtre d’association ouverte dans les Paramètres.
7. Appuyez sur **Appairer** et attendez le message **Appareil appairé. Vous pouvez maintenant vous connecter.**, puis appuyez sur **Connecter**.

Rouvrir la fenêtre d’association peut modifier le code et le port d'association. Utilisez les valeurs de la fenêtre actuellement ouverte.

<a id="faq-wireless-pairing-port"></a>

### Quel port saisir lors de l'association ?

Le port de connexion se trouve sur la page principale **Débogage sans fil**, et le port d’association dans la fenêtre **Associer l’appareil avec un code d’association**. Dans chaque adresse, le port est le nombre situé à droite des deux-points.

Le port de connexion peut changer si vous désactivez puis réactivez le débogage sans fil. Pour vous reconnecter, utilisez le port actuellement affiché sur l'écran principal.

**Si le port fixe 5555 a déjà été activé** : saisissez `5555` dans **Numéro de port de connexion** et désactivez **Code d'appairage**. Vous n'avez pas à renseigner le port ni le code d'association. Consultez [l'exemple d'adresse](open-wireless-debugging.md#connect-in-adb-toolbox).

Pour un autre téléphone ou une tablette, consultez [l'exemple de formulaire d'association](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problèmes de connexion

<a id="faq-connection-troubleshooting"></a>

### Que faire si l’association sans fil réussit mais que la connexion échoue, ou si l’ordinateur ne détecte pas le téléphone ?

Si l'appareil est associé mais ne se connecte pas, ouvrez son écran principal **Débogage sans fil**. Saisissez son adresse IP et son port de connexion actuels dans adb toolbox, puis appuyez sur **Connecter**. Une nouvelle association n'est nécessaire que si l'ancienne n'est plus valide.

**L'ordinateur ne détecte pas le téléphone en USB ?** Déverrouillez le téléphone, activez le **Débogage USB** et appuyez sur **Autoriser** si nécessaire. Rebranchez-le avec un câble USB de données. S'il reste absent, vérifiez [le câble, les pilotes et les autorisations USB](open-wireless-debugging.md#computer-usb-problems).

#### L'appareil ne se connecte pas

1. Pour le débogage sans fil intégré à Android, vérifiez que le réglage est toujours activé. Pour le port fixe 5555, une réactivation est généralement nécessaire après le redémarrage du téléphone.
2. Pour un autre téléphone, une tablette ou un téléviseur, connectez les deux appareils au même Wi-Fi. Changez de réseau si le Wi-Fi invité bloque les communications entre appareils.
3. Pour le débogage sans fil intégré à Android, relevez l'adresse IP et le port de connexion sur l'écran principal **Débogage sans fil**. Pour le port fixe 5555, consultez les [étapes de connexion au port fixe](open-wireless-debugging.md#connect-in-adb-toolbox).

**Vous souhaitez utiliser un ordinateur ?** Sur les téléphones prenant en charge ADB sous Android 5.0 ou version ultérieure, y compris Android 11 et versions suivantes, [activez le débogage sans fil depuis un ordinateur](open-wireless-debugging.md#prepare-phone).

**L'ordinateur a confirmé l'activation du débogage ?** Vous pouvez ignorer l'association. Vérifiez le type de connexion, l'adresse IP et le port avec les [étapes dans adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Le réglage se désactive ou le débogage USB s'arrête en mode charge uniquement ?** Vérifiez les [réglages USB propres à votre modèle](device-debugging-restrictions.md#usb-debugging).

Si une nouvelle association est nécessaire, suivez les étapes correspondant à votre appareil.

Votre propre téléphone : [association depuis la notification](local-connection.md#section-2).

Autre téléphone ou tablette : [association manuelle](remote-connection.md#section-2).

Si votre propre téléphone est toujours associé mais ne se connecte pas, suivez les [étapes de reconnexion](local-connection.md#connection-check).

#### L'appareil se connecte, mais un outil affiche une erreur

1. Dans **Appareils**, appuyez sur l'engrenage de l'appareil et choisissez **Déconnecter**.
2. Reconnectez-vous, rouvrez le menu de l'engrenage et choisissez **Sélectionner cet appareil**.
3. Rouvrez l'outil qui affichait l'erreur.

Si l'erreur revient, recherchez une mise à jour sur votre plateforme de téléchargement, puis rouvrez l'application. Si vous utilisez Google Play, consultez la [fiche adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

La désinstallation peut effacer les données de l'application. Avant de réinstaller, sauvegardez les fichiers et réglages utiles et vérifiez que le téléchargement d'origine est toujours disponible.

<a id="faq-unauthorized-device"></a>

### Que faire si ADB indique « non autorisé » (`unauthorized`) ?

Si ADB affiche `unauthorized` ou mentionne `$ADB_VENDOR_KEYS`, le téléphone n'a généralement pas autorisé ADB. Pour l'USB ou le port fixe, déverrouillez-le et appuyez sur **Autoriser**. Après une association par code, supprimez l'ancienne association sur ce téléphone et recommencez.

1. Déverrouillez le téléphone à connecter. En USB, lancez **Open Wireless Debugging** sur l'ordinateur. Pour un port fixe, appuyez sur **Connecter** dans adb toolbox.
2. Appuyez sur **Autoriser** lorsque le téléphone demande d'autoriser le débogage. Pour un port fixe, vérifiez ensuite que l'appareil affiche **Connecté** dans adb toolbox.

Si « Unauthorized » persiste après l'association sans fil, ouvrez **Débogage sans fil** sur l'appareil cible, oubliez l'association adb toolbox et recommencez.

Votre propre téléphone : [association depuis la notification](local-connection.md#section-2).

Autre téléphone ou tablette : [association manuelle](remote-connection.md#section-2).

Si l’appareil reste non autorisé, vous pouvez réinitialiser la clé ADB dans adb toolbox. Les autres appareils qui avaient autorisé cette application pourront aussi nécessiter une nouvelle association ou une nouvelle autorisation de connexion.

#### Réinitialiser la clé ADB

1. Dans les paramètres d'adb toolbox, appuyez sur **Réinitialiser la clé ADB**.
2. Associez à nouveau l'appareil ou autorisez la connexion sur le téléphone lorsque la demande apparaît.

<a id="faq-pairing-client-error"></a>

### Que faire si adb toolbox ne peut pas démarrer le client d'association ?

Sur le téléphone à connecter, ouvrez **Débogage sans fil → Associer l'appareil avec un code d'association**. Gardez la fenêtre ouverte.

1. Pour un autre téléphone, connectez les deux au même réseau Wi-Fi.
2. Sur le téléphone à connecter, désactivez puis réactivez le **Débogage sans fil**, puis ouvrez **Associer l'appareil avec un code d'association**.
3. Gardez la fenêtre ouverte et réessayez avec le port et le code qu'elle affiche actuellement.

#### Aucune notification d'association sur votre téléphone

1. Autorisez les notifications d'adb toolbox dans les paramètres Android.
2. Revenez au guide de connexion de l'application et appuyez sur **Connecter**.

Vous pouvez aussi choisir **Méthode universelle** et [saisir les informations manuellement](#faq-wireless-pairing-code).

Si l'association échoue encore, recherchez une mise à jour sur la plateforme d'origine, rouvrez l'application et réessayez. Sur Google Play, consultez la [fiche adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Guide Android d'association sans fil](https://developer.android.com/tools/adb#wireless)

Votre propre téléphone : [association depuis la notification](local-connection.md#section-2).

Autre téléphone ou tablette : [associer manuellement l'appareil](remote-connection.md#section-2).

Si l’association échoue dès la saisie du code ou si la recherche du service d’association n’aboutit pas, suivez les [étapes de dépannage de l'association sans fil](device-debugging-restrictions.md#wireless-pairing).

Avec un ordinateur, vous pouvez aussi [activer le débogage sans fil par USB](open-wireless-debugging.md#prepare-phone) sur un téléphone compatible à partir d'Android 5.0. Connectez-vous ensuite depuis adb toolbox sans nouvelle association.

<a id="faq-adb-server"></a>

### Que faire si le service ADB ne démarre pas ou ne répond plus ?

1. Dans adb toolbox, ouvrez **Appareils** et appuyez sur **Redémarrer** sur la carte **Service ADB**.
2. Attendez l'état **En cours**, puis connectez l'appareil.
3. Appuyez sur l'engrenage de l'appareil et choisissez **Sélectionner cet appareil**.
4. Modifiez le **Port de service ADB** dans les paramètres uniquement si l'erreur indique que le port est déjà utilisé.

Le **Port de service ADB** est le port utilisé par adb toolbox lui-même.

Pour connecter un téléphone ou un téléviseur, saisissez le port de connexion affiché sur cet appareil.

<a id="faq-unstable-connection"></a>

### Que faire si la connexion ADB est instable ?

#### Débogage sans fil intégré à Android

1. Vérifiez que le téléphone est toujours connecté au Wi-Fi et que le **Débogage sans fil** reste activé.
2. Après un changement de réseau ou une réactivation du débogage sans fil, relevez l'adresse IP et le port sur l'écran principal. Mettez-les à jour dans adb toolbox.

**Si le port fixe 5555 est déjà activé.** Pour votre téléphone, continuez à utiliser `127.0.0.1:5555`. Pour un autre téléphone, vérifiez sa nouvelle adresse IP après le changement de réseau et conservez le port `5555`.

#### La connexion se coupe au verrouillage de l'écran ou en arrière-plan

1. Dans les paramètres d'adb toolbox, appuyez sur **Ignorer l'optimisation de la batterie** pour autoriser le fonctionnement en arrière-plan.
2. Si votre téléphone propose un réglage distinct pour les applications en arrière-plan, autorisez-y aussi adb toolbox, puis reconnectez-vous.

Si vous connectez votre propre téléphone et que TCP/IP 5555 est actif, vous pouvez couper le Wi-Fi. Consultez [l'utilisation d'un port fixe sur votre téléphone](local-connection.md#tcpip-on-pairing).

Après un redémarrage, il faut généralement réactiver le port fixe. Si vous l’avez activé depuis un ordinateur, suivez les [étapes de réactivation](open-wireless-debugging.md#after-restart). Si vous l’avez activé lors d’une association depuis la notification, consultez les [étapes de reconnexion](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Que faire si la connexion ou une commande reste bloquée ?

#### L’application reste sur « Connexion »

1. Après une association par code, vérifiez le **Débogage sans fil**, l'adresse IP et le port sur son écran principal. Pour un port fixe, assurez-vous qu'il est toujours actif ; une réactivation est généralement nécessaire après un redémarrage.
2. Pour un autre téléphone, vérifiez que les deux appareils utilisent le même Wi-Fi, puis reconnectez-vous.

#### L'appareil est connecté, mais une commande ne renvoie rien

1. Ouvrez **Terminal** et choisissez une session qui n'exécute aucune autre commande.
2. Saisissez `pwd` pour afficher le dossier actuel.

Si `pwd` affiche le chemin d’un dossier, la connexion fonctionne. La commande initiale est peut-être encore en train de traiter des fichiers ou des données.

Si `pwd` ne renvoie rien, suivez les [étapes de reconnexion et de nouvel essai](#faq-command-not-working).

Une commande qui parcourt de nombreux fichiers ou produit beaucoup de résultats peut prendre du temps. Les journaux en direct continuent jusqu'à leur arrêt manuel.

<a id="faq-multiple-devices"></a>

### Comment choisir entre plusieurs appareils ou émulateurs ?

Dans **Appareils**, choisissez **Sélectionner cet appareil** à côté du téléphone, du téléviseur ou de l'émulateur à utiliser. Attendez le message **Appareil sélectionné** avant de revenir à l'outil ou au terminal.

1. Ouvrez **Appareils** dans adb toolbox. Si l'appareil est absent, appuyez sur **Actualiser la liste des appareils**.
2. Trouvez l'appareil, appuyez sur l'engrenage à droite et choisissez **Sélectionner cet appareil**.
3. Lorsque **Appareil sélectionné** apparaît, revenez au terminal et saisissez votre commande.

Si vous saisissez directement des commandes ADB, par exemple dans le terminal d’un ordinateur, utilisez le numéro de série pour désigner l’appareil sur lequel les exécuter.

[Exemples de sélection d'appareil](#r7-adb-设备选择命令) · [Documentation Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Commandes ADB pour sélectionner un appareil

Pour activer uniquement TCP/IP 5555, ouvrez [Open Wireless Debugging](open-wireless-debugging.md), sélectionnez le téléphone et cliquez sur **Enable wireless debugging**. Il n'est pas nécessaire d'installer ADB séparément. Les exemples suivants montrent comment sélectionner un appareil manuellement.

Exécutez ces commandes sur votre ordinateur. Si ADB n'est pas installé, choisissez le paquet correspondant au système de votre ordinateur sur la [page officielle Platform-Tools](https://developer.android.com/tools/releases/platform-tools), puis téléchargez-le et décompressez-le.

Ouvrez un terminal dans le dossier `platform-tools` extrait.

Dans Windows PowerShell, remplacez `adb` au début de chaque commande par `.\adb`. Sous macOS ou Linux, utilisez `./adb`. Gardez le reste de la commande tel quel.

1. Saisissez la commande suivante pour afficher la liste des appareils.

   ```sh
   adb devices
   ```

   Cet exemple contient un téléphone, un téléviseur et un émulateur. Utilisez le numéro de série affiché sur votre ordinateur.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Repérez l'appareil et copiez l'identifiant de la première colonne. La seconde affiche `device` lorsque l'appareil est connecté. Dans cet exemple :

   `R58N123ABCD` est un téléphone connecté en USB.

   `192.168.1.50:5555` est un téléviseur connecté en Wi-Fi.

   `emulator-5554` est un émulateur Android exécuté sur l'ordinateur.

   Utilisez l'identifiant et le port de votre propre liste d'appareils.

3. Les exemples ci-dessous concernent un téléphone et un téléviseur. Remplacez l'identifiant après `-s` par celui que vous venez de copier, puis exécutez la commande.

   Vérifier la version d'Android du téléphone

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Vérifier la version d'Android du téléviseur

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Lisez le numéro de version renvoyé par la commande.

   Exemple de résultat (à ne pas saisir) :

   ```text
   14
   ```

   Ici, `14` indique Android 14 sur l'appareil sélectionné. Votre appareil peut afficher une autre version.

L'option `-s` sélectionne un appareil pour une seule commande. Ajoutez `-s DEVICE_ID` à chacune des commandes suivantes.

Si la liste affiche `unauthorized`, l'appareil n'a pas encore autorisé le débogage. Consultez d'abord [la procédure d'autorisation](#faq-unauthorized-device).

Si la liste affiche `offline`, la connexion ne fonctionne pas correctement. Suivez le [dépannage de connexion](#faq-connection-troubleshooting) pour vous reconnecter.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problèmes de l'application et des outils

<a id="faq-app-not-working"></a>

### Que faire si adb toolbox ne s'ouvre pas ou ne fonctionne pas ?

#### L’application ne s’ouvre pas ou plante

1. Recherchez une mise à jour sur la plateforme d'origine. Si vous utilisez Google Play, ouvrez la [fiche adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Rouvrez l'application.

Si une mise à jour ne suffit pas, essayez de réinstaller. La désinstallation peut effacer les données de l'application. Sauvegardez d'abord les fichiers et réglages utiles et vérifiez que vous pouvez toujours la télécharger au même endroit.

#### L'application s'ouvre, mais un outil ne fonctionne pas

1. Ouvrez **Appareils** et vérifiez que l'appareil souhaité affiche **Connecté**.
2. Sinon, utilisez la [liste de vérification de connexion](#faq-connection-setup) pour contrôler le débogage, l'adresse IP et le port.
3. Appuyez sur l'engrenage de l'appareil et choisissez **Sélectionner cet appareil**.
4. Si un seul outil affiche une erreur, consultez [le dépannage des erreurs d'outil](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Que faire si l'appareil affiche « Connecté », mais que les outils ne s'ouvrent pas ?

Dans **Appareils**, ouvrez le menu de l'engrenage du téléphone ou téléviseur connecté et choisissez **Sélectionner cet appareil**. Ouvrez l’outil lorsque le message **Appareil sélectionné** s’affiche. S'il ne charge toujours pas, reconnectez-vous et réessayez.

1. Dans **Appareils**, appuyez sur l'engrenage de l'appareil et choisissez **Déconnecter**.
2. Reconnectez l'appareil, puis choisissez **Sélectionner cet appareil** dans son menu.
3. Rouvrez l'outil.

Si les commandes du terminal fonctionnent et qu'un seul outil ne s'ouvre pas, consultez [le dépannage des erreurs d'outil](#faq-tool-errors).

Certains outils nécessitent l'accès aux informations de l'appareil ou aux fonctions système. Une connexion active n'autorise pas toutes les actions.

En cas d'erreur d'autorisation ADB, cherchez les étapes correspondant au message dans le [guide des autorisations de débogage](device-debugging-restrictions.md#adb-permissions). Certaines opérations restent limitées par le système.

<a id="faq-tool-errors"></a>

### Que faire si un outil affiche une erreur ?

1. Dans **Appareils**, trouvez l'appareil souhaité et vérifiez l'état **Connecté**.
2. Appuyez sur l'engrenage à droite et choisissez **Sélectionner cet appareil**.
3. Rouvrez l'outil et répétez l'action. Copiez l'erreur complète ou faites une capture d'écran.
4. Si l'erreur revient, notez le modèle, la version d'Android, la version de l'application et les actions juste avant l'erreur. Joignez le message complet au rapport.
5. Avant de partager une capture, masquez les codes d'association et les autres informations privées.
6. Signalez le problème depuis **Idées de fonctionnalités · Commentaires** dans l’application ou par e-mail à `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Que faire si l'application ouvre sans cesse la page « Informations sur l'application » d'Android ?

Recherchez une mise à jour sur la plateforme d'origine, puis rouvrez l'application. Sur Google Play, consultez la [fiche adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### La fiche d'informations s'ouvre à l'ouverture d'un fichier ou à l'enregistrement d'une capture

1. Sur votre téléphone, ouvrez **Paramètres → Applications**, trouvez adb toolbox et vérifiez ses autorisations de fichiers.
2. Sous Android 11 ou version ultérieure, cherchez **Accès à tous les fichiers** dans les Paramètres et autorisez adb toolbox. Sur les versions antérieures, autorisez l'accès au stockage.
3. Revenez à adb toolbox et réessayez d'ouvrir le fichier ou d'enregistrer la capture d'écran.

Si la fiche **Informations sur l'application** s'ouvre à chaque démarrage sans préciser l'autorisation manquante, décrivez les actions précédentes dans les commentaires intégrés à l'application.

<a id="faq-libfs-error"></a>

### Que faire si `lib/arm/libfs.so` est inaccessible ou introuvable ?

Lisez le message complet qui suit `lib/arm/libfs.so`. Un composant de l'application qui ne se charge pas et un fichier introuvable dans une commande ne se dépannent pas de la même façon.

1. Recherchez une mise à jour sur la plateforme d'origine. Sur Google Play, ouvrez la [fiche adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Après la mise à jour, rouvrez l'application et réessayez.
2. Si l'erreur vient d'une commande saisie, vérifiez si elle utilise un chemin d'une ancienne version et si le fichier y existe encore.
3. Si le problème persiste, envoyez l'erreur complète, la version de l'application et les étapes de reproduction dans les commentaires intégrés.

<a id="faq-storage-permission"></a>

### Pourquoi adb toolbox a-t-il besoin d'accéder aux fichiers de mon téléphone ?

adb toolbox a besoin d'accéder au stockage de votre téléphone pour parcourir les fichiers locaux, enregistrer ceux d'un autre appareil ou sauvegarder des captures d'écran.

À partir d'Android 11, Android demande **Accès à tous les fichiers**. Sur les versions antérieures, autorisez l'accès au stockage à la demande.

Cette autorisation concerne le téléphone exécutant adb toolbox. Sur un autre téléphone, l'accès dépend de ses propres autorisations système. Les dossiers privés des autres applications restent protégés. [Autorisations du stockage partagé Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Pourquoi adb toolbox est-il installé sur mon téléphone ?

1. Ouvrez **Paramètres → Applications**, trouvez adb toolbox, puis **Informations sur l'application**.
2. Cherchez la source d'installation ou **Détails de l'application**. Si un lien vers une boutique est proposé, ouvrez-le et vérifiez le nom de l'application et du développeur.

L'application a pu être installée lors d'un transfert depuis un autre téléphone ou d'une restauration de sauvegarde. Son nom seul ne permet pas de savoir qui l'a installée. Si vous n'en avez pas besoin, désinstallez-la dans les paramètres Android.

<a id="faq-group-commands-and-permissions"></a>

## Commandes et autorisations

<a id="faq-command-not-working"></a>

### Que faire si l'appareil est connecté, mais que les commandes ADB ne s'exécutent pas ?

#### Vérifier d'abord la connexion

1. Ouvrez **Appareils** dans adb toolbox et vérifiez que l'appareil souhaité affiche **Connecté**.
2. Appuyez sur l'engrenage de l'appareil et choisissez **Sélectionner cet appareil**.
3. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de l'appareil. Si son terminal est déjà ouvert, utilisez son onglet. Si la liste est introuvable, appuyez sur l'icône en forme de maison pour y revenir. Saisissez `pwd` et envoyez la commande.

Si `pwd` affiche un chemin, le terminal répond. Vérifiez l'orthographe, le chemin et les autorisations de la commande initiale.

#### Si la commande ne renvoie rien

1. Revenez à **Appareils**, appuyez sur l'engrenage de l'appareil et choisissez **Déconnecter**.
2. Rouvrez le menu, choisissez **Sélectionner cet appareil** et attendez le message **Appareil sélectionné**.
3. Revenez au terminal de cet appareil et saisissez à nouveau `pwd`.

Pour une erreur d'autorisation ADB, consultez les [autorisations de débogage de votre appareil](device-debugging-restrictions.md#adb-permissions). Si le fichier est introuvable, vérifiez sa présence sur l'appareil connecté et son chemin.

<a id="faq-command-errors"></a>

### Que faire si une commande échoue ou donne un résultat incorrect ?

1. Vérifiez l'appareil sélectionné dans **Appareils**. L’emplacement des fichiers, la version d’Android et les autorisations peuvent varier entre votre téléphone et un autre appareil.
2. Si un fichier est introuvable, vérifiez qu'il est présent sur l'appareil connecté et contrôlez son nom et son chemin complet.
3. En cas d'erreur d'autorisation, vérifiez si la commande tente de lire les fichiers privés d'une autre application ou de modifier un réglage protégé.

Utilisez le chemin complet sur cet appareil, par exemple `"/sdcard/Download/My File.txt"`. Remplacez-le par le chemin réel. Si le chemin contient des espaces, entourez-le entièrement de guillemets.

Certaines commandes ne fonctionnent que sur certaines versions d'Android ou certains modèles. Vérifiez l'effet d'une commande avant de l'exécuter si elle peut supprimer des fichiers ou modifier les réglages système.

<a id="faq-permission-denied"></a>

### Que faire si une commande indique `Permission denied` ?

`Permission denied` signifie que le système Android de l’appareil connecté a bloqué la commande. Vérifiez d’abord ce qu’elle doit faire, puis suivez les étapes correspondant à votre situation ci-dessous.

#### Lire les fichiers privés d'une autre application

1. Android protège ces fichiers. Ouvrez l'application d'origine sur l'appareil qui les contient et cherchez une option **Exporter** ou **Partager**.
2. Si cette option existe, enregistrez les fichiers dans un dossier ordinaire, par exemple **Téléchargements**, puis revenez à adb toolbox.

**Exécuter un script.** Android interdit l'exécution directe depuis le stockage partagé (`/sdcard`). Consultez [l'exécution depuis le dossier temporaire ADB](#faq-sdcard-execute-permission).

**Modifier les réglages système.** Certaines actions sont réservées à Android ou à des applications dotées d'autorisations spécifiques.

Si l'erreur concerne un réglage ADB supplémentaire de votre téléphone, vérifiez les [réglages de votre modèle](device-debugging-restrictions.md#adb-permissions). Les fichiers privés et les fonctions système protégées restent soumis à des restrictions.

<a id="faq-stdin-error"></a>

### Que faire si `sh: <stdin>` indique qu'un fichier est inaccessible ou introuvable ?

1. Vérifiez l'orthographe de la commande et du nom de fichier.
2. Vérifiez que le fichier se trouve sur l'appareil connecté.
3. Si le nom seul ne suffit pas, utilisez le chemin complet, par exemple `/sdcard/Download/filename`, en le remplaçant par l'emplacement réel.
4. Si le fichier existe mais reste inaccessible, vérifiez que la commande est autorisée à le lire.

`<stdin>` désigne l'entrée standard du shell ; ici, il s'agit de la saisie dans le terminal. Lisez la suite du message pour savoir si le fichier est introuvable ou si sa lecture est refusée.

<a id="faq-sdcard-execute-permission"></a>

### Pourquoi ne puis-je pas rendre un script de `/sdcard` exécutable ?

`/sdcard` est le stockage partagé du téléphone. Android y interdit l'exécution directe de scripts et de programmes. `chmod +x` ne peut pas lever cette restriction.

#### Exécuter un script shell de confiance

1. Dans adb toolbox, ouvrez le terminal de l'appareil contenant le script. Cet exemple utilise `example.sh` dans son dossier **Téléchargements**.
2. Saisissez `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` pour copier le script dans le dossier temporaire ADB. Utilisez le chemin réel. Si un fichier du même nom existe déjà, choisissez un autre nom de destination avant de réessayer.
3. Après la copie, saisissez `sh "/data/local/tmp/example.sh"`. Si vous avez changé le nom de destination, utilisez aussi ce nom ici.

Si la copie échoue avec une erreur d’autorisation, vérifiez que vous pouvez lire le script et que l’appareil autorise ADB à écrire dans le dossier temporaire. Si le script démarre puis signale une erreur d’autorisation, identifiez la commande bloquée par le système.

<a id="faq-slow-commands"></a>

### Que faire si les commandes sont trop lentes ?

1. Dans **Terminal**, saisissez `pwd` dans une session libre. Cette commande affiche le dossier actuel.
2. Si `pwd` est également lent, déconnectez puis reconnectez l'appareil. Pour un autre téléphone ou un téléviseur, vérifiez aussi la stabilité du Wi-Fi des deux appareils.
3. Si une seule commande est lente, vérifiez si elle parcourt beaucoup de fichiers ou affiche un grand volume de résultats.

Les journaux en direct et les commandes similaires continuent jusqu'à leur arrêt manuel.

<a id="faq-group-data-recovery"></a>

## Récupération de données

<a id="faq-deleted-files"></a>

### Puis-je récupérer des fichiers supprimés ?

adb toolbox ne peut pas récupérer les fichiers supprimés. **Extraire depuis l'appareil** copie uniquement les fichiers encore lisibles.

Vérifiez d'abord les corbeilles et les sauvegardes. Si vous ignorez où se trouvent vos sauvegardes, contactez le fabricant du téléphone.

#### Photos et vidéos

1. Ouvrez **Supprimés récemment** ou **Corbeille** dans la galerie. Dans Google Photos, ouvrez **Collections → Corbeille**.
2. Sélectionnez les photos ou vidéos et appuyez sur **Restaurer**. [Restaurer des photos dans Google Photos](https://support.google.com/photos/answer/9343482)

#### Documents et téléchargements

1. Ouvrez l'application utilisée pour supprimer le fichier et cherchez sa corbeille. Dans Files by Google, ouvrez le menu en haut à gauche et appuyez sur **Corbeille**.
2. Sélectionnez le fichier et appuyez sur **Restaurer**. Les fichiers supprimés depuis un terminal ne vont généralement pas dans la corbeille de l'application. [Restaurer des fichiers dans Files by Google](https://support.google.com/files/answer/10607740)

Si le fichier n'est pas dans la corbeille, cherchez une copie dans une sauvegarde cloud, sur un ordinateur ou sur une carte mémoire.

La réinitialisation d'usine efface les données actuelles du téléphone et ne restaure pas les fichiers supprimés.

<a id="faq-sms-and-chat-recovery"></a>

### Puis-je récupérer des SMS ou des conversations ?

adb toolbox ne peut pas récupérer les SMS ou conversations supprimés. Ces données sont conservées par le système ou l’application de messagerie. Pour les retrouver, vérifiez les sauvegardes d’origine.

#### SMS

1. Demandez au fabricant où trouver les sauvegardes SMS de votre modèle et comment les restaurer.
2. Si vous avez déjà utilisé la sauvegarde Google, cherchez **Sauvegarde** dans les paramètres Android et vérifiez si les SMS et MMS sont inclus.
3. Vérifiez le contenu et la procédure de restauration avant de commencer. [Sauvegarder et restaurer des données Android](https://support.google.com/android/answer/2819582)

Si la restauration des SMS nécessite une réinitialisation du téléphone, celle-ci effacera les données locales. Ne réinitialisez pas le téléphone simplement pour essayer de récupérer les messages.

#### Conversations

1. Dans l'application de messagerie d'origine, cherchez **Sauvegarde**, **Transfert** ou les instructions officielles de récupération.
2. Vérifiez le compte utilisé et la date de la sauvegarde.
3. Vérifiez si la restauration remplacera vos messages actuels. Enregistrez d'abord les messages récents à conserver.

<a id="faq-group-features-and-learning"></a>

## Utilisation et apprentissage

<a id="faq-capabilities"></a>

### Que puis-je faire avec adb toolbox ?

Connectez et sélectionnez un téléphone, une tablette ou un téléviseur pour exécuter des commandes, consulter les journaux, gérer les applications et transférer des fichiers. Vous pouvez aussi faire des captures d'écran, contrôler un téléviseur, saisir du texte ou consulter l’état du processeur, de la mémoire et de la batterie.

Les outils disponibles dépendent du modèle, de la version d'Android et des autorisations accordées par le système.

<a id="faq-photos-and-videos"></a>

### Puis-je consulter les photos et vidéos d'un autre appareil ?

Vous pouvez lire les vidéos directement dans votre navigateur sans les télécharger au préalable.

1. Dans **Appareils**, connectez l'appareil contenant les photos ou vidéos et choisissez **Sélectionner cet appareil**.
2. Ouvrez **Fichiers de l'appareil** et le dossier contenant les médias. La liste affiche des miniatures des images et vidéos.
3. Appuyez sur le nom d'une image pour la prévisualiser. Pour une vidéo, appuyez sur son nom puis sur Lecture dans le navigateur.

Si une vidéo ne se lit pas, vérifiez la compatibilité de son format avec votre navigateur. Pour enregistrer un média sur votre téléphone, utilisez **Extraire depuis l'appareil**.

#### Enregistrer une photo ou une vidéo sur votre téléphone

1. Ouvrez **Paramètres → Fichiers locaux → Dossier d'extraction par défaut**. Ouvrez le dossier de destination et appuyez sur **Définir comme répertoire d'extraction par défaut**.
2. Revenez à **Fichiers de l'appareil**, trouvez le fichier, appuyez sur les trois points à côté, puis sur **Extraire depuis l'appareil**.
3. Lorsque le message **Enregistré avec succès** s’affiche, ouvrez le dossier choisi dans le gestionnaire de fichiers du téléphone.

<a id="faq-scheduled-screenshots"></a>

### Puis-je programmer une capture d'écran ou en faire à intervalles réguliers ?

Oui. Sélectionnez l'appareil, ouvrez **Capture d'écran** et choisissez **Capture d'écran retardée** pour une image ou **Capture d'écran en boucle** pour des captures répétées. Elles sont enregistrées dans le dossier de captures choisi.

#### Capture différée

1. Choisissez un **Dossier de captures d'écran** dans les paramètres.
2. Sélectionnez l'appareil, ouvrez **Capture d'écran**, puis **Capture d'écran retardée** dans le menu. Si Android demande l'accès aux fichiers, appuyez sur **Autoriser**.
3. Saisissez un délai de 1 à 60 secondes et appuyez sur la coche en haut à droite pour lancer le minuteur. Une fois terminé, consultez le dossier choisi.
4. Lorsque vous êtes connecté à votre propre téléphone, vous pouvez passer à l’application dont vous voulez capturer l’écran, mais laissez l’outil de capture ouvert.

#### Captures en boucle

1. Dans le menu **Capture d'écran**, appuyez sur **Capture d'écran en boucle**. Saisissez un intervalle de 1 à 60 secondes et appuyez sur la coche en haut à droite. Chaque image est enregistrée dans le dossier de captures.
2. Gardez l'appareil connecté. Pour terminer, appuyez sur l'icône d'arrêt en bas à droite de l'outil.

Si l'outil vous demande d'abord de choisir un dossier, faites-le, puis appuyez à nouveau sur **Capture d'écran retardée** ou **Capture d'écran en boucle**. Gardez l'appareil connecté et ne changez pas d'appareil sélectionné pendant le décompte. Le minuteur continue si vous passez à une autre page. Appuyez sur l'icône d'arrêt ou fermez l'outil pour l'interrompre.

<a id="faq-shell-profiles"></a>

### Comment utiliser l'historique des commandes et les profils shell ?

#### Relancer une commande

1. Dans la barre d'outils du **Terminal**, appuyez sur l'horloge pour afficher l'historique.
2. Appuyez sur une commande pour la placer dans le champ de saisie. Elle ne s'exécute qu'après votre envoi.
3. Avant de l'exécuter, vérifiez l'appareil sélectionné, les chemins et les arguments.

#### Utiliser un profil enregistré

1. Dans **Paramètres → Variables d'environnement**, enregistrez des variables, des alias ou `PATH`. La variable `PATH` indique au shell les dossiers où chercher les commandes.
2. Revenez au terminal, développez la barre d'outils et appuyez sur l'icône de profil en forme de terminal pour ouvrir **Appliquer les variables d'environnement**.
3. Choisissez le profil local ou distant à utiliser. Lorsque le message **Variables d'environnement appliquées** s’affiche, saisissez la commande.

Après un changement d'appareil, vérifiez que les chemins de la commande existent sur le nouvel appareil sélectionné.

<a id="faq-apk-backup-and-installation"></a>

### Où enregistrer ou installer un APK ?

Pour copier les fichiers d'installation d'une application, ouvrez ses détails et appuyez sur **Extraire cette application**. Pour installer un APK autonome, ouvrez-le dans le gestionnaire de fichiers du téléphone.

Toucher un APK dans adb toolbox affiche un message et ouvre le menu des actions sur le fichier. [Règles Google Play sur les autorisations d'installation](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Enregistrer les fichiers d'installation

1. Dans **Appareils**, sélectionnez l'appareil contenant l'application. Ouvrez **Applications**, puis les détails de celle-ci.
2. Appuyez sur **Extraire cette application**. Autorisez l'accès aux fichiers si nécessaire. Si aucun dossier n'est défini, choisissez-en un à la demande.
3. Lorsque le message **Enregistré avec succès** s’affiche, ouvrez le chemin indiqué dans le gestionnaire de fichiers du téléphone.

Les fichiers d'installation servent uniquement à installer l'application : ils ne contiennent ni conversations, ni comptes, ni réglages. Sauvegardez ces données séparément depuis l'application d'origine ou avec la sauvegarde Android. [Sauvegarder et restaurer les données Android](https://support.google.com/android/answer/2819582)

Certaines applications se composent de plusieurs APK ; n'en enregistrer qu'un ne permet pas forcément de les réinstaller. Dans ce cas, utilisez la boutique d'origine ou demandez à l'éditeur les fichiers d'installation complets adaptés à votre appareil. [À propos des Android App Bundles](https://developer.android.com/guide/app-bundle/)

#### Installer un APK autonome

1. Vérifiez la fiabilité de la source. Sur l'appareil cible, ouvrez l'APK dans le gestionnaire de fichiers Android.
2. Suivez les étapes de l'installateur Android. Si l'application est sur Google Play, vous pouvez aussi l'y installer.

<a id="faq-battery-simulation"></a>

### Que permet la simulation de batterie ?

La simulation modifie temporairement le niveau ou l'état de charge indiqué par Android. Par exemple, simulez un niveau faible pour vérifier l'avertissement de batterie faible. Elle ne modifie pas la charge réelle et ne démarre ni n'arrête la recharge.

1. Sélectionnez l'appareil, ouvrez **Batterie** et appuyez sur **Activer le mode de simulation de batterie**.
2. Réglez un niveau ou un état de charge simulé et observez la réaction d'Android.
3. Pour terminer, appuyez sur **Restaurer l'état réel de la batterie**. La page affiche à nouveau le niveau et l'état de charge réels.

<a id="faq-learn-adb"></a>

### Où apprendre à utiliser ADB ?

Commencez par le [guide officiel Android ADB](https://developer.android.com/tools/adb).

Il décrit les connexions Wi-Fi, la liste et la sélection des appareils, ainsi que les commandes shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Confidentialité et sécurité

<a id="faq-suspicious-device"></a>

### Que faire si je soupçonne un piratage, un logiciel malveillant ou une surveillance de mon téléphone ?

1. Contactez le fabricant du téléphone. Indiquez le modèle et vos observations pour l'aider à examiner l'appareil.
2. Si Google Play est installé, appuyez sur votre photo de profil, ouvrez **Play Protect → Paramètres** et activez l'analyse des applications. [Aide à la sécurité Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Vérifiez les mises à jour de sécurité dans les paramètres Android.
4. Si vous remarquez une connexion inconnue, utilisez un autre appareil de confiance pour consulter l'activité de sécurité et les appareils connectés au compte concerné. Pour un compte Google, ouvrez ses paramètres de sécurité.

Si vous ne pouvez pas vous connecter, suivez la procédure officielle de récupération du fournisseur du compte. [Sécuriser un compte Google](https://support.google.com/accounts/answer/6294825)

Si une réinitialisation d’usine est nécessaire, sauvegardez d’abord les données importantes. Vérifiez que vous pouvez ouvrir la sauvegarde et vous connecter au compte d’origine avant de procéder à la réinitialisation.

La réinitialisation d'usine efface les données locales. [Avant une réinitialisation](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### adb toolbox peut-il déverrouiller mon téléphone si j'ai oublié le code PIN, le schéma ou le mot de passe ?

adb toolbox ne peut ni récupérer ni contourner le code PIN, le schéma ou le mot de passe de verrouillage. Android le vérifie même avec l'action **Déverrouiller l'écran** de l'application.

Demandez au fabricant la procédure officielle pour votre modèle. [Aide au verrouillage Android](https://support.google.com/android/answer/7663172)

Si le fabricant recommande une réinitialisation, effectuez d'abord les vérifications ci-dessous. Elle efface les données locales et le téléphone peut demander de vérifier le compte déjà présent.

#### Avant la réinitialisation

1. Cherchez une sauvegarde antérieure. Certaines sauvegardes nécessitent aussi le code ou le mot de passe de verrouillage d'origine pour être restaurées.
2. Sur un autre appareil, vérifiez que vous pouvez vous connecter au compte déjà présent sur le téléphone.
3. Si vous avez récemment changé le mot de passe Google, Google recommande d'attendre 24 heures avant de réinitialiser le téléphone.
4. Après avoir vérifié la sauvegarde et le compte, décidez s’il faut réinitialiser le téléphone selon la procédure du fabricant. [Avant une réinitialisation](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Quelles données adb toolbox collecte-t-il ?

L'application enregistre des informations d'utilisation, par exemple les pages consultées, ainsi que des rapports de plantage et de blocage pour diagnostiquer les problèmes.

Ces services peuvent traiter l'adresse IP, le modèle, la version d'Android et celle de l'application. L'adresse IP peut servir à estimer votre localisation approximative.

Si vous envoyez des commentaires, le rapport contient votre saisie et les fichiers joints.

Consultez la [politique de confidentialité](https://nextaix.com/droidkit/privacy) pour connaître les données traitées par les services publicitaires et tiers, leurs usages et nos coordonnées.

<a id="faq-tracking-components"></a>

### Pourquoi un analyseur signale-t-il des composants de suivi ?

Les analyseurs classent parfois les composants publicitaires, d'analyse et de diagnostic comme des outils de suivi.

Les composants **publicitaires** chargent et affichent les annonces.

Les composants **d'analyse** indiquent comment les pages et fonctions sont utilisées.

Les composants **de diagnostic** aident à examiner les plantages, blocages et écrans qui ne répondent plus.

Pour en savoir plus sur les données traitées, consultez la [politique de confidentialité d'adb toolbox](https://nextaix.com/droidkit/privacy) et la [documentation Firebase sur les plantages et ANR](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### adb toolbox est-il un logiciel malveillant ?

adb toolbox est un outil de débogage permettant de gérer des appareils Android dont la connexion de débogage a été autorisée. En cas de doute sur la version installée, vérifiez sa provenance.

1. Ouvrez **Paramètres → Applications**, trouvez adb toolbox, puis **Informations sur l'application**. Cherchez la source d'installation ou **Détails de l'application**.
2. Comparez le développeur et les informations avec la [fiche officielle adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### adb toolbox peut-il surveiller le téléphone de quelqu'un ?

L'application ne propose pas de surveillance cachée. Obtenez l'accord du propriétaire avant de vous connecter, puis activez le débogage et autorisez la connexion sur son téléphone.

<a id="faq-unauthorized-access"></a>

### adb toolbox peut-il accéder sans autorisation à l'appareil de quelqu'un ?

adb toolbox ne contourne ni le verrouillage d'écran ni la vérification de compte. Le téléphone doit autoriser le débogage avant la connexion. Si vous avez oublié votre propre code, contactez le fabricant.
