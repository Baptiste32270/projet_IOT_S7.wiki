# TP1
Liste des adresses MAC  : 
- ESP32 numéro 1 : 08:f9:e0:01:0f:64 - adresse IP associée : 172.20.10.13 - SLAVE
- ESP32 numéro 2 : 24:dc:c3:14:41:30 - adresse IP associée :   - MASTER
- ESP32 numéro 3 : 24:dc:c3:14:3e:14 - adresse IP associée :
- Rasberry Pi : - adresse IP associée : 172.18.32.46

---

## Ce qui a été réalisé
- Installation du board « DFRobot FireBeetle ESP32 » dans l'IDE Arduino
- Programmation des ESP32 sur breadboard : LED, bouton poussoir, capteur de température
- Relevé des adresses MAC des 3 ESP32 et de la Raspberry Pi
- Vérification que les 3 ESP32 fonctionnent
- Installation de Linux sur la Raspberry Pi

## Résultats des tests
| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| LED clignote | La LED s'allume et s'éteint à intervalle régulier | La LED clignote |
| Bouton poussoir lu sur le Serial Monitor | L'état du bouton change à chaque appui | L'appui est bien détecté |
| Capteur de température | Valeur cohérente (°C) sur le Serial Monitor | Valeur cohérente affichée |
| 3 ESP32 programmables | Upload réussi sur chaque carte | Les 3 ESP32 fonctionnent |
| Linux sur la Raspberry Pi | La Raspberry Pi démarre sous Linux | OK |

## Problèmes rencontrés et solutions
- Aucun problème bloquant : tous les tests du TP1 ont fonctionné.
