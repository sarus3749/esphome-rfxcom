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
Intégration **RFXCOM** > connexion réseau, hôte = IP de l'ESP32, port `6638`.

## À vérifier (non testé)
- Type `ft23xx` et options `usb_uart` : voir https://esphome.io/components/usb_uart/
- Compatibilité de `stream_server` (oxan) avec un canal `usb_uart`.
- Repli si le FTDI n'est pas géré : UART câblé sur la carte du RFXCOM (38400 8N1), en remplaçant `usb_uart` par `uart`.
