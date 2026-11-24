# Tutoriel complet – Projet IoT S7 (Groupe F)

## Sommaire
1. [Aperçu du projet](#1-aperçu-du-projet)
2. [Prérequis](#2-prérequis)
3. [Composants](#3-composants)
4. [Schéma électrique](#4-schéma-électrique)
5. [MQTT](#5-mqtt)
6. [Firmware](#6-firmware)
7. [Flow Node-RED](#7-flow-node-red)
8. [Dashboard](#8-dashboard)
9. [Démonstration](#9-démonstration)
10. [Conclusion](#10-conclusion)

## 1. Aperçu du projet

Le système du groupe F réunit un PC, une Raspberry Pi 4 et trois cartes ESP32 DFRobot FireBeetle, reliés au réseau WiFi de l'école (`iot`).

> 📷 **Capture à ajouter :** schéma d'architecture (PC, Raspberry Pi, 3 ESP32, adresses IP, liaison I2C master/slave).

### Équipements et adresses

| Équipement | Rôle | Adresse IP | Adresse MAC |
|---|---|---|---|
| Raspberry Pi 4 | Broker MQTT Mosquitto (port 1883) + Node-RED (port 1880) | 172.18.32.46 | *à compléter* |
| ESP32 n°1 | Slave I2C (adresse `0x55`) | 172.20.10.13 | 08:f9:e0:01:0f:64 |
| ESP32 n°2 | Master I2C | *à compléter* | 24:dc:c3:14:41:30 |
| ESP32 n°3 | *à compléter* | *à compléter* | 24:dc:c3:14:3e:14 |

### Fonctionnement

- Le PC accède à la Raspberry Pi en SSH (Kitty) et à Node-RED sur `http://172.18.32.46:1880`.
- Les ESP32 échangent avec Node-RED par MQTT, via le broker de la Raspberry Pi (voir [5. MQTT](#5-mqtt)).
- L'ESP32 n°2 (master) et l'ESP32 n°1 (slave) communiquent par bus I2C (voir [4. Schéma électrique](#4-schéma-électrique)).
- L'oxymètre DFRobot mesure la SpO2 et la fréquence cardiaque (voir [3. Composants](#3-composants)).

## 2. Prérequis

### Logiciels

- **Arduino IDE** (ou VSCode / PlatformIO) avec le board **« DFRobot FireBeetle ESP32 »** installé (tutoriel donné sur Moodle)
- **Raspberry Pi 4 sous Linux**, avec **Node-RED** (port 1880) et le broker **Mosquitto** (port 1883)
- **Kitty** sur le PC de salle, pour se connecter en SSH à la Raspberry Pi

### Librairies utilisées dans nos codes

| Librairie | Utilisée dans |
|---|---|
| `WiFi`, `esp_wifi`, `Wire` (fournies avec le board ESP32) | adresseIP, adresseMAC, codes MQTT, code_master, code_slave |
| `PubSubClient` (client MQTT) | bouton_poussoir, capteur_temp, led, led_et_bouton |
| `DHT sensor library` (Adafruit) | capteur_temp |
| `DFRobot_BloodOxygen_S` (DFRobot) | oxymetre |

> 📷 **Capture à ajouter :** board FireBeetle ESP32 sélectionné dans l'IDE Arduino.

## 3. Composants

| Composant | Quantité | Rôle |
|---|---|---|
| ESP32 DFRobot FireBeetle | 3 | n°1 : slave I2C · n°2 : master I2C · n°3 : *à compléter* |
| Raspberry Pi 4 | 1 | Broker MQTT (Mosquitto) + Node-RED |
| Oxymètre DFRobot (MAX30102), liaison I2C `0x57` | 1 | Mesure de la SpO2 et de la fréquence cardiaque |
| Capteur DHT11 | 1 | Mesure de la température et de l'humidité |
| LED | 1 | Sortie commandée depuis Node-RED |
| Résistance | 1 | En série avec la LED (valeur : *à compléter*) |
| Bouton poussoir | 1 | Entrée lue par l'ESP32 |
| Breadboards, fils de connexion, câbles micro-USB | — | Montage et alimentation des ESP32 |

> 📷 **Capture à ajouter :** photo du montage LED + bouton.

> 📷 **Capture à ajouter :** photo du montage avec les deux ESP32 (I2C), l'oxymètre et le DHT11.

## 4. Schéma électrique

Les broches ci-dessous viennent de nos codes (dossiers du repo).

### Montage LED + bouton

> 📷 **Capture à ajouter :** schéma du montage LED + bouton (Wokwi ou Cirkit Designer).

| Composant | Broche ESP32 | Câblage | Code |
|---|---|---|---|
| LED | IO25 | IO25 → résistance → anode, cathode → GND | `led_et_bouton`, `led` |
| Bouton poussoir | IO26 | Une patte sur IO26, l'autre sur GND (`INPUT_PULLUP`) | `led_et_bouton` |

*Dans le code `bouton_poussoir`, le bouton est sur IO25.*

### Capteur DHT11

| DHT11 | Broche ESP32 | Code |
|---|---|---|
| DATA | IO25 | `capteur_temp` |
| VCC | *à compléter* | — |
| GND | GND | — |

### Bus I2C entre les deux ESP32 et oxymètre

> 📷 **Capture à ajouter :** schéma du montage I2C (2 ESP32 + oxymètre + DHT11).

| Liaison | ESP32 n°1 (slave, `0x55`) | ESP32 n°2 (master) | Oxymètre (`0x57`) |
|---|---|---|---|
| SDA | IO21 | IO21 | SDA |
| SCL | IO22 | IO22 | SCL |
| GND | GND | GND | GND |
| Alimentation | USB | USB | VCC → 3V3 |

*IO21 / IO22 : broches I2C par défaut de l'ESP32, utilisées par `Wire.begin()` dans `code_master`, `code_slave` et `oxymetre`. Branchement de l'oxymètre sur l'ESP32 n°2 : à vérifier sur le montage.*

## 5. MQTT

**Broker :** Mosquitto sur la Raspberry Pi, `172.18.32.46`, port `1883` · **WiFi :** `iot`

| Topic | Sens | Contenu | Code |
|---|---|---|---|
| `esp32/button1` | ESP32 → Node-RED | État du bouton poussoir | `bouton_poussoir`, `led_et_bouton` |
| `esp32/DHT11/temperature` | ESP32 → Node-RED | Température mesurée par le DHT11 | `capteur_temp` |
| `esp32/DHT11/humidity` | ESP32 → Node-RED | Humidité mesurée par le DHT11 | `capteur_temp` |
| `esp32/output` | Node-RED → ESP32 | `on` / `off` pour allumer ou éteindre la LED | `led`, `led_et_bouton` |

## 6. Firmware

Les codes des ESP32 sont listés, avec leur rôle, dans la page [[Code source]].

*À compléter par le groupe.* Explication du firmware final du projet (parties importantes du code).

> 📷 **Capture à ajouter :** extrait du code ou Serial Monitor du firmware final.

## 7. Flow Node-RED

Node-RED est accessible sur `http://172.18.32.46:1880`.

*À compléter par le groupe.* Explication des blocs du flow.

> 📷 **Capture à ajouter :** flow Node-RED (nœuds `mqtt in` / `mqtt out` reliés au broker 172.18.32.46).

## 8. Dashboard

Le dashboard Node-RED **« Monitoring Santé »** regroupe les données des capteurs et les commandes :

| Bloc | Contenu |
|---|---|
| **Centre de contrôle** | Interrupteur pour allumer / éteindre la **LED** |
| **Capteur Oxymètre** | Jauge **SpO2** (en %, échelle de 70 à 100) et jauge **Fréquence cardiaque** (en bpm, échelle de 0 à 150) |
| **Pilotage et Alarmes** | *À compléter (bloc encore vide sur la capture).* |
| **Données Météo** | Graphiques de la **température** et de l'**humidité** (DHT11) en fonction du temps |

Exemple de valeurs affichées sur la capture : SpO2 = 97 %, fréquence cardiaque = 117 bpm, température ≈ 21,8–21,9 °C.

<img width="1919" height="894" alt="eb7fc1ae-af0d-4dcb-8754-dec19cdba360" src="https://github.com/user-attachments/assets/01521586-7031-468f-96e5-2195acc8d3c9" />

## 9. Démonstration

*À compléter par le groupe.*

> 📷 **Capture à ajouter :** photo ou vidéo du système en fonctionnement.

## 10. Conclusion

*À compléter par le groupe.*
