# Tutoriel pas à pas pour reprendre le projet

**Projet IoT — Systèmes embarqués biomédicaux · Groupe F**  
**Dépôt de référence : branche main**

> Ce guide explique comment repartir du dépôt, remettre en service l’environnement, programmer les trois ESP32 et vérifier le chemin des données. Il décrit ce qui est présent dans le code ; les résultats d’essais matériels restent à compléter par le groupe.

## Vue d’ensemble

Le projet relie des cartes ESP32 à un Raspberry Pi : un ESP32 acquiert les données EMG, de mouvement et du MAX30102 ; le programme master interroge le principal par I²C et pilote les LED et les boutons de séance. Le sketch led_et_bouton propose aussi un pilotage autonome des LED et des boutons. Le Raspberry Pi héberge Mosquitto et Node-RED. Les cartes utilisent Wi-Fi et MQTT pour les échanges avec le serveur.

## Avant de commencer

Préparer :

- un Raspberry Pi sous Raspberry Pi OS, une carte microSD, une alimentation et un accès au réseau local ;
- deux cartes ESP32 DFRobot FireBeetle, et une troisième si le pilotage autonome est utilisé ;
- le module EMG, l’accéléromètre et le MAX30102 ;
- deux LED avec résistances, deux boutons et les fils de connexion ;
- un ordinateur avec Arduino IDE et un câble USB de données pour chaque carte ;
- le nom du réseau Wi-Fi, son mot de passe et l’adresse locale du Raspberry Pi. Garder ces valeurs privées et ne pas les ajouter au wiki ou au dépôt.

Le modèle exact de l’accéléromètre et le montage final doivent être confirmés sur le matériel disponible.

## Étape 1 — Récupérer le dépôt

Dans un terminal, cloner le dépôt public puis se placer sur la branche principale :

~~~bash
git clone https://github.com/Baptiste32270/projet_IOT_S7.git
cd projet_IOT_S7
git switch main
git pull --ff-only
~~~

Si le dépôt est déjà présent sur l’ordinateur, ouvrir son dossier et exécuter les deux dernières commandes pour se synchroniser. Avant toute modification, vérifier la branche et repérer ces fichiers :

| Élément | Fichier à ouvrir |
|---|---|
| Acquisition EMG, mouvement et MAX30102 | [code_slave_emr_accel_oxy.ino](https://github.com/Baptiste32270/projet_IOT_S7/blob/main/code_slave_emr_accel_oxy/code_slave_emr_accel_oxy.ino) |
| Pilotage et diagnostic I²C | [code_master.ino](https://github.com/Baptiste32270/projet_IOT_S7/blob/main/code_master/code_master.ino) |
| Pilotage autonome des LED et des boutons (alternative au master) | [led_et_bouton.ino](https://github.com/Baptiste32270/projet_IOT_S7/blob/main/led_et_bouton/led_et_bouton.ino) |
| Flow Node-RED fourni | [flow_nodeRED.json](https://github.com/Baptiste32270/projet_IOT_S7/blob/main/flow_nodeRED.json) |

## Étape 2 — Préparer le Raspberry Pi et le broker MQTT

1. Créer la carte du Raspberry Pi avec Raspberry Pi Imager : choisir le modèle, Raspberry Pi OS et la microSD, puis personnaliser le système avant l’écriture. Définir un nom d’hôte, la région, un utilisateur, un mot de passe, le Wi-Fi et SSH si le Pi sera administré à distance. Écrire la carte, l’insérer dans le Pi et le démarrer. Garder les identifiants privés. Suivre le [guide officiel Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/getting-started.html). Connecter ensuite le Pi au réseau local et relever son adresse IP avec :

~~~bash
hostname -I
~~~

2. Installer Mosquitto et ses outils de test :

~~~bash
sudo apt update
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
systemctl is-active mosquitto
~~~

La dernière commande doit afficher active. Le broker écoute habituellement sur le port 1883. Configure l’accès pour le réseau local et, si nécessaire, un compte MQTT ; n’expose pas le broker directement sur Internet.

3. Installer Node-RED en suivant la [documentation officielle pour Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi). La procédure officielle propose le script suivant pour un système Debian compatible :

~~~bash
bash <(curl -sL https://github.com/node-red/linux-installers/releases/latest/download/install-update-nodered-deb)
sudo systemctl enable nodered.service
~~~

4. Ouvrir l’éditeur Node-RED depuis un navigateur sur le réseau local à l’adresse http://ADRESSE_DU_PI:1880. Vérifier que l’éditeur se charge avant de passer à la suite.

## Étape 3 — Configurer le réseau sans publier de secrets

1. Dans chacun des trois sketches, repérer la configuration Wi-Fi et MQTT. Elle est définie dans les firmwares, et doit correspondre au réseau et à l’adresse IP relevée à l’étape 2.
2. Configurer le SSID, le mot de passe et l’adresse du broker localement pour chaque carte. Utiliser le même broker pour les trois ESP32 et Node-RED.
3. Si le broker utilise une authentification, vérifier d’abord que chaque firmware la prend en charge ; sinon adapter le code MQTT. Renseigner le même compte côté appareils et Node-RED. Stocker les valeurs réelles seulement localement, pas dans le dépôt, une capture ou le wiki.
4. Ne pas supposer que localhost désigne le Raspberry Pi depuis un ESP32 ou depuis un autre ordinateur : utiliser l’adresse réseau du Pi.

## Étape 4 — Préparer Arduino IDE

1. Installer Arduino IDE sur l’ordinateur depuis son site officiel.
2. Installer le support de cartes ESP32 et sélectionner la carte DFRobot FireBeetle correspondant au matériel.
3. Installer les bibliothèques utilisées par les sketches : WiFi, PubSubClient, Wire et DFRobot Blood Oxygen. Les fonctions mathématiques utilisées par le code font partie de l’environnement Arduino.
4. Brancher un ESP32 par USB, sélectionner son port série dans le menu Outils et ouvrir le sketch qui lui correspond.
5. Vérifier que le sketch se compile avant de connecter ou d’alimenter les capteurs.

## Étape 5 — Câbler les modules

Couper l’alimentation avant de câbler. Relier les masses selon le schéma du montage et vérifier la tension d’alimentation et les niveaux logiques acceptés par chaque module.

| Module ou fonction | Connexion indiquée dans le code |
|---|---|
| Sortie analogique EMG | GPIO34 / A2 de l’ESP32 principal ; ADC configuré sur 12 bits. |
| Accéléromètre | Bus Wire1 : SDA GPIO26, SCL GPIO27. Le code recherche notamment les adresses 0x53, 0x1D, 0x19, 0x18, 0x4C, 0x68 et 0x69 ; confirmer le modèle monté. |
| MAX30102 | Bus Wire1 : SDA GPIO26, SCL GPIO27, adresse I²C 0x57. |
| Diagnostic entre ESP32 | Bus Wire : SDA GPIO21, SCL GPIO22, GND commun ; adresse I²C du principal 0x55. |
| LED verte / LED rouge | GPIO4 / GPIO16 de l’ESP32 master ou de pilotage autonome, avec une résistance série par LED. |
| Bouton de test des LED | GPIO13 du nœud de pilotage, entrée INPUT_PULLUP. |
| Bouton début/fin de séance | GPIO5 du nœud de pilotage, entrée INPUT_PULLUP. |

Le nœud principal utilise donc deux bus I²C distincts : Wire pour le diagnostic et Wire1 pour les capteurs. Vérifier soigneusement les broches sur la carte réelle avant la mise sous tension.

## Étape 6 — Programmer l’ESP32 principal

1. Ouvrir code_slave_emr_accel_oxy.ino dans Arduino IDE.
2. Pour la mise en service avec MQTT, régler la constante MODE_EDGE_IMPULSE sur 0. La version du dépôt est réglée sur 1 pour la collecte série. Pour suivre le tutoriel réseau, utiliser 0 avant la compilation. Pour refaire la collecte, suivre la page dédiée ci-dessous.
3. Vérifier la configuration Wi-Fi et l’adresse du broker, sélectionner la carte et son port USB, puis compiler et téléverser.
4. Ouvrir le moniteur série à 115200 bauds. Vérifier la détection des capteurs et la connexion au réseau. Garder le bras détendu pendant la calibration au démarrage.

En mode 0, l’acquisition est cadencée à 50 Hz. Les mesures de rééducation sont publiées sur MQTT toutes les 250 ms environ ; le MAX30102 est interrogé toutes les 4 secondes. Ces cadences sont celles du code.

## Étape 7 — Programmer et relier le master

1. Ouvrir code_master.ino, configurer Wi-Fi et MQTT, puis compiler et téléverser sur l’ESP32 master.
2. Relier SDA à GPIO21, SCL à GPIO22 et GND à la masse commune du principal. Le principal répond à l’adresse I²C 0x55.
3. Ouvrir le moniteur série à 115200 bauds. Le master interroge le statut du principal et publie le diagnostic sur esp32/diag/status lors des changements.
4. Câbler les LED et boutons sur les broches de l’étape 5. Le bouton de séance bascule ON/OFF ; le bouton D7 déclenche l’alarme manuelle dans la configuration du dépôt et publie sur esp32/rehab/alarm.

## Étape 8 — Vérifier le pilotage des LED

1. Avec le master, ouvrir une séance avec le bouton D8. Envoyer BON ou MAUVAIS sur esp32/rehab/led depuis Node-RED et observer les LED. Le bouton D7 a priorité sur la commande reçue.
2. Le sketch led_et_bouton.ino permet aussi de piloter les LED et boutons seuls. Si ce montage est utilisé, le téléverser sur une carte dédiée avec les mêmes broches indiquées à l’étape 5. Éviter de raccorder deux sorties aux mêmes LED ou de publier deux états de séance sans raison.

## Collecter le jeu de données

Le dépôt contient collecte.py et les dossiers dataset/training et dataset/testing. Pour reproduire la collecte série, suivre le [guide de collecte](https://github.com/Baptiste32270/projet_IOT_S7/wiki/Collecte-du-jeu-de-donnees). Les fichiers existants sont classés bon_geste, repos et mauvais_poignet.

## Étape 9 — Relier Node-RED aux topics du firmware actuel

1. Dans l’éditeur Node-RED, ouvrir le menu en haut à droite, choisir Import, sélectionner flow_nodeRED.json dans le dépôt, puis importer le flow. Ouvrir les nœuds de broker MQTT et les configurer avec l’adresse du Raspberry Pi et les paramètres d’accès réellement utilisés.
2. Si Node-RED signale des types de nœuds manquants, installer les nœuds requis depuis Palette / Manage palette. Le flow utilise Dashboard 2.0 ; vérifier que les nœuds du tableau de bord sont disponibles après l’import.
3. Attention : le flow versionné contient encore des widgets et topics hérités de la première supervision (DHT11, BPM, consigne BPM et esp32/output). Il ne correspond pas aux topics de rééducation actuels. Mettre à jour ou recréer les nœuds MQTT avant de considérer le tableau de bord opérationnel.
4. Pour afficher les mesures, relier des nœuds MQTT-in aux topics ci-dessous et affecter chaque topic à un widget adapté :

| Topic à écouter | Donnée publiée |
|---|---|
| esp32/rehab/emg_level | Niveau EMG de 0 à 10. |
| esp32/rehab/emg_raw | Moyenne des 32 lectures ADC. |
| esp32/rehab/arm_angle | Angle estimé du bras en degrés. |
| esp32/rehab/arm_tilt | Inclinaison latérale estimée en degrés. |
| esp32/rehab/dataset | JSON avec angle, tilt, emg_level et emg_raw. |
| esp32/MAX30102/spo2 | SpO₂ lorsque la mesure est valide. |
| esp32/MAX30102/heartbeat | Fréquence cardiaque lorsque la mesure est valide. |
| esp32/MAX30102/temperature | Température du module MAX30102. |
| esp32/rehab/session | État ON/OFF de la séance. |
| esp32/rehab/alarm | État du bouton d’alarme du master (JSON). |
| esp32/diag/status | Statut du diagnostic I²C publié par le master (JSON). |

5. Pour tester une consigne LED depuis Node-RED, ajouter temporairement un nœud Inject relié à un nœud MQTT-out sur esp32/rehab/led ; ouvrir une séance sur le master, envoyer VERT puis ROUGE et observer les LED. Retirer ou garder le nœud de test selon le besoin du projet.
6. Cliquer sur Deploy, puis vérifier que le dashboard reçoit les topics actuels.

## Étape 10 — Vérifier le système de bout en bout

Effectuer les contrôles dans cet ordre et noter le résultat de chaque étape :

1. Sur le Raspberry Pi, confirmer que Mosquitto est actif avec systemctl is-active mosquitto et ouvrir l’éditeur Node-RED.
2. Dans un terminal du Pi, écouter les messages de mouvement et EMG :

~~~bash
mosquitto_sub -h ADRESSE_DU_PI -t 'esp32/rehab/#' -v
~~~

3. Dans un second terminal, écouter les mesures MAX30102 :

~~~bash
mosquitto_sub -h ADRESSE_DU_PI -t 'esp32/MAX30102/#' -v
~~~

Si une authentification MQTT est configurée, ajouter les options adaptées sans enregistrer ni partager le vrai mot de passe dans un historique ou une capture.

4. Mettre l’ESP32 principal sous tension et vérifier l’arrivée des topics. Le jeu de mesures est publié toutes les 250 ms ; les mesures MAX30102 sont espacées d’environ 4 secondes.
5. Vérifier que le nœud diagnostic affiche le statut I²C et que le nœud de pilotage publie l’état de séance au démarrage et lorsque le bouton bascule l’état.
6. Ouvrir une séance sur le master, envoyer VERT et ROUGE depuis le test Node-RED, puis vérifier les LED et les widgets du dashboard.
7. Consigner ce qui fonctionne, ce qui échoue, l’heure, le matériel utilisé et les messages d’erreur utiles. Ne présenter que des résultats effectivement observés.

## Étape 11 — Dépannage rapide

| Symptôme | Vérifications à faire |
|---|---|
| Un ESP32 ne rejoint pas le Wi-Fi | SSID, mot de passe local, couverture et port série ; vérifier chaque sketch séparément. |
| Aucun message MQTT | Adresse IP du Raspberry Pi dans le sketch, service Mosquitto actif, port et éventuelle authentification ; écouter avec mosquitto_sub. |
| Le broker fonctionne sur le Pi mais pas depuis Node-RED | Remplacer localhost par l’adresse correcte du broker selon la machine qui exécute Node-RED. |
| Un capteur est absent | Alimentation, masse commune, broches SDA/SCL et bus I²C utilisé ; confirmer le modèle et son adresse. |
| Le diagnostic ne répond pas | Utiliser le bus Wire sur GPIO21/GPIO22, vérifier GND commun et adresse 0x55. Ne pas le confondre avec Wire1 des capteurs. |
| Les LED ne changent pas | Vérifier le topic esp32/rehab/led, les valeurs VERT/ROUGE, les résistances, les GPIO et l’abonnement MQTT du nœud de pilotage. |
| Le dashboard reste vide | Le flow fourni est ancien : vérifier les abonnements aux topics esp32/rehab/... et esp32/MAX30102/.... |
| La compilation échoue | Carte sélectionnée, port USB, support ESP32 et bibliothèques nécessaires. Relever le message exact du compilateur. |

## Étape 12 — Documenter la reprise

Après chaque séance, ajouter la date, les changements apportés, les commandes exécutées, la version du code, les essais réellement faits, les résultats et les photos du montage. Les valeurs de rééducation sont publiées à environ 4 Hz en mode 0 ; l’orientation et le montage du capteur influencent les angles ; le MAX30102 est lu toutes les 4 secondes. Confirmer ces comportements sur le montage final avant de les présenter comme validés.

## Ressources

- [Documentation officielle Raspberry Pi Imager et premier démarrage](https://www.raspberrypi.com/documentation/computers/getting-started.html)
- [Cours IoT — Systèmes embarqués biomédicaux (Moodle)](https://moodle.univ-jfc.fr/course/view.php?id=1928)
- [Dépôt du projet](https://github.com/Baptiste32270/projet_IOT_S7)
- [Documentation officielle Node-RED pour Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
- [Téléchargement et installation de Mosquitto](https://mosquitto.org/download/)
- [Exemples MQTT / Node-RED](https://github.com/AlCoISIS/TpMqttNodeRed)
- [Documentation des circuits ESP32](https://github.com/AlCoISIS/TpMqttNodeRed/wiki/Circuits-Documentation)
- [Communication I²C entre deux ESP32](https://github.com/AlCoISIS/TpMqttNodeRed/wiki/I2C-Master-Slave-communication-with-two-ESP32s-%3A-connections)
