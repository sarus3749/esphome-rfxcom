# Passerelle RFXCOM USB → TCP → Home Assistant (ESPHome)

Firmware ESPHome qui transforme un **RFXCOM RFXtrx433XL** branché en USB en passerelle réseau, avec un **ESP32-S3 (ESP32-S3-DevKitC-1)**. L'ESP32-S3 est hôte USB : il lit la puce FTDI du RFXCOM et expose le flux sur le réseau (équivalent de `ser2net`). L'intégration **RFXCOM** de Home Assistant s'y connecte en TCP, sans que le RFXCOM soit branché sur le serveur.

![ESPHome](https://img.shields.io/badge/ESPHome-2026.11-000?logo=esphome)
![Carte](https://img.shields.io/badge/carte-ESP32--S3--DevKitC--1-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)

## Points forts

- **Composants natifs ESPHome** : `usb_uart` (type `FT232`) et `uart_tcp`, aucun composant externe à installer.
- **Un seul modèle** : chaque installation n'est qu'un fichier de quelques substitutions qui charge ce dépôt à distance.
- **Diagnostic dans Home Assistant** : client TCP connecté, nombre de déconnexions, signal WiFi, uptime, redémarrage.
- **OTA chiffrée** avec la même clé que l'API.

## Matériel

- **ESP32-S3-DevKitC-1** (ESP32-S3-WROOM-1), avec ses deux ports USB-C. Seuls les ESP32-S2, S3 et P4 sont hôtes USB : un ESP32 classique ne convient pas.
- **RFXCOM RFXtrx433XL** (puce FTDI FT231X, VID `0x0403` / PID `0x6015`). Testé sur le 433XL ; le 433E devrait convenir.
- Un adaptateur **USB-C (OTG) vers USB-A femelle**.

## Câblage

![Schéma de câblage ESP32-S3 ↔ RFXCOM](docs/schema-cablage-esp32s3-rfxcom.svg)

(version PNG : [`docs/schema-cablage-esp32s3-rfxcom.png`](docs/schema-cablage-esp32s3-rfxcom.png))

| Port de la carte | Usage |
|---|---|
| **UART** (convertisseur USB-série) | alimentation 5 V et flash |
| **USB** (OTG) | le RFXCOM, via l'adaptateur OTG |

En mode hôte, le port OTG de la carte ne fournit pas le 5 V au RFXCOM tant que le pad **`USB-OTG`** (au dos de la carte, près du port « USB ») n'est pas fermé à la soudure. Sans cela, le RFXCOM n'est pas alimenté et rien n'apparaît dans les logs. Autres solutions : le 5 V depuis la broche `5V`, ou un hub USB alimenté. Passer le `logger` en `DEBUG` pour voir l'énumération USB (`New device`).

Le modèle envoie les logs sur l'`UART0` (port « UART ») et non sur `USB_SERIAL_JTAG`, qui partage le contrôleur USB interne de l'ESP32-S3 avec le mode hôte. Les logs restent disponibles en WiFi.

## Installation

### 1. Les secrets

Dans le `secrets.yaml` de votre dossier ESPHome (voir [`exemples/secrets.yaml.exemple`](exemples/secrets.yaml.exemple)) :

```yaml
wifi-iot_ssid: "MonWifi"
wifi-iot_password: "motdepasse"
api_key: "..."   # openssl rand -base64 32
```

Les secrets restent chez vous : le modèle du dépôt ne fait que les référencer avec `!secret`.

### 2. Le fichier de l'appareil

Dans ESPHome Device Builder, créer un appareil et remplacer son contenu par :

```yaml
substitutions:
  name: rfxcom-gateway          # nom réseau (minuscules, tirets)
  friendly_name: RFXCOM Gateway # nom de l'appareil dans Home Assistant
  tcp_port: "6638"              # port TCP à indiquer dans l'intégration RFXCOM

packages:
  rfxcom:
    url: https://github.com/sarus3749/esphome-rfxcom
    ref: main
    files: [rfxcom-gateway.yaml]
    refresh: always   # sinon ESPHome garde la configuration en cache 24 h
```

Un exemple prêt à l'emploi est dans [`exemples/rfxcom.yaml`](exemples/rfxcom.yaml).

### 3. Compiler et flasher

> **ESPHome 2026.11 ou plus récent** : `usb_uart` (type `FT232`), `uart_tcp` et l'OTA chiffrée n'existent pas avant.

- **Première fois, au câble** : brancher la carte sur le port **UART**, puis *Install* → *Plug into this computer* (ou *Manual download* et [ESPHome Web](https://web.esphome.io)). Si le flash ne démarre pas : maintenir BOOT, appuyer sur RESET, relâcher BOOT.
- **Ensuite** : *Install* → *Wirelessly*.

## Dans Home Assistant

**Paramètres → Appareils et services → Ajouter une intégration → RFXCOM**, puis choisir la connexion réseau :

- hôte : l'adresse IP de l'ESP32
- port : `6638`

L'appareil ESPHome expose aussi, en diagnostic : *Statut*, *Client connecté*, *Déconnexions client*, *Signal WiFi*, *Uptime* et *Redémarrer*. Un seul client TCP à la fois.

## Comment ça marche

`usb_uart` énumère le FT231X du RFXCOM et le configure en 38400 bauds 8N1. `uart_tcp` (rôle `server`) ouvre le port TCP et relaie les octets dans les deux sens, comme `ser2net`.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`rfxcom-gateway.yaml`](rfxcom-gateway.yaml) | le modèle complet, chargé à distance |
| [`exemples/rfxcom.yaml`](exemples/rfxcom.yaml) | fichier d'appareil à copier dans ESPHome |
| [`exemples/secrets.yaml.exemple`](exemples/secrets.yaml.exemple) | secrets à renseigner chez vous |

## État

Testé sur **ESP32-S3-DevKitC-1 (clone) + RFXtrx433XL**, ESPHome 2026.11.2, Home Assistant :
- le RFXCOM est détecté en USB hôte (`FT231X`, VID `0x0403` / PID `0x6015`) ;
- l'intégration RFXCOM se connecte en réseau et crée les appareils ;
- la réception fonctionne (une sonnette AC déclenche son automatisation) ;
- l'émission fonctionne (des volets AC se commandent depuis Home Assistant).

À noter :
- **Le PID est `0x6015` (FT231X)**, pas `0x6001` : c'est le défaut de `type: ft232` qui est surchargé dans le modèle.
- **Alimentation** : il faut fermer le pad `USB-OTG` au dos de la carte (voir Câblage).
- **Logger** : il est déplacé sur `UART0`, car `USB_SERIAL_JTAG` (défaut de l'ESP32-S3) entre en conflit avec l'USB hôte.

## Licence

MIT, voir [`LICENSE`](LICENSE).
