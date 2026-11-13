*[English version](Integrations)*

# Intégrations

**Intégrations › Home Assistant et MQTT** réunit les deux façons de relier la carte à votre domotique.

## Home Assistant

![La page Home Assistant et MQTT](images/fr/integrations.png)

### ESPSomfy-RTS Companion (recommandée)

[ESPSomfy-RTS Companion](https://github.com/Pulpyyyy/ESPSomfy-RTS-companion) est l'intégration faite pour ce firmware. Installez-la depuis HACS (le bouton **Ouvrir dans HACS** de la page le fait en un clic, **Guide d'installation** détaille les étapes). Elle trouve la carte toute seule et se connecte avec votre code de sécurité.

Avec ce firmware (4.3.0 ou plus récent), Companion 4.5.0 fait de chaque télécommande un appareil, avec un déclencheur par bouton et l'appui court ou long sur Monter, Descendre et My. Une télécommande Somfy qui ne pilote rien sur la carte s'ajoute depuis la page de l'intégration (**Ajouter une télécommande**) et sert d'interrupteur de scène. Les ordres envoyés par Home Assistant sont signalés comme tels, la position favorite a son bouton et son réglage, et une réparation prévient d'un redémarrage après un plantage ou de volets affichés deux fois par la découverte MQTT.

Home Assistant trouve la carte tout seul : la carte s'annonce en UPnP (SSDP, sous `urn:schemas-pulpyyyy-org:device:Somfy:1`, que l'on peut couper dans **Appareil › Préférences › Découverte et mises à jour**) et en mDNS (le service `_espsomfy_rts._tcp`). Aucune des deux ne traverse les routeurs : si Home Assistant est sur un autre segment de réseau (VLAN), ajoutez la carte par son adresse IP.

### L'intégration officielle

L'intégration d'origine ESPSomfy-RTS-HA trouve aussi la carte et fonctionne avec elle ; Companion est celle faite pour ce firmware.

### Par MQTT

Vous pouvez aussi vous passer d'intégration et utiliser la découverte MQTT de Home Assistant (voir plus bas, **Publier découverte**). Les volets apparaissent comme entités `cover` (les contacts secs comme `switch`), réunies sous un appareil par carte. Les groupes n'ont pas d'entité de découverte.

## MQTT

| Champ | Défaut | Remarques |
|---|---|---|
| **Activer le client MQTT** | désactivé | active le client ; sous l'interrupteur, une ligne dit si la carte est connectée au broker (lue à l'ouverture de la page et quelques secondes après un enregistrement) |
| Protocole | MQTT | **MQTTS** pour le TLS (port 8883). Le certificat du broker doit être signé par une autorité publique : il n'y a pas de mode « non sécurisé » |
| Hôte, Port | 1883 | le port suit le protocole tant qu'il vaut 1883 ou 8883 |
| **Nom d'Utilisateur**, **Mot de passe** | vides | le mot de passe n'est plus jamais affiché une fois enregistré ; laissez le champ vide pour le garder |
| **Root Topic** | `espsomfy-xxxxxx` | préfixe de tous les topics. Obligatoire ; ni `+` ni `#`, ne commence ni par `/` ni par `$`, 64 caractères au plus. Laissé vide, il est déduit de l'identifiant de la carte |
| **Identifiant client** | `client-<mac>` | |
| **Publier découverte** | désactivé | publie la configuration pour Home Assistant |
| **Discovery Topic** | `homeassistant` | visible quand la découverte est active |

La carte ne tente pas de se connecter pendant qu'un volet bouge, et réessaie toutes les 10 s, puis de plus en plus espacé (jusqu'à toutes les 5 min).

### Topics publiés

Tous sous `<root>/`. *R* = retenu (retained).

- `status` : `online`, ou `offline` (dernière volonté) *R* ; `ipAddress`, `host`, `firmware`, `serverId` *R* ; `mac`.
- `shades` et `groups` : liste JSON des identifiants *R*.
- `rooms/<id>/name`, `sortOrder` *R*.
- `shades/<id>/...` : `name`, `remoteAddress`, `shadeType`, `tiltType`, `flipCommands`, `flipPosition` *R* ; `position`, `target`, `direction`, `mypos`, `myTiltPos` *R* ; `tiltPosition`, `tiltTarget`, `tiltDirection` si le volet a des lames orientables *R* ; `sunny`, `sunFlag` (capteur solaire), `windy`, `lastRollingCode`, et les événements de commande `cmd`, `cmdSource`, `cmdAddress`.
- `groups/<id>/...` : `name`, `remoteAddress`, `groupType`, `direction`, `flipCommands`... *R* ; `sunny`, `sunFlag`, `windy`.

Les valeurs sont du texte simple : `true` / `false`, nombres en décimal. `direction` vaut `-1` en montée, `0` à l'arrêt, `1` en descente. Les positions publiées pendant le mouvement ne sont pas retenues ; la position finale l'est.

Les configurations de découverte vont dans `<discovery topic>/cover/espsomfy_<serverId>/shade<id>/config` (ou `switch/...`), retenues.

### Commandes

Publiez un nombre entier sur `<root>/shades/<id>/<commande>/set` (ou `groups/<id>/...`) :

| Commande | Valeur | Effet |
|---|---|---|
| `target` | 0 à 100 | aller à une position |
| `tiltTarget` | 0 à 100 | aller à une inclinaison |
| `direction` | négatif / 0 / positif | Monter / My / Descendre |
| `mypos`, `myTiltPos` | -1 à 100 | définir ou effacer la position My |
| `sunFlag` | 1 / 0 | drapeau soleil activé / désactivé |
| `sunny`, `windy` | 1 / 0 | envoyer une trame de capteur |
| `position`, `tiltPosition` | 0 à 100 | corriger la position enregistrée, **sans** bouger le volet |

Les groupes acceptent `direction`, `sunFlag`, `sunny` et `windy`.

## API HTTP

L'interface web et l'API partagent le port **80**. Un second port, **8081**, sert le sous-ensemble utilisé par Home Assistant (listes de volets, commandes, `/discovery`).

### Authentification

Quand la sécurité est active (voir [Réglages de l'appareil](fr-Reglages-appareil#sécurité)), appelez `/login` avec `{"pin": "1234"}` ou `{"username": "...", "password": "..."}`. La réponse contient une `apiKey` : envoyez-la dans un en-tête `apikey` sur les requêtes suivantes. La clé est liée à votre adresse IP et reste valable tant que le PIN ou le mot de passe ne change pas. Après 5 essais erronés, chaque nouvel essai attend un peu plus (jusqu'à 5 min).

Avec **Ne protéger que la configuration**, lire l'état et envoyer des commandes ne demandent pas de clé ; seules les modifications de configuration en demandent une.

Sur le port 80, la carte refuse aussi les requêtes venant d'un autre site : envoyez un en-tête `Origin` (ou `Referer`) identique au `Host` appelé, ou pas d'en-tête du tout. C'est important pour les scripts qui envoient des fichiers (`/updateFirmware`, `/updateApplication`, `/restore`).

### Routes principales

| Route | Usage |
|---|---|
| `GET /controller` | tout : volets, groupes, pièces, radio, version |
| `GET /shades`, `/groups`, `/rooms` | listes |
| `/shadeCommand?shadeId=1&command=up` | `up`, `down`, `my`, `stop`, `stepUp`, `stepDown`, `toggle`, `prog`... ou `target=0..100` ; `repeat` facultatif |
| `/tiltCommand?shadeId=1&target=50` | inclinaison |
| `/groupCommand?groupId=1&command=down` | groupe |
| `/setPositions` | corriger la position enregistrée, sans radio |
| `/setSensor` | envoyer une trame soleil ou vent |
| `GET /backup?attach=1` | télécharger une sauvegarde |
| `GET /discovery` (port 8081) | identité et version, durée depuis le démarrage (`uptime`), cause du dernier redémarrage (`resetReason`), découverte MQTT active (`mqttDisco`) |

Les commandes acceptent GET, PUT ou POST, avec des paramètres d'URL ou un corps JSON.

## WebSocket

Le port **8080** pousse les événements en direct sous la forme `42[<événement>,<json>]` : `shadeState`, `shadeCommand`, `groupState`, `roomState`, les ajouts et suppressions de chacun, `fwStatus`, `updateProgress`, `memStatus`, `wifiStrength`, `ethernet`, `frequencyScan`. Les trames radio brutes (`remoteFrame`) ne sont envoyées qu'après avoir rejoint la salle 0 (`join:0:<apiKey>` quand la sécurité est active). Les appuis de toutes les télécommandes entendues (`remoteHeard` : adresse, commande, `phase` appui ou relâchement, durée, puissance du signal, sans code tournant) le sont après avoir rejoint la salle 1 (`join:1:<apiKey>`).
