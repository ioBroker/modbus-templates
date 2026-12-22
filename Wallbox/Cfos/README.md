# Cfos Power Brain Wallbox 11/22KW

---------------------------------------------------------


## Einstellungen im Modbus-Adapter:

![Unbenannt](Einstellungen.png)

Für jedes Gerät eine eigene Instanz anlegen. Port und Geräte-ID ab Werk:

| Gerät | Port | Geräte-ID |
| --- | --- | --- |
| Wallbox | 4701 | 1 |
| S0-Zähler 1 | 4702 | 2 |
| S0-Zähler 2 | 4703 | 3 |

## Welche Register gehören wozu?

- **Wallbox:** alle Register außer 8041 bis 8056, 8070 und 8071. Die Register 8057 bis 8068 zeigen den Zähler, der der Wallbox zugeordnet ist.
- **S0-Zähler:** nur 8040 bis 8071 und 8120. Die übrigen Zeilen nach dem Import löschen.

Misst der S0-Zähler eine Erzeugung (z. B. eine PV-Anlage), bei `energy` (8058) die Rolle auf `value.energy.produced` ändern.

Quelle: [cFos, Modbus-Register](https://www.cfos-emobility.de/en/cfos-power-brain/modbus-registers.htm)
