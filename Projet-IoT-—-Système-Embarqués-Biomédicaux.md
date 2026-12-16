# Projet IoT — Système Embarqués Biomédicaux

**Groupe F — Auteurs indiqués dans le wiki existant : Asma, Baptiste et Clément**  
**État du document : 16 décembre 2026**

> Cette page décrit le code actuellement présent dans le dépôt. Les essais sur le montage physique et les résultats de validation restent à compléter par le groupe. Le projet est un prototype pédagogique de mesure et de supervision ; il ne constitue pas un dispositif de diagnostic médical.

## 1. Objectif et cas d’usage

Le projet vise à suivre un exercice de rééducation du membre supérieur à partir de mesures de mouvement et d’activité musculaire. Le prototype collecte :

- un signal EMG lu sur l’entrée analogique de l’ESP32 principal ;
- l’orientation du bras et l’inclinaison latérale, calculées à partir d’un accéléromètre ;
- des mesures complémentaires de fréquence cardiaque, de SpO₂ et de température fournies par le module MAX30102.

Les données sont envoyées par MQTT vers un Raspberry Pi. Node-RED sert à la supervision et transmet les commandes de couleur à un ESP32 de pilotage, qui actionne des LED.

## 2. Architecture générale

~~~mermaid
flowchart LR
  EMG["EMG · GPIO34/A2"] --> MAIN["ESP32 principal · acquisition"]
  ACC["Accéléromètre · Wire1"] --> MAIN
  MAX["MAX30102 · Wire1"] --> MAIN
  MAIN <-->|"I²C Wire · adresse 0x55"| DIAG["ESP32 diagnostic"]
  MAIN -->|"Wi-Fi / MQTT · mesures"| MQTT["Mosquitto · Raspberry Pi"]
  MQTT <--> NR["Node-RED · Dashboard 2.0"]
  NR -->|"esp32/rehab/led"| PILOT["ESP32 de pilotage"]
  PILOT --> LED["LED verte / rouge"]
  PILOT -->|"état de séance"| MQTT
~~~

| Nœud | Rôle observé dans le code |
|---|---|
| ESP32 principal | Acquisition EMG, accéléromètre et MAX30102 ; publication MQTT. |
| ESP32 de pilotage | Réception d’une consigne de couleur, commande des LED et gestion des boutons de test et de séance. |
| ESP32 diagnostic | Interrogation périodique du nœud principal par I²C et affichage du statut sur le moniteur série. |
| Raspberry Pi | Hébergement du broker Mosquitto et du flux Node-RED. |

Le firmware principal utilise deux bus I²C : Wire sur GPIO21/GPIO22 pour le diagnostic, et Wire1 sur GPIO26/GPIO27 pour les capteurs. L’adresse I²C du nœud principal est 0x55 ; celle indiquée pour le MAX30102 est 0x57.

## 3. Matériel et câblage décrit par le code

| Élément | Connexion indiquée | Remarque |
|---|---|---|
| Sortie analogique du capteur EMG | GPIO34 / A2 de l’ESP32 principal | Vérifier le niveau de sortie du module avant raccordement à l’entrée ADC. |
| Accéléromètre | Wire1 : SDA GPIO26, SCL GPIO27 | Le firmware recherche plusieurs adresses I²C ; le modèle exact reste à confirmer. |
| MAX30102 | Wire1 : SDA GPIO26, SCL GPIO27, adresse 0x57 | Le code utilise la bibliothèque DFRobot Blood Oxygen. |
| Bus de diagnostic entre ESP32 | Wire : SDA GPIO21, SCL GPIO22, GND commun ; adresse esclave 0x55 | Vérifier le montage électrique et les résistances de tirage. |
| LED verte / LED rouge | GPIO4 / GPIO16 du nœud de pilotage | Prévoir une résistance série adaptée à chaque LED. |
| Bouton de test des LED | GPIO13 | Entrée configurée en INPUT_PULLUP. |
| Bouton début/fin de séance | GPIO5 | Entrée configurée en INPUT_PULLUP. |

Les broches et le schéma doivent être comparés au montage final, notamment l’orientation du capteur et les références exactes des modules.

## 4. Logiciels et configuration

- Arduino IDE avec le support de la carte ESP32 DFRobot FireBeetle.
- Bibliothèques Arduino utilisées par les firmwares : WiFi, PubSubClient, Wire, math et DFRobot Blood Oxygen.
- Mosquitto comme broker MQTT sur le Raspberry Pi, port usuel 1883.
- Node-RED avec Dashboard 2.0 pour l’interface de supervision.

Les identifiants Wi-Fi et les paramètres propres au réseau ne sont pas publiés dans cette page. Chaque ESP32 doit viser l’adresse du broker réellement utilisé. Dans le flux Node-RED fourni, le broker est configuré sur localhost:1883 ; cette valeur n’est adaptée que si Mosquitto est accessible localement depuis la machine qui exécute Node-RED.

## 5. Acquisition et traitement embarqués

### EMG

Le firmware lit le signal sur GPIO34 et fait la moyenne de 32 appels à analogRead. Au démarrage, il calibre une référence de repos bras détendu, puis utilise une plage d’environ 150 unités autour de cette référence pour produire un niveau compris entre 0 et 10. La boucle d’acquisition tourne nominalement toutes les 20 ms. Les valeurs sont publiées par MQTT toutes les 200 ms : le flux transmis correspond donc à environ 5 Hz et à une moyenne, pas au signal EMG brut à haute fréquence.

### Mouvement du bras

Le programme détecte l’accéléromètre sur Wire1 et calibre la position de repos à partir de 20 lectures espacées d’environ 10 ms. Il estime ensuite un angle par rapport au vecteur de repos et une inclinaison latérale. Les valeurs sont lissées par une moyenne exponentielle : 80 % de la valeur précédente et 20 % de la nouvelle mesure. Les angles publiés sont exprimés en degrés.

### MAX30102

Le capteur est interrogé toutes les 4 secondes. Le firmware publie SpO₂ et fréquence cardiaque lorsque les deux valeurs sont positives, ainsi que la température mesurée par le module. Ces mesures sont envoyées sur des topics séparés et ne figurent pas dans le JSON d’acquisition EMG/mouvement.

## 6. Topics MQTT observés dans les firmwares

| Topic | Sens | Contenu / cadence prévue |
|---|---|---|
| esp32/rehab/emg_level | ESP32 principal → broker | Niveau EMG de 0 à 10 ; toutes les 200 ms. |
| esp32/rehab/emg_raw | ESP32 principal → broker | Moyenne ADC de 32 lectures ; toutes les 200 ms. |
| esp32/rehab/arm_angle | ESP32 principal → broker | Angle estimé du bras en degrés ; toutes les 200 ms. |
| esp32/rehab/arm_tilt | ESP32 principal → broker | Inclinaison latérale estimée en degrés ; toutes les 200 ms. |
| esp32/rehab/dataset | ESP32 principal → broker | JSON synchronisé avec angle, inclinaison, niveau EMG et moyenne ADC ; toutes les 200 ms. |
| esp32/MAX30102/spo2 | ESP32 principal → broker | SpO₂ si la mesure est valide ; environ toutes les 4 s. |
| esp32/MAX30102/heartbeat | ESP32 principal → broker | Fréquence cardiaque si la mesure est valide ; environ toutes les 4 s. |
| esp32/MAX30102/temperature | ESP32 principal → broker | Température du module MAX30102 ; environ toutes les 4 s. |
| esp32/rehab/led | Node-RED → ESP32 de pilotage | Consigne de couleur, par exemple BON, VERT, GOOD, 1 ou MAUVAIS, ROUGE, BAD, 2. |
| esp32/rehab/session | ESP32 de pilotage → broker | État de séance ON ou OFF. |

Exemple de forme du message JSON esp32/rehab/dataset (valeurs illustratives) :

~~~json
{"angle":12.3,"tilt":4.5,"emg_level":6,"emg_raw":2170}
~~~

## 7. Diagnostic I²C

Le nœud principal répond à l’adresse I²C 0x55 avec un octet de statut. Le nœud de diagnostic l’interroge toutes les deux secondes et affiche le statut et son libellé dans le moniteur série.

| Code | Signification prévue |
|---:|---|
| 0 | Fonctionnement nominal |
| 1 | Perte Wi-Fi |
| 2 | Capteur déconnecté |
| 3 | Erreur de lecture capteur |
| 4 | Limite de température |
| 5 | Tension faible |
| 6 | Liaison série perdue |
| 7 | Mémoire insuffisante |
| 8 | Erreur I²C |
| 9 | Watchdog |
| 10 | Erreur inconnue |

Dans le firmware principal présent sur la branche consultée, les états effectivement attribués sont le fonctionnement nominal, la perte Wi-Fi et le capteur déconnecté. Les autres codes sont prévus dans le diagnostic mais ne sont pas encore déclenchés par ce firmware.

## 8. État du flux Node-RED

Le fichier flow_nodeRED.json fourni contient un onglet de flux et une page de dashboard avec des widgets hérités de mesures DHT11, BPM, SpO₂, d’une consigne BPM et du topic esp32/output. Le firmware récent publie plutôt les topics esp32/rehab/... et esp32/MAX30102/....

Le flux et les firmwares ne sont donc pas encore alignés. Avant d’ajouter des captures ou de présenter le dashboard comme fonctionnel, vérifier la version réellement importée sur le Raspberry Pi et relier les widgets aux topics émis par les firmwares actuels.

## 9. Avancement du projet et compte rendu des séances

Le dépôt contient trois firmwares distincts : acquisition EMG/mouvement/MAX30102, diagnostic I²C et pilotage des LED. Il contient également un export Node-RED. Les validations matérielles et les comptes rendus détaillés ne sont pas consignés dans les fichiers consultés.

- **TP1 — Prise en main et serveur :** configuration Arduino pour les cartes FireBeetle, essais élémentaires GPIO, installation et démarrage de Linux sur Raspberry Pi. Ajouter les résultats et photos du montage.
- **TP2 — MQTT et Node-RED :** mise en place de Mosquitto et Node-RED, premiers échanges MQTT ; le flux livré correspond à une première supervision de mesures physiologiques. Ajouter les essais réellement effectués.
- **TP3 — Bus I²C et capteurs :** le code sépare le bus des capteurs (GPIO26/27) du bus de diagnostic (GPIO21/22). Ajouter les résultats de validation obtenus sur le montage.
- **TP4 — Avancement :** les trois firmwares sont présents ; l’alignement du dashboard et la validation finale du montage restent à documenter.

## 10. Vérifications et limites à documenter

| Point | État dans les fichiers consultés |
|---|---|
| Acquisition EMG et mouvement | Firmware présent ; résultats de validation matérielle à ajouter. |
| Lecture du MAX30102 | Firmware présent ; résultats de validation à ajouter. |
| Diagnostic I²C à l’adresse 0x55 | Échange prévu dans les firmwares ; compte rendu d’essai à ajouter. |
| Pilotage des LED et état de séance | Firmware présent ; résultats de validation à ajouter. |
| Dashboard Node-RED | Export fourni, mais ses topics sont à mettre en cohérence avec les firmwares actuels. |

Pour chaque essai, consigner le montage utilisé, la date, la méthode, les résultats observés et, si possible, une photo ou une capture. Les mesures dépendent du placement et de l’orientation des capteurs. La cadence publiée pour l’EMG est de 5 Hz, celle du MAX30102 est d’environ 4 secondes ; ce sont les cadences du prototype décrit par le code.

## 11. Ressources

- [Cours IoT — Systèmes embarqués biomédicaux (Moodle)](https://moodle.univ-jfc.fr/course/view.php?id=1928)
- [Dépôt du groupe F](https://github.com/Baptiste32270/projet_IOT_S7)
- [Exemples MQTT / Node-RED](https://github.com/AlCoISIS/TpMqttNodeRed)
- [Documentation des circuits ESP32](https://github.com/AlCoISIS/TpMqttNodeRed/wiki/Circuits-Documentation)
- [Communication I²C entre deux ESP32](https://github.com/AlCoISIS/TpMqttNodeRed/wiki/I2C-Master-Slave-communication-with-two-ESP32s-%3A-connections)
- [Installation de Node-RED sur Raspberry Pi](https://randomnerdtutorials.com/getting-started-node-red-raspberry-pi/)
- [Installation de Mosquitto sur Raspberry Pi](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/)
