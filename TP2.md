# TP2
## Kitty
- username : bac
- password : bacfie4;
- passphrase : baptisteasmaclement

---

## Côté Raspberry Pi
| Étape | Commande / action | Résultat |
|---|---|---|
| IP de la RaspPi | `ip a` | 172.18.32.46 ✅ |
| Activer SSH | `sudo service ssh start` | ✅ |
| Test réseau depuis le PC | `ping 172.18.32.46` | réponses reçues ✅ |
| Connexion à distance | SSH via Kitty | ✅ |
| Node-RED | guide *getting-started-node-red-raspberry-pi* + *NodeRED-setup* | accessible sur `http://172.18.32.46:1880` ✅ |
| Mosquitto | guide *how-to-install-mosquitto-broker-on-raspberry-pi* (accès distant **sans** authentification) | broker actif sur le port 1883 ✅ |

## Côté ESP32
Code de départ : repository `TpMqttNodeRed` (lien Moodle). Dans chaque code, les `TODO` ont été complétés : WiFi `iot` et adresse du broker MQTT `172.18.32.46` (port 1883).

| Circuit | Code dans le repo | Topic MQTT | Sens | Résultat |
|---|---|---|---|---|
| Bouton poussoir | [`bouton_poussoir`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/bouton_poussoir) | `esp32/button1` | ESP32 → Node-RED (publish) | ✅ |
| Température/humidité DHT11 (broche 25) | [`capteur_temp`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/capteur_temp) | `esp32/DHT11/temperature` et `esp32/DHT11/humidity` | ESP32 → Node-RED (publish) | ✅ |
| LED | [`led`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led) | `esp32/output` (message `on` / `off`) | Node-RED → ESP32 (subscribe) | ✅ |
| LED + bouton sur la même carte | [`led_et_bouton`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led_et_bouton) | `esp32/button1` et `esp32/output` | dans les deux sens | ✅ |

## Tests et résultats
- Appui sur le bouton → message reçu dans Node-RED sur `esp32/button1` ✅
- Température et humidité DHT11 affichées dans Node-RED ✅
- LED allumée / éteinte depuis Node-RED via `esp32/output` ✅

## Problèmes / solutions
- Aucun problème bloquant : tous les tests du TP2 ont fonctionné.
