# TP3

---

## 1. Bus I2C entre deux ESP32 (figure imposée)
- **Master :** ESP32 n°2 (24:dc:c3:14:41:30) – code [`code_master`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_master)
- **Slave :** ESP32 n°1 (08:f9:e0:01:0f:64) – code [`code_slave`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_slave), adresse I2C `0x55` (`I2C_DEV_ADDR`)
- **Câblage :** SDA IO21 ↔ IO21 · SCL IO22 ↔ IO22 · GND ↔ GND

**Fonctionnement :**
- Le **slave** garde un code d'erreur et le renvoie au master quand celui-ci le demande (`Wire.onRequest`). Il affiche aussi les commandes reçues du master (`Wire.onReceive`).
- Pour le test, le slave **simule** une erreur : son code augmente de 1 toutes les **5 secondes**, de 0 à 10, puis recommence à 0.
- Le **master** demande **1 octet** au slave toutes les **2 secondes** (`Wire.requestFrom`) et affiche sur le Serial Monitor le code reçu et sa description.
- Si le slave ne répond pas, le master affiche : « Erreur : aucune reponse du Slave ».

**Cas d'utilisation dans notre projet :** le slave surveille l'état du système (WiFi, capteur, température, alimentation…) et transmet un code d'erreur au master, qui l'interprète.

**Table des codes d'erreur (commune au master et au slave) :**
| Code | Constante | Description |
|---|---|---|
| 0 | `ERR_NONE` | Aucune erreur |
| 1 | `ERR_WIFI_LOST` | Perte du WiFi |
| 2 | `ERR_SENSOR_DISCONNECT` | Capteur non connecté |
| 3 | `ERR_SENSOR_READ` | Erreur de lecture du capteur |
| 4 | `ERR_TEMP_LIMIT` | Température hors limites |
| 5 | `ERR_LOW_VOLTAGE` | Tension d'alimentation insuffisante |
| 6 | `ERR_SERIAL_LOST` | Perte de la communication série |
| 7 | `ERR_LOW_MEMORY` | Mémoire insuffisante |
| 8 | `ERR_I2C` | Erreur de communication I2C |
| 9 | `ERR_WATCHDOG` | Watchdog déclenché |
| 10 | `ERR_UNKNOWN` | Erreur système inconnue |
| autre | — | Code erreur non répertorié |

## 2. Capteur biomédical : oxymètre
- **Capteur :** oxymètre DFRobot (MAX30102), bibliothèque `DFRobot_BloodOxygen_S` – code [`oxymetre`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/oxymetre)
- **Communication :** I2C, adresse `0x57`
- **Mesures affichées sur le Serial Monitor :** SpO2 (saturation en oxygène, en %), fréquence cardiaque (battements/min) et température de la carte capteur (°C)
- **Fréquence de mise à jour :** toutes les 4 secondes

## 3. Résultats des tests
| Test | Résultat attendu | Résultat obtenu | ✅/❌ |
|---|---|---|---|
| Initialisation des deux cartes | « ESP32 Master initialise » et « ESP32 Slave initialise » | Messages affichés | ✅ |
| Échange I2C master ↔ slave | Le master reçoit un code toutes les 2 s | Code et description affichés toutes les 2 s | ✅ |
| Simulation des erreurs | Le code passe de 0 à 10 puis revient à 0 | Toutes les descriptions s'affichent | ✅ |
| Oxymètre | « init success! » puis SpO2, fréquence cardiaque et température | Valeurs affichées toutes les 4 s | ✅ |

## 4. Problèmes / solutions
- Aucun problème bloquant : tous les tests du TP3 ont fonctionné.

## 5. Suite prévue
- Envoyer les mesures de l'oxymètre par MQTT jusqu'à Node-RED (le code actuel les affiche seulement sur le Serial Monitor).
