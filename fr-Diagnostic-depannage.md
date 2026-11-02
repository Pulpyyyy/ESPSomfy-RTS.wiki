*[English version](Diagnostics-and-troubleshooting)*

# Diagnostic et dépannage

## La page Diagnostic

### Radio

La carte écoute en permanence, y compris vos télécommandes physiques, et tient des statistiques sur ce qu'elle entend.

![Page Diagnostic, onglet Radio](images/fr/diag-radio.png)

- **Fréquence actuelle**, **Télécommandes observées**, **Trames analysées**.
- **Plancher de bruit** : le niveau de fond, mesuré toutes les 10 s quand la radio est au repos. Il passe en rouge quand il dépasse son niveau habituel de 6 dB ou plus : quelque chose brouille à proximité (une alimentation, un écran, un autre appareil 433 MHz).
- **Liaison Wi-Fi de la carte** : signal Wi-Fi et reconnexions. Une liaison faible (−80 dBm ou moins, ou 5 reconnexions ou plus) est signalée, car la carte peut alors manquer des commandes de Home Assistant.
- **Tableau des équipements** : pour chaque télécommande entendue, son signal (*Bon* à partir de −65 dBm, *Moyen* à partir de −80 dBm, *Faible* en dessous), le nombre de trames et la dernière réception. Une pastille **dérive** signale un signal désormais inférieur de 8 dB ou plus à sa propre moyenne : antenne déplacée, nouvel obstacle, pile qui faiblit.
- **Recommandations** : pour chaque équipement, un nombre de répétitions déduit de la marge entre son signal et le bruit (2 quand la marge est large, jusqu'à 6 quand elle est faible, avec des conseils d'antenne). **Appliquer** l'écrit dans l'équipement.
- **Mesure guidée** : appuyez plusieurs fois sur une télécommande ; la médiane des niveaux est retenue (8 mesures au moins).
- **Depuis le dernier réglage radio** compare les statistiques avant et après votre dernier changement sur la page Radio, pour juger s'il a aidé.

### Journaux

Les trames reçues, une par ligne : clé, adresse, commande, code tournant, RSSI, bits, heure. **Copier** les place dans le presse-papiers, pour un signalement de problème par exemple.

![Page Diagnostic, onglet Journaux](images/fr/diag-logs.png)

### Carte

Puce, processeur, mémoire, flash, occupation du système de fichiers, durée de fonctionnement.

![Page Diagnostic, onglet Carte](images/fr/diag-board.png)

## Un volet ne réagit pas toujours

1. **Répétitions de l'ordre** : ouvrez l'équipement, onglet **Avancé**. En dessous de 2, des ordres se perdent, surtout quand plusieurs volets partent en même temps. Montez à 3 ou 4 pour les volets éloignés, ou appliquez les **Recommandations** de la page Diagnostic.
2. **Utilisez des groupes** pour les volets qui bougent ensemble : une seule commande de groupe les atteint tous à la fois.
3. **Niveau radio** : regardez le **tableau des équipements** de la page Diagnostic. Éloignez la carte ou son antenne du métal et des appareils électroniques.
4. **Fréquence** : Somfy RTS utilise 433,42 MHz. Un moteur en 433,92 MHz demande cette fréquence sur la page Radio ; un même émetteur-récepteur ne peut pas utiliser les deux à la fois.

## Réinitialisation par coupures de courant

Si vous ne pouvez plus joindre l'interface (mauvais réglages réseau, code oublié), la carte se réinitialise en coupant son alimentation plusieurs fois de suite.

**Un cycle** = brancher la carte, puis la débrancher **moins de 5 secondes** après. Le compte repart à zéro dès que la carte reste alimentée 5 secondes. Seules les vraies coupures de courant (ou le bouton EN / reset) comptent : un plantage ne compte pas.

- **Exactement 3 cycles**, puis laissez-la alimentée : réseau et mot de passe Wi-Fi effacés, DHCP réactivé, **sécurité désactivée**. Les équipements, les groupes et tous les autres réglages sont conservés. La carte ouvre ensuite son [point d'accès de secours](fr-Reglages-appareil#point-daccès-de-secours).
- **6 cycles ou plus**, puis laissez-la alimentée : **retour aux réglages d'usine**. Tous les réglages sont effacés (réseau, radio, MQTT, sécurité), ainsi que tous les équipements, groupes et pièces. Seuls les fichiers de l'interface restent.

4 ou 5 cycles ne font rien. Il n'y a pas de signal lumineux : comptez bien. Si l'interface est encore joignable, préférez une restauration depuis une sauvegarde.

## Envois de fichiers qui échouent

- **L'envoi bloque ou se termine par une réponse vide** alors que les pages s'affichent bien : si vous joignez la carte par un VPN, c'est presque toujours la MTU du chemin (les gros paquets sont jetés sans bruit). Baissez la MTU du tunnel (1380 par exemple), ou envoyez depuis le même réseau local que la carte.
- **« Ce fichier n'est pas un fichier ... valide »** : l'interface vérifie le contenu du fichier, pas son nom. Les fichiers de firmware sont `SomfyController.ino.<carte>.bin`, l'interface est `SomfyController.littlefs.bin`, une sauvegarde finit par `.backup`.
- **Taille refusée** : la carte compare l'image à la taille réelle de sa partition avant d'écrire. Vérifiez que l'image correspond à votre carte. Sur une carte restée à la table de partitions 2.x, voir [MIGRATION_fr.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION_fr.md).
- **Scripts** : quand la sécurité est active, les envois demandent l'en-tête `apikey`, et un en-tête `Origin` qui correspond à l'adresse de la carte (voir [Intégrations](fr-Integrations#authentification)).

## Signaler un problème

![La page À propos](images/fr/about.png)

**À propos › Signaler un problème** ouvre un nouveau ticket sur GitHub. Indiquez votre version de firmware (affichée dans **Appareil › Mises à jour et sauvegarde**), votre carte, et pour un problème radio, copiez les lignes utiles de **Diagnostic › Journaux**.
