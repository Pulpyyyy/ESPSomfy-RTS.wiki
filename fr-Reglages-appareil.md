*[English version](Device-settings)*

# Réglages de l'appareil

La section **Appareil** regroupe les réglages propres à la carte : **Réseau**, **Radio**, **Sécurité**, **Mises à jour et sauvegarde**, **Préférences**. Sur chaque page, une barre d'enregistrement apparaît dès qu'une valeur change.

## Réseau

### Connexion

![Page Réseau, onglet Connexion](images/fr/network.png)

![Réseaux trouvés par la recherche Wi-Fi](images/fr/network-scan.png)

- **Wi-Fi** : **Chercher un réseau Wi-Fi** liste les réseaux alentour (les plus forts en premier) ; touchez-en un pour remplir son nom, puis saisissez le mot de passe. Un mot de passe enregistré n'est plus jamais affiché : laissez le champ vide pour le garder.
- **Réseau Wi-Fi caché** : rejoint un réseau qui ne diffuse pas son nom. L'itinérance est alors désactivée.
- **Activer l'itinérance** : quand plusieurs bornes partagent le même nom, la carte passe sur une borne plus forte d'au moins 15 dB (vérifié toutes les 30 s, au plus un changement toutes les 10 min).
- **Ethernet** : pour les cartes filaires. Choisissez le **Type de carte** (WT32-ETH01, EST-PoE-32, ESP32-EVB, ESP32-POE, T-Internet POE, wESP32) ou réglez le PHY à la main. **Secours Wi-Fi** garde le Wi-Fi en réserve quand le câble est coupé. Enregistrer en mode Ethernet demande une confirmation : de mauvais réglages Ethernet peuvent rendre la carte injoignable.

Changer le type de connexion, les réglages Ethernet ou le réseau Wi-Fi redémarre la carte : l'interface le dit avant d'enregistrer, et rappelle qu'en cas d'échec la carte ouvre son réseau ESPSomfyRTS (192.168.4.1). Elle répond ensuite sur `http://espsomfyrts.local` (ou votre nom d'hôte) ou à l'adresse donnée par votre box.

### Adresse IP

DHCP par défaut. Désactivez-le pour fixer l'adresse, le masque, la passerelle et les DNS. Ces réglages s'appliquent après un **Redémarrer**.

![Page Réseau, onglet Adresse IP](images/fr/network-ip.png)

### Point d'accès de secours

Quand la carte n'a aucun réseau à rejoindre, elle ouvre son propre réseau Wi-Fi :

- **Nom** : le nom d'hôte, `ESPSomfyRTS` par défaut.
- **Mot de passe** : `espsomfy` (fixe et public, volontairement : il ne protège que l'accès à ce réseau ; l'interface reste protégée par votre PIN ou mot de passe).
- **Adresse** : `http://192.168.4.1`.

Il s'ouvre au premier démarrage, quand aucun réseau Wi-Fi n'est configuré, quand le câble est débranché en mode Ethernet seul, ou après 20 s sans connexion. Il se ferme une fois la carte connectée, si personne ne l'utilise.

## Radio

![La page Radio](images/fr/radio.png)

- Interrupteur **Radio** : allume l'émetteur-récepteur. S'il ne démarre pas, le menu Radio affiche une pastille *désactivé*.
- **Protocole** et **Bit** : les valeurs par défaut des nouveaux équipements (RTS, 56 bits).
- **Assignation GPIO** : choisissez votre carte, ses broches sont réglées pour vous. La liste dépend de la puce (ESP32, S2, S3, C3). Pour tout autre câblage, choisissez **Définir manuellement (utilisateur avancé)**, saisissez les six broches et confirmez que vous comprenez le risque (de mauvaises broches peuvent faire planter la carte au démarrage).
- **Fréquence de base** (433,42 MHz pour Somfy RTS ; le bouton **433,42 MHz** y revient d'un geste), **Largeur bande RX**, **Déviation de fréquence**, **Puissance d'émission (TX)** (jusqu'à 12 dBm, 10 par défaut). Les réglages enregistrés s'appliquent tout de suite, sans redémarrage.
- En bas de page, **Trames reçues** compte les trames entendues et **Dernier signal** donne la force de la dernière.
- **Rechercher la fréquence** cherche la fréquence d'une télécommande : lancez-le, puis appuyez plusieurs fois sur un bouton de la télécommande. Le graphique montre le signal en direct ; à la fin, **Définir la fréquence** recopie le résultat dans le curseur (enregistrez pour le garder).

| Carte | SCK | CSN | MOSI | MISO | TX (GDO0) | RX (GDO2) |
|---|---|---|---|---|---|---|
| ESP32 par défaut | 18 | 5 | 23 | 19 | 13 | 12 |
| ESP32-D1 mini | 18 | 5 | 23 | 19 | 21 | 22 |
| WT32-ETH01 | 14 | 12 | 15 | 4 | 2 | 35 |
| Olimex ESP32-PoE/EVB | 14 | 13 | 15 | 16 | 4 | 36 |
| LilyGO T-Internet POE | 14 | 12 | 15 | 16 | 4 | 35 |
| wESP POE | 18 | 5 | 13 | 32 | 4 | 39 |
| ESP-PoE-32 | 14 | 5 | 13 | 32 | 2 | 35 |
| ESP32s3 Mini | 7 | 6 | 9 | 8 | 3 | 4 |
| XIAO-ESP32-C3 | 8 | 6 | 10 | 9 | 3 | 4 |

> **ESP-PoE-32 (EST-PoE-32 d'Everything Smart), versions précédentes** : le préréglage utilisait GPIO 4 pour TX. Il utilise désormais GPIO 2, comme dans le [guide de câblage du projet d'origine](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Simple-ESPSomfy-RTS-device). Si votre carte a été réglée avec ce préréglage, la page Radio l'affiche maintenant en **manuel** avec vos vraies broches : rien ne change tant que vous ne choisissez pas. Si votre module est câblé sur GPIO 4, gardez le réglage manuel ; s'il est câblé sur GPIO 2, resélectionnez le préréglage.

Pour le câblage et le montage du matériel, voir [Mise en route](fr-Mise-en-route#matériel).

## Sécurité

![La page Sécurité avec un code PIN](images/fr/security.png)

**Type de sécurité** :

- **Aucun** : n'importe qui sur votre réseau peut utiliser la carte.
- **Code PIN** : 4 chiffres. L'écran de connexion valide au quatrième chiffre.
- **Mot de passe** : nom d'utilisateur et mot de passe (32 caractères au plus chacun).

**Ne protéger que la configuration** : le pilotage (Accueil, Home Assistant, commandes de l'API) reste ouvert, seuls les réglages demandent le code. Sans cette option, tout le demande.

L'enregistrement demande une confirmation : si vous oubliez le code, le seul retour possible est une [réinitialisation par coupures de courant](fr-Diagnostic-depannage#réinitialisation-par-coupures-de-courant). Après 5 essais erronés, chaque nouvel essai attend un peu plus, jusqu'à 5 minutes.

## Mises à jour et sauvegarde

![La page Mises à jour et sauvegarde](images/fr/updates.png)

### Mise à jour GitHub

**Github mise à jour** indique si une version plus récente existe (« Pas encore vérifié » tant que la carte n'a pas regardé). Un appui ouvre la fenêtre de mise à jour, qui vérifie à nouveau sur GitHub. **Version à installer** s'ouvre sur la version proposée ; choisir la version installée la **réinstalle**, choisir une version plus ancienne affiche **Revenir à …** avec un avertissement, et les pré-versions sont marquées « bêta ». Vos volets, pièces, groupes, télécommandes et réglages sont conservés. Sur un ordinateur, une sauvegarde est téléchargée automatiquement avant le début de la mise à jour.

La carte installe au démarrage : elle redémarre, télécharge et installe le firmware puis les fichiers de l'interface en ayant tout arrêté, puis redémarre sur la nouvelle version. Son interface est injoignable pendant 1 à 3 minutes ; la fenêtre de mise à jour suit les étapes et recharge la page à la fin. Si l'installation échoue trois fois de suite, la carte revient sur sa version actuelle et la fenêtre le signale.

Si un nouveau firmware ne démarre pas correctement (il doit tourner 60 s en 3 démarrages au plus), la carte revient d'elle-même à la version précédente.

**Action manuelle requise** signifie que la carte utilise encore l'ancienne table de partitions (versions 2.x) : les images actuelles n'y tiennent pas, un flash USB unique est nécessaire. Voir [MIGRATION_fr.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION_fr.md).

### Mise à jour manuelle

**Mise à jour du firmware** et **Mise à jour de l'interface (LittleFS)** envoient des fichiers téléchargés sur la [page des versions](https://github.com/Pulpyyyy/ESPSomfy-RTS/releases) : `SomfyController.ino.<carte>.bin` pour le firmware, `SomfyController.littlefs.bin` pour l'interface. La carte vérifie le contenu du fichier (pas son nom) et sa taille avant d'écrire quoi que ce soit. **Recharger l'interface** sert après une mise à jour, si l'affichage semble ancien.

La fenêtre **Mise à jour de l'interface (LittleFS)** propose aussi **Réinstaller l'interface depuis GitHub** : sans fichier, la carte redémarre, télécharge l'interface qui correspond à son firmware, puis redémarre. Si l'interface et le firmware ne sont pas de la même version, le bouton de mise à jour GitHub le signale et renvoie vers cette fenêtre.

### Sauvegarde et restauration

![Les options de restauration](images/fr/restore.png)

**Sauvegarder** télécharge un fichier `.backup` : équipements, pièces, groupes, télécommandes liées, répéteurs, codes tournants, et réglages de la carte. **Les mots de passe Wi-Fi et MQTT n'y figurent pas.**

**Restaurer le système** demande le fichier et ce qu'il faut restaurer, puis confirme ce qui sera remplacé ; sur ordinateur, une sauvegarde de la configuration actuelle est d'abord téléchargée :

| Option | Par défaut |
|---|---|
| Restaurer équipements et groupes | cochée |
| Restaurer répéteurs | décochée |
| Restaurer paramètres système (nom d'hôte, heure, langue, couleur, préréglages...) | décochée |
| Restaurer paramètres réseau (Ethernet seulement si on restaure sur la même carte) | décochée |
| Restaurer paramètres MQTT | décochée |
| Restaurer paramètres radio | décochée |

La carte redémarre après une restauration. Les sauvegardes du projet d'origine et des forks 2.x sont acceptées ; les réglages radio d'une sauvegarde du projet d'origine (2.4.x) ou du fork cjkas ne sont pas repris : réglez à nouveau la radio sur la page Radio. Après une restauration, vérifiez les **répétitions de l'ordre** de vos équipements (voir [Équipements](fr-Volets#avancé)) : une ancienne sauvegarde peut ramener 0, et les volets ratent alors des ordres.

## Préférences

![La page Préférences](images/fr/preferences.png)

![L'interface en mode sombre](images/fr/home-dark.png)

- **Carte, langue et heure** : **Nom d'hôte** (lettres, chiffres et `-`, 31 caractères au plus), **Fuseau horaire**, **Langue** (English, Français, Deutsch, Español : la page se recharge), **Serveur NTP** (`pool.ntp.org`).
- **Découverte et mises à jour** : **Diffusion uPnP (SSDP)** fait apparaître la carte dans le dossier Réseau de Windows et dans les outils UPnP (Home Assistant la trouve aussi par mDNS) ; **Mises à jour** : vérifie une fois par jour si une nouvelle version existe (une heure plus tard après un échec). Une carte en version stable ne se voit proposer que des versions stables ; à partir de la v4.2.0-beta.5, une carte qui tourne déjà sur une pré-version se voit aussi proposer les pré-versions plus récentes.
- **Apparence** : **Mode d'affichage** (auto, sombre, clair : retenu par ce navigateur seulement) et **Couleur** : quatre couleurs travaillées, la palette de Home Assistant, ou n'importe quelle couleur (**Autre couleur**) ; l'interface ajuste le contraste pour que le texte reste lisible.

### Préréglages de position

Les puces du [panneau de position](fr-Pilotage#le-panneau-de-position), communes à tous les volets : 0, 25, 50, 75 et 100 par défaut, de 1 à 6 valeurs entières entre 0 et 100. 0 s'affiche *Fermé*, 100 *Ouvert*, et **★ My** est toujours ajouté. **Valeurs par défaut** rétablit la liste d'origine.

**Redémarrer** se trouve dans le menu, et sur la page Réseau.
