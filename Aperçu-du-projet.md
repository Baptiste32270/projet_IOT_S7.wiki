# Aperçu du projet

Le système du groupe F réunit un PC, une Raspberry Pi 4 et trois cartes ESP32 DFRobot FireBeetle, reliés au réseau WiFi de l'école (`iot`).

> 📷 **Capture à ajouter :** schéma d'architecture (PC, Raspberry Pi, 3 ESP32, adresses IP, liaison I2C master/slave).

## Équipements et adresses

| Équipement | Rôle | Adresse IP | Adresse MAC |
|---|---|---|---|
| Raspberry Pi 4 | Broker MQTT Mosquitto (port 1883) + Node-RED (port 1880) | 172.18.32.46 | *à compléter* |
| ESP32 n°1 | Slave I2C (adresse `0x55`) | 172.20.10.13 | 08:f9:e0:01:0f:64 |
| ESP32 n°2 | Master I2C | *à compléter* | 24:dc:c3:14:41:30 |
| ESP32 n°3 | *à compléter* | *à compléter* | 24:dc:c3:14:3e:14 |

## Fonctionnement

- Le PC accède à la Raspberry Pi en SSH (Kitty) et à Node-RED sur `http://172.18.32.46:1880`.
- Les ESP32 échangent avec Node-RED par MQTT, via le broker de la Raspberry Pi (voir [[Topics MQTT]]).
- L'ESP32 n°2 (master) et l'ESP32 n°1 (slave) communiquent par bus I2C (voir [[Schéma électrique]]).
- L'oxymètre DFRobot mesure la SpO2 et la fréquence cardiaque (voir [[Composants]]).
