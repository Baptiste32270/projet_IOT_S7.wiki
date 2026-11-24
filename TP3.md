# TP3

---

## Communication I2C entre deux ESP32
- **Master :** ESP32 n°2 – code [`code_master`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_master)
- **Slave :** ESP32 n°1 – code [`code_slave`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/code_slave), adresse I2C `0x55`
- Le slave change de code d'erreur toutes les 5 s (simulation de 0 à 10) et l'envoie quand le master le demande.
- Le master demande le code toutes les 2 s et affiche sur le Serial Monitor le code et sa description ; sans réponse, il affiche « Erreur : aucune reponse du Slave ».

**Codes d'erreur (communs au master et au slave) :**
| Code | Description |
|---|---|
| 0 | Aucune erreur |
| 1 | Perte du WiFi |
| 2 | Capteur non connecté |
| 3 | Erreur de lecture du capteur |
| 4 | Température hors limites |
| 5 | Tension d'alimentation insuffisante |
| 6 | Perte de la communication série |
| 7 | Mémoire insuffisante |
| 8 | Erreur de communication I2C |
| 9 | Watchdog déclenché |
| 10 | Erreur système inconnue |

## Capteur biomédical : oxymètre
- Oxymètre DFRobot (MAX30102), en I2C à l'adresse `0x57` – code [`oxymetre`](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/oxymetre)
- Mesures : SpO2 (%), fréquence cardiaque (battements/min), température de la carte (°C), mises à jour toutes les 4 s

## Résultats des tests
| Test | Résultat obtenu |
|---|---|
| Échange I2C master ↔ slave | Code et description affichés toutes les 2 s sur le master |
| Simulation des erreurs | Les codes 0 à 10 s'affichent tour à tour |
| Oxymètre | SpO2, fréquence cardiaque et température affichées toutes les 4 s |
