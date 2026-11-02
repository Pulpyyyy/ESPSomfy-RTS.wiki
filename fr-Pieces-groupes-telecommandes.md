*[English version](Rooms-groups-remotes)*

# Pièces, groupes et télécommandes

## Pièces

![La liste des pièces](images/fr/rooms.png)

**Maison › Pièces et groupes › Pièces**. Une pièce ne sert qu'à ranger l'affichage : l'Accueil montre une section par pièce, dans l'ordre de cette liste (faites glisser pour réordonner). Jusqu'à **14 pièces**, noms de 1 à 20 caractères.

Supprimer une pièce ne supprime pas ses équipements : ils repassent en *Sans pièce*.

## Groupes

![La liste des groupes](images/fr/groups.png)

![La fiche d'un groupe et ses membres](images/fr/group-edit.png)

**Maison › Pièces et groupes › Groupes**. Un groupe est une **télécommande virtuelle appairée à plusieurs moteurs** : une seule commande radio fait bouger tous ses membres en même temps, ce qui est plus rapide et plus fiable qu'un ordre par volet. Jusqu'à **14 groupes**, jusqu'à 32 équipements par groupe ; un équipement peut appartenir à plusieurs groupes.

Un groupe a un nom, une pièce, un protocole (RTS, RTW ou RTV), une longueur en bits, son propre ID de télécommande, une option pour inverser Monter et Descendre, et ses propres **répétitions de l'ordre** (même règle que pour un volet : au moins 2).

### Ajouter un équipement à un groupe

Appuyez sur **Associer un équipement**. L'assistant a quatre étapes :

![L'assistant d'ajout à un groupe](images/fr/group-link-wizard.png)

1. **Introduction et préparation** : le moteur fera deux va-et-vient pendant la procédure, un par étape qui lui parle.
2. **Choix de l'équipement** à ajouter (seuls les équipements absents du groupe sont proposés).
3. **Ouverture de la mémoire du moteur** : **Ouvrir la mémoire** envoie la commande Prog avec l'adresse propre de l'équipement. Le volet fait un va-et-vient : confirmez-le.
4. **Appairage au groupe** : maintenez **Appairer au groupe**. Le volet refait un va-et-vient ; relâchez et confirmez. L'équipement est maintenant membre.

Retirer un équipement d'un groupe (✕ sur un membre) suit la même logique en trois étapes : ouvrir la mémoire, **Désappairer du groupe**, confirmer.

Les boutons Monter, My et Descendre d'un groupe restent désactivés tant qu'il n'a pas de membre. Un groupe qui a encore des membres ne peut pas être supprimé : retirez-les d'abord.

## Télécommande virtuelle

![La télécommande virtuelle](images/fr/virtual-remote.png)

**Maison › Télécommandes › Télécommande virtuelle** envoie n'importe quelle commande RTS à un équipement ou à un groupe : Monter, Descendre, My, Stop, Bascule, Prog, Favori, les combinaisons My+Monter, My+Descendre et Monter+Descendre, le drapeau soleil, des trames de capteur soleil et vent, et les pas vers le haut ou le bas (1 à 127 pas par appui). Une touche maintenue se répète jusqu'au relâchement. Stop, Favori et les pas ne s'affichent que pour les équipements 80 bits.

Chaque touche envoie une vraie commande radio. Servez-vous-en pour des essais et pour les fonctions du moteur qui n'ont pas de bouton ailleurs.

## Répéteur

![La page Répéteur](images/fr/repeater.png)

**Maison › Télécommandes › Répéteur** fait réémettre par la carte les trames d'une télécommande que le moteur entend mal.

Ne l'utilisez que si la carte entend la télécommande mais pas le moteur. Un répéteur ajoute du trafic radio : ne faites jamais répéter la même télécommande par deux cartes.

1. Appuyez sur **Chercher une télécommande**.
2. Appuyez sur un bouton de la télécommande. La première trame entendue ajoute son adresse.

Jusqu'à **7 télécommandes**. Retirez-en une avec ✕.
