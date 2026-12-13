# DestriMidi — pédalier MIDI Bluetooth

## Cibler le bon programme

- Pour PlatformIO, suivre `platformio.ini` et `src/main.cpp` (ESP32 Arduino, matrice MAX7219 via MD_MAX72XX). Les broches et temporisations sont définies en tête du fichier. Garder les GPIO à 3,3 V maximum et la mesure batterie sur ADC1 (GPIO35, tension divisée par deux).
- Le croquis Arduino `ESP32_MIDI_Pedal/` a ses propres modules et son afficheur LCD. Le README évoque aussi un afficheur à sept segments. Ne pas transposer leur câblage, les constantes de `include/config.h` ou les anciens gestionnaires de `archive/` au programme PlatformIO.

## Vérifier le comportement touché

- Depuis la racine, compiler avec `pio run -e esp32dev`. Pour un essai sur carte, `pio run -e esp32dev -t upload` puis `pio device monitor` (115200 bauds). Distinguer compilation et essais physiques.
- Les actions se déclenchent au relâchement. Appui court seul sur B1 à B6 → CC en BLE, valeur 127, paquet de 5 octets. Vérifier aussi les combinaisons B1+B2 (appairage) et B3+B4 (batterie).
- Appui long sur B5 → canal précédent, B6 → suivant, avec passage de 1 à 9 et inversement. Vérifier la persistance après redémarrage. `setup()` recharge `channel` et `cc0` à `cc5` via `Preferences` et remplace les valeurs initiales de `ccNumbers`. Aucun bouton n’appelle actuellement `factoryReset()`.
- En cas de changement BLE ou énergie, vérifier la reconnexion, l’absence de veille pendant la connexion et le réveil par bouton.
