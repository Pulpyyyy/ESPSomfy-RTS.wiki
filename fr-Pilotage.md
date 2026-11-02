*[English version](Daily-control)*

# Pilotage au quotidien

Tout ce qu'il faut pour bouger vos volets tient sur une page : **Pilotage › Accueil**. C'est elle qui s'ouvre par défaut.

## La page en un coup d'œil

![La page Accueil sur un ordinateur](images/fr/home.png)

<img src="images/fr/home-phone.png" width="320" alt="La page Accueil sur un téléphone">

- **Ligne de résumé** : combien d'équipements, et combien sont ouverts (« tout fermé », « 1 ouvert », « 3 ouverts »...).
- **Puces de pièces** : **Toutes**, puis une puce par pièce avec son nombre d'équipements. Touchez une puce pour n'afficher que cette pièce. Les puces n'apparaissent qu'une fois des pièces créées. Sur un téléphone, elles tiennent sur une ligne et défilent de côté.
- **Groupes** : une tuile par groupe, au-dessus des pièces, quand vous avez des groupes.
- **Une section par pièce**, dans l'ordre de vos pièces. Les équipements sans pièce viennent en dernier, sous **Sans pièce**.

Quand une pièce compte au moins deux volets, son titre propose **Tout ouvrir** et **Tout fermer**. Ces boutons envoient un ordre à chaque volet, store ou rideau de la pièce. Ils ne bougent jamais les portes de garage, portails ni contacts secs.

## Une tuile d'équipement

Le grand chiffre est l'**ouverture en pourcentage** : 100 % = complètement ouvert, 0 % = complètement fermé. Pour un store à inclinaison seule, c'est l'inclinaison. En dessous, l'état : *Monte*, *Descend*, *vers 40 %*, *Position My*, *Entrouvert*, *Ouvert*, *Fermé*. Des pastilles soleil et vent s'affichent si l'équipement a un capteur solaire.

Les boutons :

| Bouton | Appui court | Appui maintenu 2 s |
|---|---|---|
| **Monter** / **Descendre** | déplace le volet | incline les lames (volets à lames orientables uniquement) |
| **My** | va à la position My (favorite) | ouvre le panneau de position sur l'onglet My |
| **Stop** | le bouton My devient Stop pendant que le volet ou ses lames bougent : il les arrête | |
| **Actionner** | équipements à un bouton (garage, portail, contact sec) : envoie leur unique commande | |

Sous My, la tuile affiche la position My enregistrée, ou un tiret s'il n'y en a pas. L'**étoile** ouvre directement le panneau de position sur l'onglet My.

Un appui maintenu est annulé si vous faites glisser le doigt ou faites défiler la page : faire défiler ne bouge jamais un volet.

## Le panneau de position

Touchez le dessin du volet sur une tuile pour l'ouvrir. Il a deux onglets.

### Aller à

![Panneau de position, onglet Aller à](images/fr/pos-goto.png)

<img src="images/fr/pos-phone.png" width="320" alt="Panneau de position d'un store vénitien sur un téléphone, avec son curseur d'inclinaison">

- **Faites glisser** le tablier jusqu'à la position voulue. L'ordre part au **relâchement**, pas pendant le glissé.
- Les **puces de préréglage** envoient directement une position : *Fermé*, 25, 50, 75, *Ouvert* par défaut, suivies de **★ My**. Vous pouvez changer ces préréglages dans **Appareil › Préférences** (voir [Réglages de l'appareil](fr-Reglages-appareil#préréglages-de-position)).
- Les pas **−5, −1, +1, +5**, sous la note, décalent la cible depuis sa valeur actuelle (les flèches du clavier font de même). Les pas successifs sont regroupés en un seul ordre, envoyé 0,6 s après le dernier.
- Les volets à lames orientables ont un curseur d'inclinaison (0 à 100) avec des boutons ±1.

### Position My

Sur cet onglet, ni le glisser ni les pas **ne déplacent le volet** : rien ne part avant **Mémoriser My à X %**. L'onglet s'ouvre sur la position actuelle du volet ; ses boutons restent en bas du panneau, même sur un petit téléphone.

![Panneau de position, onglet Position My](images/fr/pos-my.png)

- Si le volet est déjà à X %, la position est enregistrée dans le moteur aussitôt.
- Sinon le volet se place d'abord à X %, puis la position est enregistrée dans le moteur.
- **Effacer My** fait oublier au moteur sa position favorite (après confirmation).
- Le bouton est désactivé pendant que le volet bouge, et quand X % est déjà la position My.

Fermez le panneau avec ✕, en touchant à côté, avec Échap, ou avec le bouton Retour sous Android.

## Tuiles de groupe

Une tuile de groupe affiche son nom, sa pièce et son nombre d'équipements, avec **Monter**, **My** et **Descendre** (et le drapeau soleil si le groupe a un capteur solaire). Un ordre de groupe est **une seule commande radio**, reçue au même moment par tous ses membres. Pour créer des groupes, voir [Pièces, groupes et télécommandes](fr-Pieces-groupes-telecommandes).

## Bon à savoir

- Chaque bouton de cette page envoie une commande radio. Si un volet ne réagit pas, voir [Dépannage](fr-Diagnostic-depannage#un-volet-ne-réagit-pas-toujours).
- Les positions sont calculées à partir des temps de course : pour des pourcentages justes, calibrez chaque volet une fois (voir [Volets et stores](fr-Volets#course-et-calibrage)).
- Vos télécommandes physiques continuent de fonctionner. Liez-les à leur volet pour que la position affichée suive quand quelqu'un s'en sert (voir [Volets et stores](fr-Volets#télécommandes-liées)).
