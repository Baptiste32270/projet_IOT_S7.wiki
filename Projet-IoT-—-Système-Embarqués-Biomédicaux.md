* **Auteurs :** Clément Salva & Baptiste

## Sommaire
* [Home](#projet-iot--système-de-monitoring-santé-distribué-3-esp32)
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
Le système s'articule autour de trois nœuds ESP32 indépendants connectés au broker MQTT (`172.18.32.46`) :
1. **ESP32 N°1 — Environnement :** Mesure la température et l'humidité ambiante (DHT11).
2. **ESP32 N°2 — Pilotage & Alerte :** Gère la LED physique d'alarme et le bouton poussoir d'acquittement (`button1`).
3. **ESP32 N°3 — Oxymètre (Esclave) :** Acquiert la fréquence cardiaque (BPM) et la saturation pulsée en oxygène ($\text{SpO}_2$).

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
| Nœud | Composant | Référence / Type | Rôle |
| :--- | :--- | :--- | :--- |
| **ESP32 N°1** | Microcontrôleur + Capteur | ESP32 DevKit + DHT11 | Acquisition température et humidité |
| **ESP32 N°2** | Microcontrôleur + Actionneur | ESP32 DevKit + LED ($220\,\Omega$) + Bouton poussoir | Signalisation d'alarme et acquittement manuel |
| **ESP32 N°3** | Microcontrôleur + Capteur | ESP32 DevKit + Oxymètre I2C | Mesure du rythme cardiaque (BPM) et $\text{SpO}_2$ |

---

## Schémas électriques
| Nœud ESP32 | Composant | Broche Composant | Broche ESP32 |
| :--- | :--- | :--- | :--- |
| **ESP32 N°1** | DHT11 | VCC / DATA / GND | `3.3V` / `GPIO ...` / `GND` |
| **ESP32 N°2** | LED Alarme | Anode (+) / Cathode (-) | `GPIO ...` / `GND` (via $220\,\Omega$) |
| **ESP32 N°2** | Bouton poussoir | Signal / Masse | `GPIO ...` / `GND` |
| **ESP32 N°3** | Oxymètre (I2C) | VCC / GND / SDA / SCL | `3.3V` / `GND` / `GPIO 21` / `GPIO 22` |

*(Insérer ici les images des schémas électriques)*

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

*(Insérer ici la capture d'écran du flow Node-RED et le lien vers `flows.json`)*

---

## Démonstration
L'interface **Monitoring Santé** (Dashboard 2.0) regroupe en trois colonnes : **Centre de contrôle** (`Seuil`, `LED`), **Données Oxymètre** (`SpO2`, `Fréquence Cardiaque`, `Variation BPM`) et **Données Météo** (`Température`, `Humidité`).

### Scénario de validation
1. **État nominal :** Seuil fixé à `150` BPM, mesure à `145` BPM → LED éteinte (`off`).
2. **Dépassement de seuil :** Seuil abaissé à `60` BPM avec mesure à `81` BPM → switch Dashboard sur `ON` et allumage immédiat de la LED physique.
3. **Acquittement matériel :** Appui sur le bouton poussoir de l'ESP32 → extinction immédiate de la LED jusqu'au prochain franchissement de seuil.

*(Insérer ici la capture d'écran du Dashboard 2.0 et de la maquette)*

---

## Progression des TP (TP 1 à TP 3)
| Étape | Thème | Réalisations techniques |
| :--- | :--- | :--- |
| **TP 1** | **Capteurs & GPIO** | Initialisation des entrées/sorties ESP32, lecture locale du DHT11, test du bouton poussoir et pilotage de la LED. |
| **TP 2** | **Connectivité MQTT & Node-RED** | Connexion Wi-Fi, dialogue avec le broker Mosquitto (`172.18.32.46`), publication météo (`esp32/DHT11/...`) et commande LED à distance (`esp32/output`). |
| **TP 3** | **Système distribué & Alarme** | Ajout du 3e ESP32 oxymètre (`esp32/slave/bpm`, `esp32/slave/spo2`), migration vers Dashboard 2.0, seuil d'alarme dynamique et acquittement matériel via `esp32/button1`. |