# TP4 – Avancement du projet

## État du projet (d'après le code du repo, dernier commit le 20/11/2026)
| Brique | État | Code |
|---|---|---|
| Infrastructure : Raspberry Pi + Mosquitto + Node-RED | ✅ fonctionne (voir [[TP2]]) | — |
| Échange MQTT ESP32 ↔ Node-RED (bouton, DHT11, LED) | ✅ fonctionne (voir [[TP2]]) | [`bouton_poussoir`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/bouton_poussoir), [`capteur_temp`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/capteur_temp), [`led`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led), [`led_et_bouton`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led_et_bouton) |
| Bus I2C master ↔ slave (figure imposée) | ✅ échange des codes d'erreur, pour l'instant simulés (voir [[TP3]]) | [`code_master`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_master), [`code_slave`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_slave) |
| Capteur biomédical : oxymètre (SpO2, fréquence cardiaque) | ✅ mesures lues sur le Serial Monitor (voir [[TP3]]) | [`oxymetre`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/oxymetre) |
| Envoi des mesures de l'oxymètre en MQTT vers Node-RED | ❌ pas encore dans le code | — |
| Codes d'erreur liés à de vrais événements (au lieu de la simulation) | ❌ pas encore dans le code | — |
| 3e ESP32 dans le montage final | ❌ pas encore dans le code | — |
| TinyML (figure imposée) | ❌ rien dans le repo pour l'instant | — |

## Prochaines étapes (d'après les consignes du projet)
1. Envoyer la SpO2 et la fréquence cardiaque de l'oxymètre en MQTT et les afficher dans Node-RED.
2. Relier les codes d'erreur du slave à de vrais événements (capteur non connecté, erreur de lecture, perte du WiFi…) au lieu de la simulation.
3. Intégrer les 3 ESP32 dans le montage final (le projet doit en comporter 3, dont 2 reliés par I2C).
4. Mettre en place la partie TinyML (cours de MHD).
