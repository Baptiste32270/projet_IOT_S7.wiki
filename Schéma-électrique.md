# Schéma électrique

Les broches ci-dessous viennent de nos codes (dossiers du repo).

## Montage LED + bouton

> 📷 **Capture à ajouter :** schéma du montage LED + bouton (Wokwi ou Cirkit Designer).

| Composant | Broche ESP32 | Câblage | Code |
|---|---|---|---|
| LED | IO25 | IO25 → résistance → anode, cathode → GND | `led_et_bouton`, `led` |
| Bouton poussoir | IO26 | Une patte sur IO26, l'autre sur GND (`INPUT_PULLUP`) | `led_et_bouton` |

*Dans le code `bouton_poussoir`, le bouton est sur IO25.*

## Capteur DHT11

| DHT11 | Broche ESP32 | Code |
|---|---|---|
| DATA | IO25 | `capteur_temp` |
| VCC | *à compléter* | — |
| GND | GND | — |

## Bus I2C entre les deux ESP32 et oxymètre

> 📷 **Capture à ajouter :** schéma du montage I2C (2 ESP32 + oxymètre + DHT11).

| Liaison | ESP32 n°1 (slave, `0x55`) | ESP32 n°2 (master) | Oxymètre (`0x57`) |
|---|---|---|---|
| SDA | IO21 | IO21 | SDA |
| SCL | IO22 | IO22 | SCL |
| GND | GND | GND | GND |
| Alimentation | USB | USB | VCC → 3V3 |

*IO21 / IO22 : broches I2C par défaut de l'ESP32, utilisées par `Wire.begin()` dans `code_master`, `code_slave` et `oxymetre`. Branchement de l'oxymètre sur l'ESP32 n°2 : à vérifier sur le montage.*
