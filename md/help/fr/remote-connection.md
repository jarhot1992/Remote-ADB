<a id="tutorial-remote-connection"></a>

# Connecter un autre téléphone ou une tablette

Connectez un autre téléphone ou une tablette Android en Wi-Fi avec adb toolbox. Relevez son code et ses ports pour la première association, ou reconnectez-vous si l’association reste valide.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Activer le débogage sans fil sous Android 11 ou version ultérieure](#section-1)
- [Saisir les informations d'association et se connecter](#section-2)
  - [Reconnecter un appareil déjà associé](#already-paired)
- [Activer le débogage sans fil depuis un ordinateur (Android 5.0 ou version ultérieure)](#section-3)
- [Confirmer la connexion](#connection-check)

Activez d'abord le débogage sur le téléphone ou la tablette Android cible. Sur votre téléphone, connectez-vous à cet appareil en Wi-Fi dans adb toolbox. Quand l’appareil affiche **Connecté**, appuyez sur l’engrenage à côté de son nom et choisissez **Sélectionner cet appareil**.

Si l'autre appareil propose le **Débogage sans fil**, [connectez-vous avec un code](#section-1). Sinon, ou pour utiliser un ordinateur, consultez [l'activation depuis un ordinateur](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Avant de commencer

- Connectez les deux appareils au même Wi-Fi. Les réseaux invités peuvent bloquer les communications entre appareils.
- Sur l'autre appareil, ouvrez **Paramètres → À propos du téléphone** ou **À propos de la tablette** pour vérifier la version d'Android et la présence du **Débogage sans fil**.

Les écrans de réglages peuvent varier selon la version du système. Pour l'adresse IP, les ports et le code d'association, utilisez les informations affichées sur l'appareil à connecter.

<a id="section-1"></a>

## Activer le débogage sans fil sous Android 11 ou version ultérieure

1. Sur l'autre téléphone ou tablette, ouvrez les Paramètres, puis **À propos du téléphone** ou **À propos de la tablette**.

   ![Sur le téléphone cible, ouvrez À propos du téléphone.](../assets/tutorials/t1.webp)

   Sur le téléphone cible, ouvrez À propos du téléphone.

2. Appuyez plusieurs fois sur **Numéro de version** ou **Numéro de build** jusqu’à l’activation des options pour les développeurs.

   ![Appuyez plusieurs fois sur le numéro de build.](../assets/tutorials/t2.webp)

   Appuyez plusieurs fois sur le numéro de build.

3. Revenez aux Paramètres et ouvrez **Options pour les développeurs**. Sinon, utilisez la recherche.

   ![Ouvrez Developer options (options pour les développeurs).](../assets/tutorials/t3.webp)

   Ouvrez Developer options (options pour les développeurs).

4. Ouvrez **Débogage sans fil**. Activez aussi le **Débogage USB** si le téléphone le demande.

   ![Le débogage USB et le débogage sans fil se trouvent dans les options développeur.](../assets/tutorials/t4.webp)

   Le débogage USB et le débogage sans fil se trouvent dans les options développeur.

5. Activez le débogage sans fil. Relevez l'adresse IP et le port de connexion sur son écran principal.

   ![La rubrique IP address & Port (adresse IP et port) affiche les informations à utiliser pour la connexion.](../assets/tutorials/t5.webp)

   La rubrique IP address & Port (adresse IP et port) affiche les informations à utiliser pour la connexion.


<a id="section-2"></a>

## Saisir les informations d'association et se connecter


### Première association ou association devenue invalide

1. Sur l'autre téléphone ou tablette, appuyez sur **Associer l'appareil avec un code d'association**. Relevez le port et le code, et gardez la fenêtre ouverte.

2. Sur votre téléphone, ouvrez adb toolbox, puis **Appareils → Ajouter un nouvel appareil**.

3. Choisissez **Connexion à distance** et **Méthode universelle**, puis **Continuer**.

4. Activez **Code d'appairage** et désactivez **Activer TCP/IP 5555 (recommandé)**. Utilisez le port de connexion relevé.

5. Dans adb toolbox sur votre téléphone, saisissez l'adresse IP et le **Numéro de port de connexion** de l'écran **Débogage sans fil** de l'autre appareil. Saisissez ensuite le **Numéro de port d'appariement** et le code à six chiffres de sa fenêtre d’association. Gardez cette fenêtre ouverte pendant la saisie.

   ![Utilisez le port de connexion de l'écran principal et le port d'association de la fenêtre d’association.](../assets/tutorials/t9.webp)

   Utilisez le port de connexion de l'écran principal et le port d'association de la fenêtre d’association.

6. Sur votre téléphone, appuyez sur **Appairer** et attendez le message **Appareil appairé. Vous pouvez maintenant vous connecter.**, puis appuyez sur **Connecter** sur le même écran.

   Si l'association échoue, [rouvrez la fenêtre pour obtenir un nouveau code](device-debugging-restrictions.md#pairing-code-fails).

7. Revenez à **Appareils** et vérifiez l'état **Connecté**. Si l’appareil est seulement associé, consultez [la reconnexion d'un appareil associé](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Reconnecter un appareil déjà associé

1. Sur l'écran principal **Débogage sans fil** de l'autre appareil, relevez son adresse IP et son port actuels.

2. Dans adb toolbox, choisissez **Ajouter un nouvel appareil → Connexion à distance → Méthode universelle → Continuer**.

3. Gardez **Code d'appairage** activé et désactivez **Activer TCP/IP 5555 (recommandé)**. Saisissez l'adresse IP et le port de connexion, sans nouveau code d'association.

4. Appuyez sur **Connecter**. En cas de `unauthorized`, suivez les [étapes d'autorisation ADB](FAQ.md#faq-unauthorized-device) avant une nouvelle association.


- Après un changement de Wi-Fi ou un redémarrage de l'autre appareil, reconnectez-vous avec [l'adresse et le port actuels](device-debugging-restrictions.md#adb-reconnect-after-network).
- Si l'appareil est non autorisé, consultez [la procédure d'autorisation](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Activer le débogage sans fil depuis un ordinateur (Android 5.0 ou version ultérieure)

1. Cette méthode fonctionne aussi sur les téléphones sous Android 11 ou version ultérieure compatibles avec ADB. Préparez un câble USB de données, puis suivez [le guide d'activation du débogage sans fil](open-wireless-debugging.md) pour télécharger l'application de bureau, autoriser la connexion et activer le débogage. Revenez ensuite dans adb toolbox pour vous connecter. Il n'est pas nécessaire d'installer ADB séparément ni de saisir des commandes.


[Guides](open-wireless-debugging.md)


<a id="connection-check"></a>

## Confirmer la connexion

1. Dans **Appareils**, trouvez le téléphone ou la tablette que vous venez de connecter.
2. Appuyez sur l'engrenage de l'appareil, puis sur **Sélectionner cet appareil**. Attendez le message **Appareil sélectionné** avant d'ouvrir un outil.
3. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de cet appareil. Si son terminal est déjà ouvert, passez à son onglet. Saisissez `pwd` et envoyez la commande. Un chemin de dossier, même simplement `/`, indique que le terminal de cet appareil répond.
4. Si la commande ne renvoie rien, consultez [le dépannage des commandes ADB](FAQ.md#faq-command-not-working).
5. Pour regarder une vidéo de l'autre appareil, [trouvez-la dans Fichiers de l'appareil et lisez-la dans votre navigateur](FAQ.md#faq-photos-and-videos), sans téléchargement préalable.

### Si la connexion échoue

#### L'appareil ne se connecte plus après réactivation du débogage sans fil

1. Relevez à nouveau le port sur l'écran principal **Débogage sans fil**. Il peut avoir changé.
2. Saisissez le port actuel dans adb toolbox et appuyez sur **Connecter**. Si l'association est encore valide, inutile de la refaire.

#### La connexion sans fil configurée par ordinateur cesse de fonctionner après le redémarrage du téléphone

1. Rebranchez le téléphone à l'ordinateur avec un câble USB de données.
2. Sur l'ordinateur, rouvrez [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Autorisez le débogage sur le téléphone, sélectionnez-le dans l'application de bureau et cliquez sur **Enable wireless debugging**.
