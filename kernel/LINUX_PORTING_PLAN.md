# Linux-Portierungsplan

Status: Planung. Keine Tests auf einer Xbox durchgeführt.

## Voraussetzungen

Das konkrete Modell und die Revision nach Erhalt dokumentieren. Ein nachgewiesener Linux-Start und eine reproduzierbare Plattforminitialisierung sind Voraussetzungen für Hardwaretests. Eine PC-VM bestätigt keine Konsolenkompatibilität.

## Reihenfolge

1. CPU, RAM und Zeitgeber prüfen. Bootprotokoll und Kernelversion erfassen.
2. Interrupts und Geräteerkennung prüfen. Gerätekennungen und Treiberzuordnung dokumentieren.
3. USB und Ethernet prüfen. Für jeden Controller USB und Funk getrennt erfassen.
4. GPU und HDMI prüfen. Bildausgabe, Auflösungen und Mesa-Beschleunigung getrennt bewerten.
5. Audio, Temperatur und Lüfter prüfen. Belastungstests erst nach verlässlicher Temperaturüberwachung planen.
6. Ubuntu und Steam erst nach erfolgreicher Basishardwareprüfung bewerten.

## Treiberkandidaten

| Bereich | Kandidat | Status |
|---|---|---|
| CPU | x86-64 | THEORETICALLY SUPPORTED |
| GPU | AMDGPU / Mesa, Gerätekompatibilität offen | NOT TESTED |
| USB | abhängig vom erkannten Controller | NOT TESTED |
| Ethernet | abhängig von Gerätekennung und Revision | NOT TESTED |
| Bluetooth | BlueZ und passender Kernel-Treiber | NOT TESTED |
| Audio / HDMI | Geräte und Schnittstellen offen | NOT TESTED |
| Temperatur / Lüfter | Plattformunterstützung offen | NOT TESTED |

Für jeden Test Modell, Kernel, Gerät, Ergebnis und offene Fragen festhalten. Keine Firmware- oder Datenträgeränderungen ohne gesonderte Zustimmung.
