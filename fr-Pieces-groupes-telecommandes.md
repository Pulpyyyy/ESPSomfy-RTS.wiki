*[English version](Rooms-groups-remotes)*

# Pièces, groupes et télécommandes

## Pièces

![La liste des pièces](images/fr/rooms.png)

**Maison › Pièces et groupes › Pièces**. Une pièce ne sert qu'à ranger l'affichage : l'Accueil montre une section par pièce, dans l'ordre de cette liste, et ses puces de filtre suivent le même ordre. Faites glisser une pièce par sa poignée, ou touchez la poignée pour **Placer avant** / **Placer après**. Chaque ligne indique le nombre d'équipements de la pièce. Jusqu'à **14 pièces**, noms de 1 à 20 caractères.

Supprimer une pièce ne supprime pas ses équipements : ils repassent en *Sans pièce*.

## Groupes

![La liste des groupes](images/fr/groups.png)

![La fiche d'un groupe et ses membres](images/fr/group-edit.png)

**Maison › Pièces et groupes › Groupes**. Un groupe est une **télécommande virtuelle appairée à plusieurs moteurs** : une seule commande radio fait bouger tous ses membres en même temps, ce qui est plus rapide et plus fiable qu'un ordre par volet. Jusqu'à **14 groupes**, jusqu'à 32 équipements par groupe ; un équipement peut appartenir à plusieurs groupes.

Dans la liste et sur l'accueil, un groupe affiche sa **composition** (« 4 volets, 1 portail ») et une vignette en pile : le dessin de ses types, la carte du fond portant les types suivants quand il y en a plus de deux, et des pointillés pour un groupe vide.

Un groupe a un nom, une pièce, un protocole (RTS, RTW ou RTV), une longueur en bits, son propre ID de télécommande, une option pour inverser Monter et Descendre, et ses propres **répétitions de l'ordre** (même règle que pour un volet : au moins 2).

### Ajouter un équipement à un groupe

Appuyez sur **Associer un équipement**. L'assistant a quatre étapes :

![L'assistant d'ajout à un groupe](images/fr/group-link-wizard.png)

1. **Introduction et préparation** : le moteur fera deux va-et-vient pendant la procédure, un par étape qui lui parle.
2. **Choix de l'équipement** à ajouter (seuls les équipements absents du groupe sont proposés). Si le groupe mélange alors des volets et un portail ou une porte de garage, un avertissement le signale : un seul appui ferait bouger les deux. On peut continuer, en connaissance de cause.

   ![L'avertissement d'un groupe qui mélange volets et portail](images/fr/group-mix-warn.png)
3. **Ouverture de la mémoire du moteur** : **Ouvrir la mémoire** envoie la commande Prog avec l'adresse propre de l'équipement. Le volet fait un va-et-vient : confirmez-le.
4. **Appairage au groupe** : maintenez **Appairer au groupe**. Le volet refait un va-et-vient ; relâchez et confirmez. L'équipement est maintenant membre.

Retirer un équipement d'un groupe (✕ sur un membre) suit la même logique en trois étapes : ouvrir la mémoire, **Désappairer du groupe**, confirmer.

Les boutons Monter, My et Descendre d'un groupe restent désactivés tant qu'il n'a pas de membre, dans sa fiche comme sur l'accueil. Un groupe qui a encore des membres ne peut pas être supprimé : l'interface le dit et propose d'ouvrir le groupe pour les retirer.

## Télécommande virtuelle

![La télécommande virtuelle](images/fr/virtual-remote.png)

**Maison › Télécommandes › Télécommande virtuelle** est une télécommande dont les canaux sont vos équipements et vos groupes. L'écran sombre du haut affiche le canal : ‹ et › passent au précédent ou au suivant, et un appui sur le nom ouvre la liste complète (les groupes d'abord, puis les équipements pièce par pièce). La ligne sous le nom donne la pièce et la longueur en bits ; elle signale aussi un sens Monter/Descendre inversé.

Les touches suivent l'équipement : Monter, My et Descendre pour les volets et les stores, Monter, Stop et Descendre pour un portail ou une porte de garage à 3 boutons, une seule touche Impulsion pour un portail, une porte ou un contact sec à bouton unique, Marche et Arrêt pour un contact sec à deux états. Pour un store vénitien, une ligne sous les touches indique l'effet des appuis courts et longs sur les lames. My part comme d'une vraie télécommande : c'est le moteur qui décide, même si la carte simule la position favorite.

Une touche maintenue se répète jusqu'au relâchement ; la durée s'affiche sur la touche. Le témoin sous l'écran indique ce qui a été émis et à quelle heure, ou que la carte n'a pas répondu.

**PROG** et les réglages du moteur (My+Monter, My+Descendre, Monter+Descendre, My+Monter+Descendre) ne partent qu'après un maintien d'une demi-seconde : un effleurement n'ouvre pas la mémoire d'un moteur. Le panneau de droite range le reste par thème, chaque partie n'apparaissant que si l'équipement la prend en charge :

- **Pas à pas** : pas vers le haut ou vers le bas, 1 à 127 pas par appui (équipements 80 bits).
- **Autres touches** : Stop, Favori ou Bascule quand l'équipement les a.
- **Soleil et vent** : automatisme soleil activé ou désactivé, et trame du capteur Soleil-Vent.
- **Appairage** : un maintien d'environ 3 s sur PROG met le moteur en programmation pendant 2 minutes, dont il sort seul. N'appuyez pas de nouveau sur PROG entre-temps : un appui bref retirerait cette télécommande du moteur. Un lien ouvre l'assistant d'appairage de l'équipement.
- **Réglages du moteur** : les combinaisons de touches, avec un avertissement. Sur un groupe, elles modifient tous les membres à la fois.

Chaque touche envoie une vraie commande radio. Servez-vous-en pour des essais et pour les fonctions du moteur qui n'ont pas de bouton ailleurs.

## Répéteur

![La page Répéteur](images/fr/repeater.png)

**Maison › Télécommandes › Répéteur** fait réémettre par la carte les trames d'une télécommande que le moteur entend mal.

Ne l'utilisez que si la carte entend la télécommande mais pas le moteur. Un répéteur ajoute du trafic radio : ne faites jamais répéter la même télécommande par deux cartes.

1. Appuyez sur **Chercher une télécommande**.
2. Appuyez sur un bouton de la télécommande. La fenêtre affiche la télécommande entendue (et l'équipement auquel elle est liée, si elle est connue) : **Relayer** l'ajoute, **Ignorer** continue d'écouter.

La liste nomme, quand elle les connaît, les équipements que pilotent ces télécommandes.

Jusqu'à **7 télécommandes**. Retirez-en une avec ✕.
