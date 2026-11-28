# esphome-rfxcom-gateway

Passerelle **RFXCOM (USB) vers TCP** avec un ESP32-S3 et ESPHome. Le RFXCOM est branché en USB sur l'ESP32-S3 (mode hôte) et exposé sur le réseau, comme avec `ser2net`.

## Matériel
- ESP32-S3-DevKitC-1 (ou toute carte S3/S2 avec port USB OTG)
- RFXCOM RFXtrx433E (puce FTDI FT232)
- Adaptateur USB-C (OTG) vers USB-A femelle

Branchement :
- Port « UART » de la carte : alimentation + flash.
- Port « USB » (OTG) : le RFXCOM. Le VBUS n'est pas forcément fourni par ce port ; si le RFXCOM n'est pas détecté, l'alimenter via la broche `5V` ou un hub USB alimenté.

## Installation
```bash
cp secrets.example.yaml secrets.yaml   # puis remplir
esphome run rfxcom-gateway.yaml
```

## Home Assistant
Intégration **RFXCOM** > connexion réseau, hôte = IP de l'ESP32, port `6638`. Un seul client TCP à la fois.

## Vérifications faites
Contrôlé dans le code source d'ESPHome et avec `esphome config` (2026.11.1) :
- `usb_uart` gère le FTDI : types `FT232` (0x0403:0x6001, 1 canal), `FT2232`, `FT4232`. Le RFXtrx est un FT232, donc le VID/PID par défaut convient. Le driver est `ft23xx.cpp`.
- Seuls les ESP32-S2, S3, P4 (et variantes récentes) ont l'USB hôte.
- `uart_tcp` (role `server`) est un composant natif ESPHome et accepte un canal `usb_uart` comme `uart_id`. Le composant externe `stream_server` n'est donc plus nécessaire.
- La configuration est valide (`esphome config`).

## Non vérifié
- Compilation du firmware (réseau de la session bloqué) et test sur le matériel réel.
- Alimentation : le port OTG de la carte peut ne pas fournir de 5 V au RFXCOM (voir Branchement).
- Si le RFXCOM n'est pas détecté, passer le logger en `DEBUG` pour voir l'énumération USB. Repli : UART câblé sur la carte du RFXCOM (38400 8N1), en remplaçant `usb_uart` par `uart`.
