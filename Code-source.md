# Code source

Tous les codes sont dans le repository : https://github.com/Baptiste32270/projet_IOT_S7

| Dossier | Rôle | Séance |
|---|---|---|
| [`adresseMAC`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/adresseMAC) | Affiche l'adresse MAC de l'ESP32 | TP1 |
| [`adresseIP`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/adresseIP) | Affiche l'adresse IP de l'ESP32 après connexion au WiFi | TP2 |
| [`bouton_poussoir`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/bouton_poussoir) | Bouton (IO25) publié en MQTT sur `esp32/button1` | TP2 |
| [`capteur_temp`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/capteur_temp) | DHT11 (IO25) publié en MQTT sur `esp32/DHT11/temperature` et `esp32/DHT11/humidity` | TP2 |
| [`led`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led) | LED (IO25) commandée par MQTT via `esp32/output` | TP2 |
| [`led_et_bouton`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/led_et_bouton) | LED (IO25) + bouton (IO26) sur la même carte | TP2 |
| [`code_master`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_master) | Master I2C : demande un code d'erreur au slave toutes les 2 s | TP3 |
| [`code_slave`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_slave) | Slave I2C (`0x55`) : envoie son code d'erreur au master | TP3 |
| [`oxymetre`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/oxymetre) | Oxymètre (I2C `0x57`) : SpO2, fréquence cardiaque, température de la carte | TP3 |

> 📷 **Capture à ajouter :** Serial Monitor du master I2C (codes d'erreur reçus).

> 📷 **Capture à ajouter :** Serial Monitor de l'oxymètre (SpO2 et fréquence cardiaque).
