# Collecte du jeu de données

Ce guide décrit la collecte série des trois classes du projet. Les fichiers existants se trouvent dans [dataset](https://github.com/Baptiste32270/projet_IOT_S7/tree/main/dataset).

## 1. Préparer la carte

1. Câbler l’accéléromètre et le capteur EMG comme dans le [tutoriel principal](https://github.com/Baptiste32270/projet_IOT_S7/wiki/Projet-IoT-%E2%80%94-Syst%C3%A8me-Embarqu%C3%A9s-Biom%C3%A9dicaux).
2. Dans code_slave_emr_accel_oxy.ino, régler MODE_EDGE_IMPULSE sur 1, compiler et téléverser sur l’ESP32 principal.
3. Relier la carte à l’ordinateur par USB. Fermer le moniteur série d’Arduino IDE pour libérer le port COM.

Dans ce mode, la carte transmet des lignes contenant quatre entiers : accX, accY, accZ et EMG. La cadence visée est de 50 Hz. Le mode collecte ne lance pas la boucle MQTT.

## 2. Préparer Python

Installer Python 3 si nécessaire, puis ouvrir un terminal à la racine du dépôt :

~~~bash
python -m pip install pyserial
python collecte.py
~~~

Le script affiche les ports série détectés. Saisir le port de l’ESP32, par exemple COM3. Si aucun port n’apparaît, vérifier le câble USB de données et le pilote de la carte.

## 3. Enregistrer une séquence

1. Saisir une classe : bon_geste, repos ou mauvais_poignet.
2. Indiquer la durée en secondes (10 par défaut).
3. Choisir training ou testing. Réserver des séquences distinctes au dossier testing.
4. Se préparer pendant le compte à rebours. Le script attend deux secondes avant l’enregistrement, puis écrit les lignes valides reçues.
5. Attendre le message de fin. Relancer le script pour une autre séquence, puis répéter pour les autres classes.

Le script vise durée × 50 lignes et crée un fichier nommé classe.heureUnix.csv dans dataset/training ou dataset/testing. Le temps inscrit est calculé par pas de 20 ms à partir du numéro de ligne ; il ne s’agit pas d’une mesure de l’horloge réelle. Une ligne mal formée est ignorée. Si l’enregistrement semble bloqué, vérifier que la carte émet bien les quatre valeurs et que le bon port est sélectionné.

## 4. Vérifier les fichiers

Chaque CSV commence par l’en-tête suivant :

~~~text
timestamp,accX,accY,accZ,emg
~~~

Vérifier que les fichiers ne sont pas vides, que les classes sont correctement nommées et que les séquences de test sont distinctes de celles d’entraînement. Le dépôt contient des CSV pour bon_geste, repos et mauvais_poignet dans les deux dossiers : 8 séquences par classe dans training et 2 par classe dans testing.

Les signaux corporels peuvent être sensibles. Éviter les noms et identifiants dans les fichiers et vérifier les règles du groupe avant de partager de nouvelles mesures.

## 5. Revenir au fonctionnement réseau

Pour remettre en service MQTT et les capteurs, régler MODE_EDGE_IMPULSE sur 0 et téléverser à nouveau le programme. Reprendre ensuite les étapes 6 à 10 du tutoriel principal.
