# Controller-Kompatibilität

Planungsstand 22.12.2026. Auf der Xbox One S wurde kein Controller getestet.

| Controller | USB | Bluetooth | Steam Input | Vibration | Multiplayer |
|---|---|---|---|---|---|
| Xbox One | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| Xbox Series | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| Xbox Elite | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| DualShock 4 | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| DualSense | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| Switch Pro | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| Joy-Con einzeln / Paar | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| 8BitDo | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |
| Logitech / generisch | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED | NOT TESTED |

## Prüfung

- Modell, Firmware und Verbindung erfassen. Nicht jedes Modell unterstützt Bluetooth.
- Tasten, Sticks, Trigger und D-Pad prüfen. Bei Sony zusätzlich Touchpad, Bewegungssensoren und verfügbare Haptik erfassen.
- USB und Bluetooth getrennt testen. Nicht vorhandene Funktionen als nicht anwendbar kennzeichnen.
- Steam Input und eine SDL-Anwendung getrennt prüfen.
- Zwei unterschiedliche Controller verbinden, Spielerzuordnung prüfen und einen Controller abziehen und erneut verbinden.
- Ergebnis je Test mit Datum, Betriebssystem, Kernel und tatsächlichem Verhalten dokumentieren.

## Grundlagen

Linux stellt Eingaben über HID und gerätespezifische Treiber bereit. SDL ordnet bei unterstützten Geräten Eingaben standardisierten Gamepad-Bedienelementen zu. Daraus folgt keine Zusage für einzelne Funktionen oder Bluetooth-Varianten.

- [Linux xpad](https://docs.kernel.org/input/devices/xpad.html)
- [Linux HID](https://docs.kernel.org/hid/hidintro.html)
- [SDL3 Gamepad](https://wiki.libsdl.org/SDL3/CategoryGamepad)
