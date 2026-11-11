*[English version](Getting-started)*

# Mise en route

## Matériel

Il faut une carte **ESP32** (4 Mo de flash au moins) et un module radio **CC1101** 433 MHz, reliés par 8 fils : alimentation, masse, les quatre broches SPI (SCK, MOSI, MISO, CSN) et les deux broches de données GDO0 (TX) et GDO2 (RX).

Le projet d'origine documente le matériel en détail, et c'est toujours valable (pages en anglais) :

- [Simple ESPSomfy-RTS device](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Simple-ESPSomfy-RTS-device) : choix de l'ESP32 et du CC1101, câblage, broches conseillées pour chaque carte, boîtiers.
- [Mini ESP32-S3 device build](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Mini-ESP32s3-Device-Build) : un montage compact, pas à pas.
- [Controlling motors with GPIO](https://github.com/rstrouse/ESPSomfy-RTS/wiki/Controlling-Motors-with-GPIO) : moteurs filaires par relais.

Les autres pages de ce wiki (configuration du logiciel, installation, mises à jour) décrivent le firmware d'origine et son interface : suivez plutôt les pages du présent wiki.

Les broches n'ont pas à suivre un tableau précis : vous les choisissez dans l'interface. Des préréglages existent pour les cartes courantes (voir [Réglages de l'appareil › Radio](fr-Reglages-appareil#radio)).

## Quelle image pour quelle carte

| Carte | Image |
|---|---|
| ESP32 (DevKit, D1 mini, cartes Ethernet) | `esp32` |
| ESP32-WROVER | `esp32wrover` |
| ESP32-C3 | `esp32c3` |
| ESP32-S2 | `esp32s2` |
| ESP32-S3, 4 Mo de flash | `esp32s3_4mb` |
| ESP32-S3, 8 Mo de flash | `esp32s3_8mb` |

## Installer le firmware

La première installation se fait une fois, par USB. Toutes les mises à jour suivantes passent par le réseau.

**Depuis le navigateur** (Chrome ou Edge) : ouvrez la [page de flash](https://pulpyyyy.github.io/ESPSomfy-RTS/), branchez la carte, choisissez son type et appuyez sur Install. Rien à installer sur l'ordinateur.

**Avec esptool** : téléchargez `SomfyController.onboard.<carte>.bin.zip` sur la [page des versions](https://github.com/Pulpyyyy/ESPSomfy-RTS/releases), décompressez-le, puis flashez le fichier qu'il contient à l'adresse 0 :

```
esptool.py -p <PORT> write_flash 0x0 SomfyController.onboard.bin
```

Remplacez `<PORT>` par votre port série (`COM5`, `/dev/ttyUSB0`...).

> Vous venez du projet d'origine ou d'un fork 2.x ? Lisez d'abord [MIGRATION_fr.md](https://github.com/Pulpyyyy/ESPSomfy-RTS/blob/main/MIGRATION_fr.md) : vos volets restent appairés.

## Premier démarrage

1. La carte ouvre son propre réseau Wi-Fi : rejoignez **`ESPSomfyRTS`**, mot de passe **`espsomfy`**.
2. Ouvrez **http://192.168.4.1**.
3. Dans **Appareil › Réseau**, appuyez sur **Chercher un réseau Wi-Fi**, choisissez votre réseau, saisissez son mot de passe et enregistrez. La carte redémarre et rejoint votre réseau ; son propre réseau disparaît.
4. Ouvrez l'interface sur **http://espsomfyrts.local**, ou à l'adresse que votre box lui a donnée.

Tant qu'aucune pièce, aucun équipement ni aucun groupe n'existe, l'accueil affiche la page de bienvenue :

![La page de bienvenue](images/fr/welcome.png)

- **La langue d'abord** : Français, English, Deutsch ou Español, chacune écrite dans sa langue. Le choix s'applique tout de suite.
- **Les étapes** : Réseau, Radio, puis Ajouter un équipement. Une étape faite est cochée ; la prochaine à faire est encadrée.
- En bas, **Sécurité** et **Préférences**, à régler plus tard si besoin.

Ensuite :

1. **Appareil › Sécurité** : définissez un PIN ou un mot de passe. Une carte neuve démarre sans protection.
2. **Appareil › Radio** : choisissez votre carte dans **Assignation GPIO**, allumez la radio et enregistrez.
3. **Appareil › Préférences** : langue, fuseau horaire, couleur.
4. [Ajoutez votre premier volet](fr-Volets#ajouter-un-équipement).
