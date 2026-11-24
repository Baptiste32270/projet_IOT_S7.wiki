# TP1
Liste des adresses MAC  : 
- ESP32 numéro 1 : 08:f9:e0:01:0f:64 - adresse IP associée : 172.20.10.13 - SLAVE
- ESP32 numéro 2 : 24:dc:c3:14:41:30 - adresse IP associée :   - MASTER
- ESP32 numéro 3 : 24:dc:c3:14:3e:14 - adresse IP associée :
- Rasberry Pi : - adresse IP associée : 172.18.32.46

---

## Schéma de l'architecture
*(Schéma à ajouter par le groupe : PC, Raspberry Pi, 3 ESP32, adresses IP et liaison I2C master/slave.)*

## Ce qui a été réalisé
- Installation du board « DFRobot FireBeetle ESP32 » dans l'IDE Arduino
- Programmation des ESP32 sur breadboard : LED, bouton poussoir, capteur de température
- Relevé des adresses MAC des 3 ESP32 et de la Raspberry Pi – code [`adresseMAC`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/adresseMAC)
- Installation de Linux sur la Raspberry Pi

## Résultats des tests
| Test | Résultat obtenu |
|---|---|
| LED | La LED clignote |
| Bouton poussoir | L'appui est détecté sur le Serial Monitor |
| Capteur de température | Valeur affichée sur le Serial Monitor |
| 3 ESP32 | Les 3 cartes se programment et fonctionnent |
| Raspberry Pi | Démarre sous Linux |
