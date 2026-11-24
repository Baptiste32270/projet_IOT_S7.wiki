# TP2
## Kitty
- username : bac
- password : bacfie4;
- passphrase : baptisteasmaclement

---

## Côté Raspberry Pi
| Étape | Commande / action | Résultat |
|---|---|---|
| IP de la RaspPi | `ip a` | 172.18.32.46 |
| Activer SSH | `sudo service ssh start` | |
| Test réseau depuis le PC | `ping 172.18.32.46` | |
| Connexion à distance | SSH via Kitty | |
| Node-RED | guide *getting-started-node-red-raspberry-pi* + *NodeRED-setup* | accessible sur `http://172.18.32.46:1880` ? |
| Mosquitto | guide *how-to-install-mosquitto-broker-on-raspberry-pi* (accès distant **sans** authentification) | écoute sur le port 1883 ? |

## Côté ESP32
Code de départ : repository `TpMqttNodeRed` (lien Moodle), `TODO` complétés (SSID, mot de passe WiFi, IP du broker).

| Circuit | Dossier | ESP32 utilisé | Topic MQTT | Résultat |
|---|---|---|---|---|
| Bouton | `esp32Button/src` | ……… | ……… | |
| Température/humidité DHT11 | `esp32dht11/src` | ……… | ……… | |
| LED | `esp32led/src` | ……… | ……… | |

## Tests et résultats
- Appui sur le bouton → message reçu dans Node-RED ? ………
- Valeurs DHT11 affichées ? ………
- LED commandée depuis Node-RED ? ………

## Problèmes / solutions
- ……… → ………
