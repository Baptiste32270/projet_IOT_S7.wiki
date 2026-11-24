# TP3

---

## Bus I2C (figure imposée)
- **Master :** ESP32 n°2 (24:dc:c3:14:41:30)
- **Slave :** ESP32 n°1 (08:f9:e0:01:0f:64), adresse I2C `0x55` (`I2C_DEV_ADDR` dans [`code_master`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_master) et [`code_slave`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_slave))
- **Câblage :** SDA IO21 ↔ IO21 · SCL IO22 ↔ IO22 · GND ↔ GND

**Cas d'utilisation dans notre projet :** le slave lit le capteur ……… et le master lui demande la valeur toutes les … ms, puis l'envoie par MQTT à Node-RED.

**Codes d'erreur adaptés** (valeur renvoyée par `Wire.endTransmission()`) :
| Code | Signification | Notre réaction |
|---|---|---|
| 0 | succès | — |
| 2 | adresse non acquittée (slave absent) | ……… |
| 3 | donnée non acquittée | ……… |
| 4/5 | autre erreur / timeout | ……… |

## Capteurs biomédicaux testés
| Capteur | Grandeur | ESP32 | Test Serial Monitor | Remonté en MQTT → Node-RED |
|---|---|---|---|---|
| Heart Rate Monitor DFRobot | fréquence cardiaque | ……… | ✅/❌ | ✅/❌ |
| ……… | ……… | ……… | | |

## Problèmes / solutions
- ……… → ………
