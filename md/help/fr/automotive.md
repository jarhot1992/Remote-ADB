<a id="tutorial-automotive"></a>

# Connecter le système Android de votre véhicule

Connectez le système Android du véhicule au point d'accès du téléphone s'il prend en charge le débogage ADB par réseau. Renseignez ses informations de connexion dans adb toolbox, sélectionnez-le, puis vérifiez la connexion dans le terminal.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Connecter le système embarqué au point d'accès du téléphone](#section-1)
- [Activer le débogage et se connecter](#section-2)
- [Confirmer la connexion](#connection-check)

Stationnez le véhicule avant de commencer. Si son système Android prend en charge le débogage réseau, connectez-le au point d'accès du téléphone, puis connectez-le et sélectionnez-le dans adb toolbox. Un chemin de dossier renvoyé dans **Terminal** confirme la connexion.

<a id="preparation-title"></a>

## Avant de commencer

- Vérifiez d'abord dans les instructions du constructeur que le système embarqué prend en charge le débogage réseau. S'il ne propose que le **Débogage USB**, demandez au constructeur si une connexion réseau est possible.
- Une fois le système embarqué connecté au point d'accès, activez aussi le débogage sur ce système.
- Si le système embarqué fournit un code d'association, relevez-y l'adresse, les ports et le code, puis renseignez-les sur le téléphone en suivant les [étapes d'association manuelle](remote-connection.md#section-2). Si le constructeur indique qu'une connexion directe par adresse IP et port est possible, suivez les étapes ci-dessous.

Les écrans de réglages peuvent varier selon la version du système. Pour l'adresse IP, les ports et le code d'association, utilisez les informations affichées sur l'appareil à connecter.

<a id="section-1"></a>

## Connecter le système embarqué au point d'accès du téléphone

1. Activez le point d'accès Wi-Fi de votre téléphone.

2. Dans les paramètres réseau du système embarqué, sélectionnez le point d'accès du téléphone, saisissez le mot de passe et connectez-vous.


<a id="section-2"></a>

## Activer le débogage et se connecter

1. Suivez les instructions du fabricant pour activer le débogage réseau permettant une connexion directe.

2. Une fois le système embarqué connecté au point d'accès du téléphone, relevez son adresse IP dans ses paramètres réseau. Utilisez le port indiqué dans ses réglages ou par le constructeur ; la valeur courante est 5555.

3. Dans adb toolbox, ouvrez **Appareils → Ajouter un nouvel appareil**, puis **Connexion à distance → Méthode universelle → Continuer**.

4. Dans adb toolbox, désactivez **Code d'appairage**.

5. Saisissez l'adresse IP et le port de connexion du système embarqué.

   ![Saisissez l'adresse IP et le port de connexion du système embarqué.](../assets/tutorials/t20.webp)

   Saisissez l'adresse IP et le port de connexion du système embarqué.

6. Appuyez sur **Connecter**.

7. Si le système embarqué affiche une demande d'autorisation de débogage, choisissez **Autoriser** sur ce système.

   Si la connexion échoue encore, vérifiez que le système embarqué est toujours connecté au point d'accès du téléphone, puis contrôlez son adresse IP actuelle et le port indiqué par le constructeur. En cas d'autorisation insuffisante, demandez au constructeur ou à l'administrateur si ce modèle autorise le débogage.


### Les options développeur du système embarqué restent inaccessibles après plusieurs pressions sur le numéro de build

Certains véhicules sous Android Automotive OS nécessitent une autorisation du fabricant pour accéder aux options développeur.

1. Vérifiez dans les instructions du fabricant si les options développeur ou ADB sont restreints sur votre modèle.
2. Si le débogage de ce système embarqué est réservé au personnel autorisé, demandez au constructeur ou à un prestataire agréé comment obtenir de l’aide.

- [Documentation Android Automotive sur le débogage soumis à l’autorisation du constructeur](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Confirmer la connexion

1. Dans adb toolbox, revenez à **Appareils** et vérifiez que le système embarqué affiche **Connecté**.
2. Appuyez sur son engrenage et choisissez **Sélectionner cet appareil**. Attendez le message **Appareil sélectionné**.
3. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de cet appareil. Si son terminal est déjà ouvert, passez à son onglet. Saisissez `pwd` et envoyez la commande. Un chemin de dossier, même simplement `/`, indique que le terminal de cet appareil répond.
4. Si la commande ne renvoie rien, consultez [le dépannage des commandes ADB](FAQ.md#faq-command-not-working).
