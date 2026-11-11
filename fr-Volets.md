*[English version](Shades)*

# Équipements

**Maison › Équipements** liste tous vos équipements : volets, stores, bannes, rideaux, portes de garage, portails et contacts secs. Jusqu'à **30 équipements**.

La liste est rangée comme l'accueil : une section par pièce, dans l'ordre des pièces, puis *Sans pièce*. Chaque ligne montre le dessin de son type et son adresse radio. L'ordre ne compte qu'à l'intérieur d'une pièce : seules les pièces à plusieurs équipements ont une poignée. Faites glisser une ligne par sa poignée, ou touchez la poignée pour **Placer avant** / **Placer après** (au clavier : flèches haut et bas sur la poignée). L'ordre des pièces se règle dans [Pièces et groupes](fr-Pieces-groupes-telecommandes#pièces).

## Ajouter un équipement

![La liste des équipements](images/fr/shades-list.png)

1. Appuyez sur **Ajouter un équipement**. La fiche s'ouvre sur un nouvel équipement, avec une adresse radio unique déjà choisie.
2. Remplissez l'onglet **Général** (nom, pièce, type) et appuyez sur **Créer**.
3. Appairez-le avec le moteur (voir [Appairer un moteur](#appairer-un-moteur)).
4. Calibrez ses temps de course (voir [Course et calibrage](#course-et-calibrage)).
5. Liez vos télécommandes physiques (voir [Télécommandes liées](#télécommandes-liées)).

L'appairage, la liaison d'une télécommande et le code tournant ne sont disponibles qu'une fois l'équipement créé.

## La fiche d'un équipement

La fiche a cinq onglets : **Général**, **Course et calibrage**, **Capteurs et sorties**, **Télécommandes liées**, **Avancé**. Si vous la quittez avec des modifications non enregistrées, l'interface demande s'il faut les enregistrer ou quitter sans sauver.

### Général

![Fiche d'un équipement, onglet Général](images/fr/shade-general.png)

- **Nom** : 1 à 20 caractères. Les virgules ne sont pas acceptées (elles sont retirées pendant la saisie).
- **Pièce** : où l'équipement apparaît sur l'Accueil. *Sans pièce* le place à la fin.
- **Type** : Volet, Store enrouleur, Store vénitien, Rideau (gauche, centre, droit), Store banne, Garage (1 ou 3 boutons), Contact sec (1 ou 2 boutons), Portail (gauche, centre, droit) et Portail 1 bouton. Les types à un bouton n'ont qu'un bouton **Actionner** sur l'Accueil.
- **Comportement** :
  - **Commandes** : inverse Monter et Descendre, pour un moteur câblé à l'envers.
  - **Position** : inverse le pourcentage.
  - **Favoris** : simule la position My. My devient alors un déplacement minuté vers la position enregistrée, calculé par la carte, au lieu du My du moteur.

### Course et calibrage

La carte ne sait pas où est un volet : elle calcule sa position à partir du temps pendant lequel il a bougé. Ces valeurs rendent ce calcul juste.

![Fiche d'un équipement, onglet Course et calibrage](images/fr/shade-travel.png)

| Champ | Plage | Rôle |
|---|---|---|
| **Temps montée / Temps descente** | 1 à 180 000 ms | course complète, de fermé à ouvert et d'ouvert à fermé |
| **Temps décollage lames** | 0 à 60 000 ms (0 = désactivé) | volets roulants : temps que mettent les lames à se tasser ou se détasser en position fermée, avant que le volet ne monte vraiment |
| **Correction d'enroulement** | 0 à 0,95 (0 = linéaire) | le rouleau grossit à mesure que le volet monte, qui va donc plus vite en haut : ce réglage corrige le % |
| **Durée d'un pas** | 1 à 1 000 ms, 100 par défaut | RTS 80 bits uniquement : sert à estimer la position après un pas vers le haut ou vers le bas |

Chaque champ en millisecondes affiche sa valeur en secondes juste en dessous.

Pour les stores vénitiens, un bloc d'inclinaison règle le **type d'inclinaison** (aucun, moteur d'inclinaison, intégré, inclinaison seule, inclinaison Euro) et le **temps d'inclinaison** (7 000 ms par défaut).

Les boutons **Monter / My / Descendre / Bascule** de cet onglet envoient de vraies commandes, pour tester vos réglages.

#### Calibrer avec la télécommande

![L'assistant de calibrage](images/fr/shade-calibrate.png)

**Calibrer avec la télécommande** mesure les temps à votre place. Enregistrez d'abord l'équipement. Deux modes :

- **Mesure guidée (~3 min)** : il faut une télécommande liée au volet. Cinq mesures : en descente, d'ouvert jusqu'à l'appui de fenêtre, jusqu'à mi-hauteur et jusqu'à complètement fermé, puis en montée, de fermé jusqu'à mi-hauteur et jusqu'en haut. Pour chacune, l'assistant ramène le volet au départ, puis vous demande d'appuyer sur Monter ou Descendre **de votre télécommande**, et sur **STOP (My)** quand le volet atteint le repère. Le chronomètre suit les trames de votre télécommande : seul votre temps de réaction compte comme erreur. Appuyer dans le sens opposé annule la mesure et la recommence ; une mesure peut aussi être ignorée. À la fin, l'assistant affiche les temps de descente et de montée, le temps de décollage et la correction d'enroulement, vérifie la butée haute, et **Appliquer** les enregistre. Il propose ensuite de copier le résultat vers d'autres volets (avec un avertissement quand leur temps de descente diffère de plus de 15 %).
- **Recopie (aucune mesure)** : copie temps de montée, de descente, de décollage et correction d'enroulement d'un volet vers d'autres. Pratique pour des fenêtres identiques.

### Capteurs et sorties

- **Capteur solaire** : pour les équipements pilotés par un capteur soleil ou vent Somfy. Ajoute le bouton drapeau soleil et les pastilles soleil et vent.
- **Éclairage** : une lumière pilotée en RTS (éclairage de garage, récepteur d'éclairage) a sa propre adresse : sur un moteur de garage, sa touche se mémorise à part, depuis la mémorisation de l'éclairage de la notice du moteur. Ajoutez-la comme son propre équipement, de type **Contact sec** : 1 bouton quand un appui la bascule, 2 boutons quand elle a marche et arrêt séparés. Elle devient un interrupteur dans Home Assistant.
- **Déclenchement niveau bas** : protocoles GPIO uniquement ; inverse le niveau actif des sorties.

### Télécommandes liées

Liez les télécommandes et capteurs qui pilotent déjà ce moteur, pour que la carte suive ce qu'ils font. Jusqu'à **7 par équipement**.

![Fiche d'un équipement, onglet Télécommandes liées](images/fr/shade-remotes.png)

1. Appuyez sur **Lier une télécommande**.
2. Appuyez sur n'importe quel bouton de la télécommande.

La fenêtre affiche la télécommande entendue, et le nom de l'équipement auquel elle est déjà liée s'il y en a un : **Lier** l'enregistre (adresse et code tournant), **Ignorer** continue d'écouter (utile si c'est celle d'un voisin). La liaison ne fait qu'écouter : rien n'est envoyé au moteur et la télécommande reste appairée comme avant. Retirez une liaison avec ✕.

### Avancé

![Fiche d'un équipement, onglet Avancé](images/fr/shade-advanced.png)

- **Protocole** : RTS, RTW, RTV, ou deux modes filaires, *IO-Relay* et *IO-Remote* (voir [Moteurs filaires](#moteurs-filaires-relais)).
- **Bit** : 56 ou 80, selon le moteur.
- **ID de télécommande** : l'adresse avec laquelle cet équipement parle au moteur (1 à 16 777 215, unique). Sur un équipement déjà appairé, changer l'ID, le protocole ou le bit demande confirmation : le moteur ne connaît que l'identité avec laquelle il a été appairé, il n'obéirait plus. Désappairez d'abord, changez, puis appairez de nouveau.
- **Désappairer** : voir plus bas.
- **Répétitions de l'ordre** (0 à 20, 2 par défaut) : chaque répétition renvoie l'ordre, ce qui donne au moteur une chance de plus de l'entendre. À 0, l'ordre part une seule fois, sans rattrapage. Une répétition n'allonge l'émission que d'environ 0,1 s. **Gardez-en au moins 2** : à 0, des volets ratent des ordres, surtout quand plusieurs partent en même temps.
- **Définir le code** : modifie le code tournant. Le moteur attend des codes qui se suivent : sur un équipement déjà appairé, le changer peut rendre le moteur sourd à cet équipement. Dans le doute, n'y touchez pas et refaites plutôt l'appairage.

## Appairer un moteur

Un équipement pas encore appairé s'ouvre sur une carte qui le signale, en haut de l'onglet **Général**, avec **Appairer** comme bouton principal. Une fois l'équipement appairé, la carte disparaît et **Désappairer** attend dans **Avancé**.

![Un équipement pas encore appairé](images/fr/shade-pair-card.png)

![L'assistant d'appairage, première étape](images/fr/shade-pair-wizard.png)

**Appairer** ouvre un assistant en trois étapes :

1. **Préparation du moteur** : sur une télécommande déjà appairée à ce moteur, maintenez **Prog** jusqu'à ce que le volet fasse un va-et-vient. Le moteur écoute alors pendant deux minutes.
2. **Envoi du signal d'appairage** : appuyez sur **Prog** dans l'assistant (maintenez si besoin). Le volet refait un va-et-vient quand il accepte l'équipement.
3. **Vérification** : le moteur a-t-il fait un va-et-vient ? **Il a bougé : appairage réussi** enregistre l'état dans la carte (rien n'est émis) ; **Il n'a pas bougé** ramène à l'étape précédente pour réessayer. À l'étape 2, **Suivant** ne s'active qu'une fois **Prog** envoyé.

Les portes de garage suivent les mêmes étapes, avec des textes adaptés. **Désappairer** fonctionne de la même façon, à l'envers. Une fois la procédure connue, l'interrupteur **Expert** en haut de l'assistant saute les explications et réunit les boutons **Prog** et de confirmation sur une seule page ; le navigateur retient ce choix.

Avant de supprimer un équipement, désappairez-le et retirez-le de ses groupes : sinon son adresse reste dans la mémoire du moteur. Si l'équipement appartient encore à un groupe, l'interface nomme ce groupe et propose de l'ouvrir. S'il est encore appairé, elle propose **Désappairer d'abord** (ou **Supprimer quand même**).

## Moteurs filaires (relais)

Pour les moteurs sans radio, la carte pilote des modules relais par ses broches GPIO :

- **IO-Relay** : une broche pour Monter et une pour Descendre, maintenues actives pendant le mouvement. Un contact sec n'utilise qu'une broche, allumée ou éteinte.
- **IO-Remote** : la carte appuie sur les boutons Monter, Descendre et My d'une télécommande câblée sur ses broches (une impulsion de 200 ms par répétition).

Choisissez les broches dans l'onglet **Avancé**. La carte refuse les broches déjà prises par la radio, par l'Ethernet ou par un autre équipement. Aucune trame radio n'est émise dans ces modes. Pour le câblage lui-même, voir [Controlling motors with GPIO](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Controlling-Motors-with-GPIO) sur le wiki du projet d'origine (en anglais ; son paragraphe de configuration décrit l'ancienne interface : utilisez l'onglet Avancé décrit ici).
