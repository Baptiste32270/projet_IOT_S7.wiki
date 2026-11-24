# TP2
## Kitty
- username : bac
- password : bacfie4;
- passphrase : baptisteasmaclement

---

## Côté Raspberry Pi
- Adresse IP : `172.18.32.46` (commande `ip a`)
- Connexion à distance en SSH via Kitty
- Node-RED installé (port 1880) et broker MQTT Mosquitto installé (port 1883)

## Côté ESP32
Dans chaque code, le WiFi `iot` et l'adresse du broker MQTT `172.18.32.46` (port 1883) ont été renseignés.

| Circuit | Code | Topic MQTT | Sens |
|---|---|---|---|
| Bouton poussoir | [`bouton_poussoir`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/bouton_poussoir) | `esp32/button1` | ESP32 → Node-RED |
| Température/humidité DHT11 (broche 25) | [`capteur_temp`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/capteur_temp) | `esp32/DHT11/temperature` et `esp32/DHT11/humidity` | ESP32 → Node-RED |
| LED | [`led`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led) | `esp32/output` (message `on` / `off`) | Node-RED → ESP32 |
| LED + bouton | [`led_et_bouton`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led_et_bouton) | `esp32/button1` et `esp32/output` | dans les deux sens |

Code pour récupérer l'adresse IP d'un ESP32 : [`adresseIP`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/adresseIP)

## Résultats des tests
- Appui sur le bouton → message reçu dans Node-RED sur `esp32/button1`
- Température et humidité DHT11 affichées dans Node-RED
- LED allumée / éteinte depuis Node-RED via `esp32/output`
