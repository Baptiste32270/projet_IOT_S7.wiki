# Prérequis

## Logiciels

- **Arduino IDE** (ou VSCode / PlatformIO) avec le board **« DFRobot FireBeetle ESP32 »** installé (tutoriel donné sur Moodle)
- **Raspberry Pi 4 sous Linux**, avec **Node-RED** (port 1880) et le broker **Mosquitto** (port 1883)
- **Kitty** sur le PC de salle, pour se connecter en SSH à la Raspberry Pi

## Librairies utilisées dans nos codes

| Librairie | Utilisée dans |
|---|---|
| `WiFi`, `esp_wifi`, `Wire` (fournies avec le board ESP32) | adresseIP, adresseMAC, codes MQTT, code_master, code_slave |
| `PubSubClient` (client MQTT) | bouton_poussoir, capteur_temp, led, led_et_bouton |
| `DHT sensor library` (Adafruit) | capteur_temp |
| `DFRobot_BloodOxygen_S` (DFRobot) | oxymetre |

> 📷 **Capture à ajouter :** board FireBeetle ESP32 sélectionné dans l'IDE Arduino.
