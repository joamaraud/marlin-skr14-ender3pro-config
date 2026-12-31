# Ender 3 – SKR 1.4 (LPC1768) – TMC2209 UART – Sprite Pro – BLTouch

Base : Marlin **2.1.3.1** + exemple officiel `Ender-3/BigTreeTech SKR 1.4`.
Compilé avec l'environnement `LPC1768`. **Pas encore testé sur la machine.**

## Câblage (imprimante débranchée du secteur)

| Élément | Connecteur SKR 1.4 |
|---|---|
| BLTouch, 3 fils servo | SERVOS |
| BLTouch, 2 fils signal (noir/blanc) | Z-STOP (rien d'autre dessus) |
| Détecteur de filament | E0DET |
| BTT UPS 24V, fil S | PWRDET |
| **BTT Relay V1.2, signal PS-ON** | **E1DET (P1.25)**, à déplacer s'il est sur PWRDET |
| Ventilateur de la tête Sprite | HE1, ou une sortie 24V permanente |
| TFT35 | EXP1 + EXP2 (mode Marlin) et câble TFT 5 fils (mode tactile) |

- **Retirer les cavaliers DIAG** des emplacements X, Y, Z, E0 (ou couper la broche DIAG des TMC2209).
- Cavaliers sous les drivers en position **UART**.

## Flash

1. Copier `firmware.bin` sur une carte SD (FAT32), l'insérer dans la carte mère et allumer.
2. Le fichier est renommé en `FIRMWARE.CUR` si le flash a réussi.
3. **Effacer l'ancienne EEPROM** : envoyer `M502` puis `M500`.

## Vérifications (à faire dans l'ordre, main sur l'interrupteur)

1. `M122` : les 4 drivers répondent.
2. `M119` : filament présent = `filament: open`, absent = `TRIGGERED`. Sinon changer `FIL_RUNOUT_STATE`.
3. BLTouch : `M280 P0 S10` (sort), `M280 P0 S90` (rentre), `M280 P0 S160` (reset).
4. `G28`, en sortant la tige à la main ou avec le doigt prêt à la déclencher sous la sonde au premier essai.
5. `G1 Z20`, puis depuis le menu déplacer de 10 mm :
   - X+ : la tête va à droite
   - Y+ : le plateau avance vers vous
   - Z+ : la tête monte
6. Buse chaude (200 °C), `G1 E10 F100` : le filament doit descendre.

Si un sens est inversé, inverser `INVERT_*_DIR` dans `Configuration.h` et recompiler. Ne pas lancer `G29` avant.

## Calibration

1. **Centrage** : `G28`, `G1 Z10`, `G1 X117.5 Y117.5 F3000`. Mesurer l'écart avec le centre réel du plateau.
   - Buse à gauche de *d* mm : `M206 X-d` ; à droite : `M206 Xd`
   - Buse vers l'avant de *d* mm : `M206 Y-d` ; vers l'arrière : `M206 Yd`
   - `M500`, puis `G28`
2. **Z-offset** : `G28`, `G1 Z0`, ajuster avec le babystepping ou `M851 Z-x.xx` jusqu'à ce qu'une feuille frotte, puis `M500`.
3. **PID** : `M303 E0 S210 C8 U1`, `M500`.
4. **Nivellement** : `G28`, `G29`, `M500`.
5. **Extrudeur** : vérifier les E-steps (424,9 par défaut).

Décalage sonde : X −28, Y −41 (modifiable avec `M851 X-28 Y-41` puis `M500`).

## Slicer

G-code de début : `G28` puis `G29`.

G-code de fin, pour l'arrêt automatique :

```gcode
M104 S0
M140 S0
M106 S255
M109 R50  ; attendre le refroidissement de la buse
M81
```

La reprise après coupure ne fonctionne que pour les impressions lancées par Marlin depuis la carte SD de la carte mère (pas la SD du TFT).

## Recompiler

Copier `Marlin/Configuration*.h` dans les sources Marlin 2.1.3.1, puis `pio run -e LPC1768`.
