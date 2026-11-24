# Topics MQTT

**Broker :** Mosquitto sur la Raspberry Pi, `172.18.32.46`, port `1883` · **WiFi :** `iot`

| Topic | Sens | Contenu | Code |
|---|---|---|---|
| `esp32/button1` | ESP32 → Node-RED | État du bouton poussoir | `bouton_poussoir`, `led_et_bouton` |
| `esp32/DHT11/temperature` | ESP32 → Node-RED | Température mesurée par le DHT11 | `capteur_temp` |
| `esp32/DHT11/humidity` | ESP32 → Node-RED | Humidité mesurée par le DHT11 | `capteur_temp` |
| `esp32/output` | Node-RED → ESP32 | `on` / `off` pour allumer ou éteindre la LED | `led`, `led_et_bouton` |

## Node-RED

Node-RED est accessible sur `http://172.18.32.46:1880`.

> 📷 **Capture à ajouter :** flow Node-RED (nœuds `mqtt in` / `mqtt out` reliés au broker 172.18.32.46).

> 📷 **Capture à ajouter :** dashboard Node-RED (bouton, température, humidité, commande de la LED).
