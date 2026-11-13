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

Quand une pièce compte au moins deux volets, son titre propose deux boutons, ▲ **Tout ouvrir** et ▼ **Tout fermer** (leur nom s'affiche au survol). Ils envoient un ordre à chaque volet, store ou rideau de la pièce. Pendant qu'un volet de la pièce bouge, un troisième bouton apparaît, ■ **Tout arrêter** : il arrête les volets en mouvement, et seulement eux. Ces boutons ne bougent jamais les portes de garage, portails ni contacts secs.

## Une tuile d'équipement

Le grand chiffre est l'**ouverture en pourcentage** : 100 % = complètement ouvert, 0 % = complètement fermé. Pour un store à inclinaison seule, c'est l'ouverture des lames : 100 % = à plat, 0 % = fermées, comme dans Home Assistant. En dessous, l'état : *Monte*, *Descend*, *vers 40 %*, *Position My*, *Entrouvert*, *Ouvert*, *Fermé*. Des pastilles soleil et vent s'affichent si l'équipement a un capteur solaire.

Le dessin reprend le type d'équipement, la partie fermée en gris ardoise : volet roulant, store vénitien (guides, cordons, et des lames d'autant plus épaisses qu'elles sont fermées), store banne (toile rayée et lambrequin), porte de garage (hublots et poignée), rideau (plis), portail (vantaux et montants). Même grand ouvert, un équipement garde un bout de son dessin, pour rester reconnaissable.

Sur le dessin :

- en haut à gauche, **Auto soleil** quand l'équipement a un capteur solaire ; il s'allume quand le mode soleil est actif ;
- en haut à droite, l'**étoile** ouvre le panneau de position sur l'onglet My ;
- en bas à gauche, la pastille **Soleil** (orange), et en bas à droite la pastille **Vent** (rouge, clignotante), quand l'équipement a un capteur solaire (le vent aussi sur un store banne). Elles reprennent la dernière trame Soleil-Vent reçue ; la télécommande virtuelle peut en envoyer une (**Soleil et vent**). Sur une petite tuile, seules les icônes restent ;
- en bas à droite, un store vénitien qui n'est pas complètement remonté porte une pastille avec le profil de ses lames et leur ouverture, par exemple « 60 % ».

Les boutons :

| Bouton | Appui court | Appui maintenu 2 s |
|---|---|---|
| **Monter** / **Descendre** | déplace le volet | incline les lames (volets à lames orientables uniquement) |
| **My** | va à la position My (favorite) | ouvre le panneau de position sur l'onglet My |
| **Stop** | le bouton My devient Stop pendant que le volet ou ses lames bougent : il les arrête | |
| **■** (Stop) | portes de garage à trois boutons et portails : ils n'ont pas de position My, le bouton du milieu les arrête ; pas d'étoile non plus, sauf si la carte simule My | |
| **Actionner** | équipements à un bouton (garage, portail, contact sec) : envoie leur unique commande | |

Sous My, la tuile affiche la position My enregistrée, ou un tiret s'il n'y en a pas.

Un appui maintenu est annulé si vous faites glisser le doigt ou faites défiler la page : faire défiler ne bouge jamais un volet.

## Le panneau de position

Touchez le dessin du volet sur une tuile pour l'ouvrir. Il a deux onglets.

### Aller à

![Panneau de position, onglet Aller à](images/fr/pos-goto.png)

<img src="images/fr/pos-phone.png" width="320" alt="Panneau de position d'un store vénitien sur un téléphone, avec sa section Lames">

- **Faites glisser** la poignée bleue du tablier jusqu'à la position voulue, ou **touchez** le dessin là où doit arriver le bas du volet. L'ordre part au **relâchement**, pas pendant le glissé. Sur un téléphone, un glissé ailleurs que sur la poignée fait défiler le panneau, sans bouger le volet.
- Les **puces de préréglage** envoient directement une position : *Fermé*, 25, 50, 75, *Ouvert* par défaut, suivies de **★ My**. Vous pouvez changer ces préréglages dans **Appareil › Préférences** (voir [Réglages de l'appareil](fr-Reglages-appareil#préréglages-de-position)).
- Les pas **−10, −5, +5, +10**, sous la note, décalent la cible depuis sa valeur actuelle (au clavier, les flèches avancent de 1). Les pas successifs sont regroupés en un seul ordre, envoyé 0,6 s après le dernier.

### Les lames

Les stores vénitiens à lames orientables ont, sous le tablier, une section **Lames**.

![Section Lames du panneau de position](images/fr/pos-tilt.png)

- Le chiffre est l'ouverture des lames : 100 % = à plat, 0 % = fermées, comme dans Home Assistant.
- Les raccourcis **Fermées**, **50** et **À plat** envoient directement une inclinaison ; **★** va à l'inclinaison My enregistrée.
- La barre va de fermées (à gauche) à plat (à droite). Les pas **−10, −5, +5, +10** décalent l'inclinaison ; comme pour la position, ils sont regroupés en un seul ordre. Sur un téléphone, la barre passe au-dessus des pas.
- Le dessin du store montre tout de suite l'inclinaison choisie, avant même que les lames bougent.

Il n'y a pas de pas de 1 % : une inclinaison complète dure une à deux secondes, 1 % ne ferait tourner le moteur que quelques millisecondes, trop peu pour se voir.

Sur l'onglet **Position My**, la section Lames choisit l'inclinaison enregistrée avec la position.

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
- Les positions sont calculées à partir des temps de course : pour des pourcentages justes, calibrez chaque volet une fois (voir [Équipements](fr-Volets#course-et-calibrage)).
- Vos télécommandes physiques continuent de fonctionner. Liez-les à leur volet pour que la position affichée suive quand quelqu'un s'en sert (voir [Équipements](fr-Volets#télécommandes-liées)).
