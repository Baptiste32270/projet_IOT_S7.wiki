# TP1
Liste des adresses MAC  : 
- ESP32 numéro 1 : 08:f9:e0:01:0f:64 - adresse IP associée : 172.20.10.13 - SLAVE
- ESP32 numéro 2 : 24:dc:c3:14:41:30 - adresse IP associée :   - MASTER
- ESP32 numéro 3 : 24:dc:c3:14:3e:14 - adresse IP associée :
- Rasberry Pi : - adresse IP associée : 172.18.32.46

## Schéma de l'architecture
```mermaid
flowchart LR
  subgraph WIFI["Réseau WiFi (adresses IP attribuées par DHCP)"]
    PC["PC de salle TP<br/>SSH via Kitty<br/>Node-RED : http://172.18.32.46:1880"]
    RPI["Raspberry Pi 4<br/>Mosquitto = broker MQTT (port 1883)<br/>Node-RED (port 1880)<br/>IP : 172.18.32.46"]
    ESP2["ESP32 n°2 – MASTER I2C<br/>client MQTT<br/>MAC : 24:dc:c3:14:41:30<br/>IP : à compléter"]
    ESP3["ESP32 n°3<br/>client MQTT<br/>MAC : 24:dc:c3:14:3e:14<br/>IP : à compléter"]
  end
  ESP1["ESP32 n°1 – SLAVE I2C<br/>adresse I2C : 0x55 (à vérifier)<br/>MAC : 08:f9:e0:01:0f:64<br/>IP (TP2) : 172.20.10.13"]

  PC <-->|"SSH / HTTP"| RPI
  RPI <-->|"MQTT"| ESP2
  RPI <-->|"MQTT"| ESP3
  ESP2 ===|"bus I2C filaire<br/>SDA IO21 - IO21<br/>SCL IO22 - IO22<br/>GND - GND"| ESP1

  classDef pc fill:#00ACC1,color:#fff,stroke:#00838F
  classDef rpi fill:#D81B60,color:#fff,stroke:#AD1457
  classDef master fill:#FB8C00,color:#fff,stroke:#E65100
  classDef slave fill:#43A047,color:#fff,stroke:#2E7D32
  classDef esp fill:#8E24AA,color:#fff,stroke:#6A1B9A
  class PC pc
  class RPI rpi
  class ESP2 master
  class ESP1 slave
  class ESP3 esp
  style WIFI fill:#E3F2FD,stroke:#1E88E5,stroke-width:3px
  linkStyle 3 stroke:#43A047,stroke-width:4px
```

---

## Ce qui a été réalisé
- Installation du board « DFRobot FireBeetle ESP32 » dans l'IDE Arduino
- Programmation des ESP32 sur breadboard : LED, bouton poussoir, capteur de température
- Relevé des adresses MAC des 3 ESP32 et de la Raspberry Pi
- Vérification que les 3 ESP32 fonctionnent
- Installation de Linux sur la Raspberry Pi

## Résultats des tests
| Test | Résultat attendu | Résultat obtenu | ✅/❌ |
|---|---|---|---|
| LED clignote | La LED s'allume et s'éteint à intervalle régulier | La LED clignote | ✅ |
| Bouton poussoir lu sur le Serial Monitor | L'état du bouton change à chaque appui | L'appui est bien détecté | ✅ |
| Capteur de température | Valeur cohérente (°C) sur le Serial Monitor | Valeur cohérente affichée | ✅ |
| 3 ESP32 programmables | Upload réussi sur chaque carte | Les 3 ESP32 fonctionnent | ✅ |
| Linux sur la Raspberry Pi | La Raspberry Pi démarre sous Linux | OK | ✅ |

## Problèmes rencontrés et solutions
- Aucun problème bloquant : tous les tests du TP1 ont fonctionné.
