# Hardware-Testplan

Alle Tests beginnen mit NOT TESTED. Tests auf Alastor sind getrennt von Tests auf der Xbox zu erfassen.

| Bereich | Prüfkriterium |
|---|---|
| CPU | Kerne und Architektur werden erkannt |
| RAM | Verfügbarer Speicher wird plausibel angezeigt |
| GPU | Bildausgabe und Beschleunigung getrennt prüfen |
| HDMI | Auflösung, Bildrate und Ton dokumentieren |
| USB | Gerät wird erkannt und nach erneutem Anstecken nutzbar |
| Ethernet / WLAN | Verbindung zum lokalen Netz stabil |
| Bluetooth | Controller koppelt und verbindet erneut |
| Audio | Wiedergabe über vorgesehenen Ausgang |
| Temperatur / Lüfter | Messwerte und Regelung vor Lasttests verifizieren |
| Steam | Start, Navigation und Rückkehr nach externer Anwendung |
| Stabilität | Kaltstart, Neustart und Verbindungsabbrüche einzeln dokumentieren |

## Protokoll

Datum, Hardwaremodell, Revision, Kernelversion, Testumgebung, Testfall, Ergebnis und offene Fragen erfassen. Zulässige Statuswerte sind NOT TESTED, RESEARCHED, THEORETICALLY SUPPORTED, TESTED IN VM, TESTED ON ALASTOR, TESTED ON XBOX, CONFIRMED WORKING und NOT WORKING. CONFIRMED WORKING nur bei dokumentiertem erfolgreichem Test verwenden.
