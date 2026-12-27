# N1RC

**[English](#english) | [Français](#français)**

**[Support me with a coffee / M'offrir un café](https://ko-fi.com/christisback)**

## English

IRC chat with the look of the late 90s and the security of today. One file, nothing to install. In English and French.

![N1RC](images/en/chat.png)

**[Download N1RC.exe](https://github.com/christisback/N1RC/releases/latest/download/N1RC.exe)** (Windows, 64-bit)

### What it does

- **The old look**: grey windows, blue title bars, the Fixedsys font, colors, channels on the left and nicknames on the right. Yes, `/slap` still uses a large trout.
- **Always encrypted to the server**: N1RC refuses to connect without TLS.
- **End-to-end encrypted private messages** between two people using N1RC. The server can't read them, and a number lets you check that you are talking to the right person.
- **Color emojis** with a small picker next to your message.
- **Channel list** with search: double-click to join.
- **Account creation on Libera.Chat** from a simple window, with no commands to type.
- **Different sounds** for channel messages, your nickname, private messages, and joining or leaving.
- **No direct file transfers**: the old DCC tricks are blocked.
- **English and French**: N1RC follows the language of your Windows, and you can switch in the **Langue / Language** menu.
- **No conversation is saved** on your computer.

### Screenshots

A private conversation, with the number to compare:

![Private message](images/en/private.png)

The channel list:

![Channel list](images/en/channels.png)

### Getting started

1. Download **N1RC.exe** and open it.
2. Windows may show a blue warning, because the program is not signed by a paid certificate. Click **More info**, then **Run anyway**. To check your download first, compare its SHA-256 with the one on the [release page](https://github.com/christisback/N1RC/releases/latest).
3. Pick a nickname and a channel, then click **Connect**. Libera.Chat is already selected.
4. Type `/help` to see the commands.

To update, download the new version and replace the old file. Your settings are kept. In the program, **Help → Check for a new version** opens the download page.

### What is not protected

- Whoever runs the server can read the channels. They can also see who talks to whom, and when.
- Private messages to someone who does not use N1RC are not end-to-end encrypted. N1RC blocks them until you agree with `/plain`.
- On a public network, other people may be able to see your IP address.
- There is no forward secrecy: someone who steals your key from your computer could read old private messages they had intercepted.
- The encryption uses known building blocks (X25519, HKDF-SHA256, ChaCha20-Poly1305), but N1RC has not been audited by an outside expert. Don't rely on it if your safety is at stake.

### Found a problem?

Open an [issue](https://github.com/christisback/N1RC/issues). Don't paste a password or a private conversation in it.

### License

N1RC is free to use and share, but not to sell. The source code is not published. See [LICENSE](LICENSE.txt) and the [licenses of the components](THIRD_PARTY_LICENSES.txt).

### Support me with a coffee

N1RC is free. If you like it, you can [buy me a coffee on Ko-fi](https://ko-fi.com/christisback). Thank you!

<p align='center'><a href='https://ko-fi.com/christisback'><img src='images/tip_en.png' alt='Support me with a coffee on Ko-fi' width='450'></a></p>

---

## Français

Le chat IRC avec le look de la fin des années 90 et la sécurité d'aujourd'hui. Un seul fichier, rien à installer. En français et en anglais.

![N1RC](images/fr/chat.png)

**[Télécharger N1RC.exe](https://github.com/christisback/N1RC/releases/latest/download/N1RC.exe)** (Windows, 64 bits)

### Ce que ça fait

- **Le look d'époque** : fenêtres grises, barres bleues, police Fixedsys, couleurs, salons à gauche et pseudos à droite. Et oui, `/slap` donne encore une claque avec une grosse truite.
- **Toujours chiffré jusqu'au serveur** : N1RC refuse de se connecter sans TLS.
- **Messages privés chiffrés de bout en bout** entre deux personnes qui utilisent N1RC. Le serveur ne peut pas les lire, et un numéro permet de vérifier que tu parles à la bonne personne.
- **Des émojis en couleur**, avec un petit bouton à côté de ton message.
- **Liste des salons** avec recherche : double-clique pour entrer.
- **Création d'un compte Libera.Chat** dans une fenêtre simple, sans commande à taper.
- **Des sons différents** pour les salons, ton pseudo, les messages privés, et quand tu entres ou sors.
- **Aucun envoi de fichier direct** : les vieux pièges DCC sont bloqués.
- **Français et anglais** : N1RC suit la langue de ton Windows, et tu peux changer dans le menu **Langue / Language**.
- **Aucune conversation gardée** sur ton ordinateur.

### Photos

Une conversation privée, avec le numéro à comparer :

![Message privé](images/fr/private.png)

La liste des salons :

![Liste des salons](images/fr/channels.png)

### Pour commencer

1. Télécharge **N1RC.exe** et ouvre-le.
2. Windows peut afficher un avertissement bleu, parce que le programme n'est pas signé avec un certificat payant. Clique sur **Informations complémentaires**, puis **Exécuter quand même**. Pour vérifier ton fichier avant, compare son SHA-256 avec celui de la [page de téléchargement](https://github.com/christisback/N1RC/releases/latest).
3. Choisis un pseudo et un salon, puis clique sur **Connecter**. Libera.Chat est déjà choisi.
4. Écris `/aide` pour voir les commandes.

Pour mettre à jour, télécharge la nouvelle version et remplace l'ancien fichier. Tes réglages restent. Dans le programme, **Aide → Voir s'il y a une nouvelle version** ouvre la page de téléchargement.

### Ce qui n'est pas protégé

- La personne qui gère le serveur peut lire les salons. Elle voit aussi qui parle à qui, et quand.
- Un message privé à quelqu'un qui n'utilise pas N1RC n'est pas chiffré de bout en bout. N1RC le bloque jusqu'à ce que tu acceptes avec `/clair`.
- Sur un réseau public, les autres peuvent parfois voir ton adresse IP.
- Il n'y a pas de confidentialité persistante : si quelqu'un vole ta clé sur ton ordinateur, il pourrait lire d'anciens messages privés qu'il aurait interceptés.
- Le chiffrement utilise des méthodes connues (X25519, HKDF-SHA256, ChaCha20-Poly1305), mais aucun expert externe n'a vérifié N1RC. Ne compte pas dessus si ta sécurité est en jeu.

### Un problème?

Ouvre une [issue](https://github.com/christisback/N1RC/issues). N'y colle jamais de mot de passe ni de conversation privée.

### Licence

N1RC est gratuit à utiliser et à partager, mais pas à vendre. Le code source n'est pas publié. Voir la [licence](LICENSE.txt) et les [licences des composants](THIRD_PARTY_LICENSES.txt).

### M'offrir un café

N1RC est gratuit. Si tu l'aimes, tu peux [m'offrir un café sur Ko-fi](https://ko-fi.com/christisback). Merci!

<p align='center'><a href='https://ko-fi.com/christisback'><img src='images/tip_fr.png' alt="M'offrir un café sur Ko-fi" width='450'></a></p>
