* **Auteurs :** Asma, Baptiste, Clément


## Sommaire
  * [Introduction](#introduction)
  * [Aperçu du projet](#aperçu-du-projet)
  * [Prérequis](#prérequis)
  * [Composants](#composants)
  * [Schémas électriques](#schémas-électriques)
  * [Code](#code)
  * [Flow Node-RED](#flow-node-red)
  * [Démonstration](#démonstration)
  * [Progression des TP (TP 1 à TP 3)](#progression-des-tp-tp-1-à-tp-3)

---

## Introduction
Dans le cadre de la télésurveillance médicale, la collecte continue des constantes physiologiques (fréquence cardiaque en BPM, saturation en oxygène $\text{SpO}_2$) couplée aux paramètres environnementaux (température, humidité) permet de détecter précocement toute dégradation clinique.

Ce projet met en œuvre une architecture IoT distribuée reposant sur **trois microcontrôleurs ESP32** communicant en temps réel via le protocole **MQTT** avec un serveur **Node-RED (Dashboard 2.0)**, intégrant une gestion dynamique des seuils d'alerte et un acquittement matériel au chevet.

---

## Aperçu du projet
Le système s'articule autour de trois nœuds ESP32 répartis entre le réseau Wi-Fi (broker MQTT `172.18.32.46`) et un bus filaire I2C :
1. **ESP32 N°1 — Slave (Capteurs) :** Acquiert l'ensemble des mesures environnementales et biométriques (DHT11 : température/humidité, et oxymètre : BPM/SpO2) et les transmet au Master via le bus I2C (hors Wi-Fi).
2. **ESP32 N°2 — Master (Passerelle) :** Reçoit les données du Slave en I2C et les publie en Wi-Fi vers le broker MQTT.
3. **ESP32 N°3 — Autonome (Actionneurs & IHM locale) :** Connecté directement au broker MQTT, il pilote la LED physique d'alarme (`esp32/output`) et gère le bouton poussoir d'acquittement (`esp32/button1`).
<img width="1000" height="650" alt="Frame 1" src="https://github.com/user-attachments/assets/432abc93-ac26-4bb8-8830-bfe0b3b9d33f" />

### Cartographie des Topics MQTT
| Topic MQTT | Direction | Rôle | Format / Exemple |
| :--- | :--- | :--- | :--- |
| `esp32/DHT11/temperature` | ESP32 → Node-RED | Température ambiante | `22.4` (°C) |
| `esp32/DHT11/humidity` | ESP32 → Node-RED | Humidité relative | `48.0` (%) |
| `esp32/slave/bpm` | ESP32 → Node-RED | Fréquence cardiaque | `81` (BPM) |
| `esp32/slave/spo2` | ESP32 → Node-RED | Saturation en oxygène | `98` (%) |
| `esp32/button1` | ESP32 → Node-RED | Acquittement manuel de l'alarme | `"1"` / `"on"` |
| `esp32/output` | Node-RED → ESP32 | Commande d'allumage de la LED | `"on"` / `"off"` |

---

## Prérequis
* **Logiciels :** Arduino IDE (v2.x) avec support cartes **ESP32 by Espressif Systems**, **Node-RED** avec module **Dashboard 2.0** (`@flowfuse/node-red-dashboard`), broker **Mosquitto** (`172.18.32.46:1883`).
* **Bibliothèques Arduino :** `WiFi.h`, `PubSubClient.h`, `DHT.h`, `Wire.h`.

---

## Composants

| Nœud | Carte / Adresse MAC | Composants câblés | Rôle dans le système |
| :--- | :--- | :--- | :--- |
| **ESP32 N°1 (SLAVE)** | DFRobot FireBeetle ESP32<br>`08:f9:e0:01:0f:64` | Capteur **DHT11** + **Oxymètre I2C** | Acquisition de toutes les mesures (Température, Humidité, BPM, $\text{SpO}_2$) et envoi au Master via le bus I2C |
| **ESP32 N°2 (MASTER)** | DFRobot FireBeetle ESP32<br>`24:dc:c3:14:41:30` | *Aucun périphérique* (liaison filaire I2C uniquement) | Passerelle pure : réception des trames I2C du Slave et publication MQTT vers le broker (`172.18.32.46`) |
| **ESP32 N°3** | DFRobot FireBeetle ESP32<br>`24:dc:c3:14:3e:14` | **LED Alarme** ($220\,\Omega$) + **Bouton poussoir** | Signalisation visuelle d'alerte (`esp32/output`) et acquittement manuel (`esp32/button1`) |

---

## Schémas électriques

| Nœud ESP32 | Composant / Liaison | Broche Composant | Broche FireBeetle ESP32 |
| :--- | :--- | :--- | :--- |
| **ESP32 N°1 (SLAVE)** | Capteur DHT11 | VCC / DATA / GND | `3.3V` / `GPIO ...` / `GND` |
| **ESP32 N°1 (SLAVE)** | Oxymètre (Bus I2C capteur) | VCC / GND / SDA / SCL | `3.3V` / `GND` / `GPIO 21` / `GPIO 22` |
| **ESP32 N°1 ↔ ESP32 N°2** | Bus I2C inter-cartes (Slave ↔ Master) | SDA / SCL / GND | `GPIO 21` ↔ `GPIO 21` / `GPIO 22` ↔ `GPIO 22` / `GND` commun |
| **ESP32 N°3** | LED Alarme | Anode (+) / Cathode (-) | `GPIO ...` / `GND` (via $220\,\Omega$) |
| **ESP32 N°3** | Bouton poussoir | Signal / Masse | `GPIO ...` / `GND` |

---

## Code
### 1. Codes embarqués (C++ / Arduino)
* `esp32_meteo_dht11.ino` : Lecture périodique du DHT11 et publication sur `esp32/DHT11/temperature` et `esp32/DHT11/humidity`.
* `esp32_pilotage_alarme.ino` : Abonnement au topic `esp32/output` (allumage LED sur `"on"`/`"off"`) et publication de l'état du bouton sur `esp32/button1`.
* `esp32_slave_oxymetre.ino` : Acquisition des valeurs BPM et $\text{SpO}_2$ et publication sur `esp32/slave/bpm` et `esp32/slave/spo2`.

### 2. Logique métier Node-RED (`function 2`)
Le nœud **`function 2`** centralise la détection d'alarme via le contexte de flux (`flow.get` / `flow.set`) :
* **Mise à jour du seuil :** Enregistre la valeur saisie dans le widget `Seuil Alarme BPM` et réarme l'alarme.
* **Comparaison temps réel :** Déclenche l'état d'alerte (`"on"`) dès que `bpm > seuilBpm` et que l'alerte n'a pas été acquittée.
* **Acquittement & réarmement :** Un appui sur `esp32/button1` coupe la LED (`alarme_acquittee = true`). Le système se réarme automatiquement dès que le BPM redescend sous le seuil.

---

## Flow Node-RED
Le flux (`Flux 1`) s'organise en trois branches :
1. **Météo :** `esp32/DHT11/temperature` et `esp32/DHT11/humidity` vers deux graphiques temporels (`chart`).
2. **Oxymètre & Alarme :** `esp32/slave/bpm`, `esp32/button1` et `Seuil Alarme BPM` vers **`function 2`** (2 sorties) :
   * *Sortie 1 :* Jauge `Fréquence Cardiaque` + courbe `Variation BPM` (axe *Timescale*, série `BPM`).
   * *Sortie 2 :* Switch `LED status` (mode traversant) → publication MQTT `esp32/output`.
3. **Saturation :** `esp32/slave/spo2` vers la jauge `SpO2` (plage 70–100 %).
<img width="938" height="751" alt="Sans titre (1)" src="https://github.com/user-attachments/assets/189227c3-4a93-42bd-9880-e5d016416e8e" />


---

## Démonstration
L'interface **Monitoring Santé** (Dashboard 2.0) regroupe en trois colonnes : **Centre de contrôle** (`Seuil`, `LED`), **Données Oxymètre** (`SpO2`, `Fréquence Cardiaque`, `Variation BPM`) et **Données Météo** (`Température`, `Humidité`).

### Scénario de validation
1. **État nominal :** Seuil fixé à `150` BPM, mesure à `145` BPM → LED éteinte (`off`).
2. **Dépassement de seuil :** Seuil abaissé à `60` BPM avec mesure à `81` BPM → switch Dashboard sur `ON` et allumage immédiat de la LED physique.
3. **Acquittement matériel :** Appui sur le bouton poussoir de l'ESP32 → extinction immédiate de la LED jusqu'au prochain franchissement de seuil.

<img width="1000" height="650" alt="Sans titre" src="https://github.com/user-attachments/assets/45f01b63-08a7-49ef-b25d-049c30b337b9" />

---

## Progression des TP (TP 1 à TP 3)

### TP 1 — Prise en main matérielle, GPIO & Déploiement Serveur
* **Environnement & Cartes :** Configuration de l'IDE Arduino pour les cartes **DFRobot FireBeetle ESP32** et installation du système d'exploitation Linux sur le **Raspberry Pi 4**.
* **Identification réseau :** Relevé des adresses MAC des trois cartes ESP32 (`08:f9:e0:01:0f:64`, `24:dc:c3:14:41:30`, `24:dc:c3:14:3e:14`) et attribution de l'IP fixe du Raspberry Pi (`172.18.32.46`).
* **Tests locaux sur breadboard :** Câblage et validation unitaire des entrées/sorties numériques : clignotement d'une LED (`OUTPUT`), lecture d'un bouton poussoir (`INPUT_PULLUP`) et acquisition série des trames de température/humidité du capteur **DHT11**.

### TP 2 — Connectivité Wi-Fi, Protocole MQTT & Supervision Node-RED
* **Infrastructure réseau :** Déploiement et configuration du broker **Eclipse Mosquitto** (port TCP `1883`) et du serveur **Node-RED** (port `1880`) sur le Raspberry Pi 4 hébergé en salle serveur.
* **Dialogue bidirectionnel :** Connexion des cartes FireBeetle au réseau local Wi-Fi via `WiFi.h` et implémentation du client `PubSubClient` avec reconnexion automatique.
* **Premiers flux :** Publication périodique des données environnementales sur `esp32/DHT11/temperature` et `esp32/DHT11/humidity`, couplée au pilotage à distance de la LED (`esp32/output`) et à la remontée d'état du bouton (`esp32/button1`).

### TP 3 — Architecture Multi-Nœuds (Bus I2C), Dashboard 2.0 & Logique d'Alarme
* **Bus I2C Master / Slave :** Regroupement de l'ensemble des capteurs (DHT11 + oxymètre biométrique BPM / $\text{SpO}_2$) sur l'**ESP32 N°1 (Slave)** et mise en place d'une liaison filaire I2C (`SDA`/`SCL`) vers l'**ESP32 N°2 (Master)** agissant comme passerelle pure vers les topics MQTT (`esp32/slave/bpm`, `esp32/slave/spo2`, `esp32/DHT11/...`), tandis que l'**ESP32 N°3** reste dédié aux actionneurs locaux (LED et bouton).
* **Logique d'alerte dynamique (`function 2`) :** Programmation en JavaScript d'une machine à états utilisant le contexte de flux (`flow.get` / `flow.set`) pour comparer en temps réel le BPM reçu au seuil défini par l'utilisateur, déclencher la LED d'alerte en cas de dépassement (`bpm > seuilBpm`), gérer l'acquittement matériel via le bouton physique (`esp32/button1`) et réarmer automatiquement l'alarme dès le retour sous le seuil.
* **Interface Dashboard 2.0 :** Structuration ergonomique de l'interface **Monitoring Santé** en trois colonnes fonctionnelles (*Centre de contrôle*, *Données Oxymètre*, *Données Météo*) intégrant jauges temps réel, courbes historiques (*Timescale*) et commandes interactives[cite: 2, 7].