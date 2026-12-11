<a id="tutorial-local-connection"></a>

# Connecter votre propre téléphone

Vous pouvez effectuer l’association directement sur votre téléphone s’il fonctionne sous Android 11 ou version ultérieure et prend en charge le débogage sans fil. Découvrez comment saisir le code depuis la notification, vous connecter, sélectionner l'appareil et vous reconnecter après une déconnexion.

[README](../../../README.md) · [Centre d’aide](README.md) · [Questions fréquentes](FAQ.md) · [Guides](tutorials.md) · [Languages](../README.md)

## Sommaire du guide

- [Avant de commencer](#preparation-title)
- [Activer le débogage sans fil](#section-1)
- [Saisir le code d'association](#section-2)
- [Facultatif : utiliser un port fixe lors de l'association](#tcpip-on-pairing)
- [Facultatif : définir un port fixe sur un appareil connecté](#tcpip-connected-device)
- [Se reconnecter après un redémarrage](#tcpip-reconnect)
- [Confirmer la connexion](#connection-check)

Si votre téléphone fonctionne sous Android 11 ou version ultérieure et propose le **Débogage sans fil**, vous pouvez l'associer et le connecter sans ordinateur. Dès qu'il affiche **Connecté** dans adb toolbox, sélectionnez-le avant d'exécuter une commande ou d'ouvrir un outil.

Si le réglage est absent ou si vous préférez un ordinateur, consultez [l'activation du débogage sans fil depuis un ordinateur](open-wireless-debugging.md). Pour conserver le même port entre les connexions, suivez les étapes ci-dessous concernant le port fixe.

<a id="preparation-title"></a>

## Avant de commencer

- Votre téléphone doit fonctionner sous Android 11 ou version ultérieure et proposer le **Débogage sans fil**.
- Connectez votre téléphone au Wi-Fi.
- Autorisez les notifications d'adb toolbox pour saisir le code depuis le volet des notifications.

Les écrans de réglages peuvent varier selon la version du système. Pour l'adresse IP, les ports et le code d'association, utilisez les informations affichées sur l'appareil à connecter.

<a id="section-1"></a>

## Activer le débogage sans fil

1. Dans les paramètres du téléphone, ouvrez **À propos du téléphone**.

   ![Trouvez À propos du téléphone dans les Paramètres.](../assets/tutorials/t1.webp)

   Trouvez À propos du téléphone dans les Paramètres.

2. Trouvez **Numéro de version** ou **Numéro de build**, puis appuyez dessus plusieurs fois jusqu’au message confirmant l’activation des options pour les développeurs.

   ![Appuyez plusieurs fois sur Build number (numéro de build) dans la capture.](../assets/tutorials/t2.webp)

   Appuyez plusieurs fois sur Build number (numéro de build) dans la capture.

3. Revenez à **Paramètres → Système → Options pour les développeurs**. Si l'option est absente de **Système**, cherchez-la dans les Paramètres.

   ![Ouvrez Developer options (options pour les développeurs).](../assets/tutorials/t3.webp)

   Ouvrez Developer options (options pour les développeurs).

4. Si le téléphone demande d'activer le **Débogage USB** ou **Autoriser le débogage ADB en mode charge uniquement**, faites-le d'abord. Activez ensuite le débogage sans fil.

   ![Trouvez le réglage du débogage USB dans la section de débogage.](../assets/tutorials/t4.webp)

   Trouvez le réglage du débogage USB dans la section de débogage.

5. Ouvrez **Débogage sans fil** et activez-le.

   ![Activez Wireless debugging (débogage sans fil).](../assets/tutorials/t5.webp)

   Activez Wireless debugging (débogage sans fil).


<a id="section-2"></a>

## Saisir le code d'association

1. Dans adb toolbox, ouvrez **Appareils** et appuyez sur **Ajouter un nouvel appareil**.

2. Choisissez **Connexion locale** et **Shizuku**, puis **Continuer**.

3. Appuyez sur **Connecter** sur l'écran de configuration. **Activer TCP/IP 5555 (recommandé)** est activé par défaut. Après l'association et la connexion, l'application essaiera d'utiliser le port fixe 5555.

4. Si l'application demande l'accès au réseau local, appuyez sur **Autoriser l'accès** et acceptez la demande Android. La configuration reprend au retour dans adb toolbox, sans appuyer à nouveau sur **Connecter**.

5. Si adb toolbox affiche **Autoriser les notifications**, appuyez sur **OK**, puis **Autoriser** dans la demande Android. Revenez à l’écran de configuration, puis appuyez à nouveau sur **Connecter**.

6. Dans les instructions d'association, appuyez sur **OK** pour ouvrir les réglages de débogage sans fil du téléphone.

7. Appuyez sur **Associer l'appareil avec un code d'association** et gardez la fenêtre ouverte.

   ![Le nombre à six chiffres est le code d'association.](../assets/tutorials/t6.webp)

   Le nombre à six chiffres est le code d'association.

8. Déroulez le volet des notifications et développez la notification **Appairage sans fil** d'adb toolbox. Appuyez sur **Saisir le code d'appairage**, saisissez les six chiffres et appuyez sur l'icône d'envoi.

   Si la notification est absente, consultez [Code d'association visible, notification absente](device-debugging-restrictions.md#pairing-notification-missing). Si l’association échoue dès la saisie du code, [obtenez un nouveau code](device-debugging-restrictions.md#pairing-code-fails).

   ![Saisissez le code dans la notification, puis appuyez sur l'icône d'envoi.](../assets/tutorials/t7.webp)

   Saisissez le code dans la notification, puis appuyez sur l'icône d'envoi.

9. Lorsque le message **Appairage réussi** s’affiche, revenez à **Appareils** dans adb toolbox et attendez l'état **Connecté** pour ce téléphone.

   Si l’association a réussi mais que la connexion échoue, suivez les étapes sous [Confirmer la connexion](#connection-check), selon le mode affiché sur la page des appareils.

10. Appuyez sur l'engrenage du téléphone et choisissez **Sélectionner cet appareil**. Lorsque le message **Appareil sélectionné** s’affiche, [exécutez une commande](#connection-check) pour vérifier la connexion.


<a id="tcpip-on-pairing"></a>

## Facultatif : utiliser un port fixe lors de l'association

1. Dans **Appareils**, appuyez sur **Ajouter un nouvel appareil**, puis **Connexion locale → Shizuku → Continuer**.

2. Sur l’écran de configuration, vérifiez que **Activer TCP/IP 5555 (recommandé)** est activé. Cette option est activée par défaut.

3. Appuyez sur **Connecter** et suivez les [étapes d'association par notification](#section-2). Après connexion, l'application essaiera de passer au port fixe.


- Une fois le port fixé à 5555, vous pouvez le réutiliser à la prochaine connexion. Il faut généralement le réactiver après un redémarrage du téléphone. Cette option est activée par défaut dans le guide d'association par notification.

<a id="tcpip-connected-device"></a>

## Facultatif : définir un port fixe sur un appareil connecté

1. Dans **Appareils**, trouvez l'appareil à configurer, appuyez sur l'engrenage à droite et choisissez **Sélectionner cet appareil**.

2. Rouvrez ce menu et appuyez sur **Activer/réinitialiser le port de débogage TCP/IP**.

3. Saisissez `5555` comme port et confirmez.

4. Attendez la reconnexion automatique d'adb toolbox.

5. Lorsque l’état **Connecté** s’affiche, ouvrez le menu de l'engrenage et choisissez à nouveau **Sélectionner cet appareil**.


<a id="tcpip-reconnect"></a>

## Se reconnecter après un redémarrage

1. Si vous utilisiez le port fixe 5555, il faut généralement le réactiver après un redémarrage. Avec le débogage sans fil, suivez les [étapes d'association par notification](#section-2). Vous pouvez aussi brancher le téléphone par USB et suivre les [étapes sur ordinateur](open-wireless-debugging.md#run-tool).

2. Si le passage au port fixe échoue, désactivez **Activer TCP/IP 5555 (recommandé)** et suivez les [étapes d'association par notification](#section-2). Gardez le Wi-Fi et le débogage sans fil activés et utilisez le port actuel de l'écran principal.

   ![Dans IP address & Port (adresse IP et port), le nombre après les deux-points est le port de connexion.](../assets/tutorials/t21.webp)

   Dans IP address & Port (adresse IP et port), le nombre après les deux-points est le port de connexion.


<a id="connection-check"></a>

## Confirmer la connexion

1. Ouvrez **Terminal**. Dans **Liste des appareils**, appuyez sur la carte du terminal portant le nom de cet appareil. Si son terminal est déjà ouvert, passez à son onglet. Saisissez `pwd` et envoyez la commande. Un chemin de dossier, même simplement `/`, indique que le terminal de cet appareil répond.
2. Si la commande ne renvoie rien, consultez [le dépannage des commandes ADB](FAQ.md#faq-command-not-working).

### Si la connexion échoue

#### La page Appareils affiche « Mode d'appairage »

1. Gardez le Wi-Fi et le débogage sans fil activés. Relevez l'adresse IP et le port sur l'écran principal du débogage sans fil.
2. Dans adb toolbox, choisissez **Ajouter un nouvel appareil → Connexion locale → Méthode universelle → Continuer**.
3. Gardez **Code d'appairage** activé et désactivez **Activer TCP/IP 5555 (recommandé)**. L'association existante reste utilisée ; ne saisissez pas de code.
4. Saisissez l'adresse IP et le port de connexion, puis **Connecter**. Vous pouvez ignorer **Appairer**.
5. Si `unauthorized` apparaît, consultez les [étapes d'autorisation ADB](FAQ.md#faq-unauthorized-device), puis [saisissez un nouveau code](#section-2).

#### La page Appareils affiche « Mode sans fil TCP/IP » sur le port 5555

1. Dans **Appareils**, appuyez sur **Ajouter un nouvel appareil**, puis **Connexion locale → Méthode universelle → Continuer**.
2. Désactivez **Code d'appairage**.
3. Utilisez `127.0.0.1` comme adresse IP et `5555` comme port de connexion.
4. Appuyez sur **Connecter**.

#### Le passage à TCP/IP 5555 échoue

1. Revenez à la configuration Shizuku et désactivez **Activer TCP/IP 5555 (recommandé)**.
2. Gardez le Wi-Fi et le débogage sans fil activés, puis suivez [Saisir le code d'association](#section-2).

#### L'application ne se reconnecte pas après la définition d'un port fixe

1. Appuyez sur **Ajouter un nouvel appareil**. Choisissez **Connexion locale** pour votre téléphone ou **Connexion à distance** pour un autre appareil.
2. Choisissez **Méthode universelle**, **Continuer**, puis désactivez **Code d'appairage**.
3. Pour votre téléphone, saisissez `127.0.0.1`. Pour un autre appareil, utilisez l'adresse IP de ses paramètres Wi-Fi.
4. Saisissez `5555` comme port, puis appuyez sur **Connecter**.
