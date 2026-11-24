# Composants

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
