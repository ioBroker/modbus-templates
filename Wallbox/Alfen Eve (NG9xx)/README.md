# Alfen Eve (NG9xx)

Holding-Register für Alfen-Wallboxen mit NG9xx-Plattform: Zählerwerte, Ladestatus, Stromlimit, Ladephasen und Angaben zur Station.

Das Lesen läuft an einer Alfen Eve Single Pro-line mit einem Ladepunkt. Das Schreiben (`Set_Max_Current`, `Set_Charge_Phases`) ist nach der Alfen-Dokumentation angelegt und mit ioBroker noch nicht getestet.

## Voraussetzungen an der Wallbox

Die Einstellungen macht man mit dem Programm „ACE Service Installer“ von Alfen, meist der Installateur:

1. „Active Load Balancing“ ist freigeschaltet. Das ist eine kostenpflichtige Option von Alfen.
2. Als Datenquelle ist „Energy Management System“ gewählt, als Protokoll „Modbus TCP/IP“.
3. Das Lesen über Modbus ist erlaubt. Wer das Stromlimit vorgeben will, muss auch das Schreiben erlauben. Beides ist ab Werk aus.

## Einstellungen im Modbus-Adapter

| Einstellung | Wert |
| --- | --- |
| TCP/Serielle RTU | TCP |
| Mode | Master |
| Slave-Adresse | IP-Adresse der Wallbox |
| Port | 502 |
| Mehrere Geräte-IDs | **Ja** |
| Datenabfrageintervall | 10000 ms |

„Mehrere Geräte-IDs“ ist nötig, weil die Wallbox ihre Werte auf zwei IDs verteilt:

| Geräte-ID | Inhalt |
| --- | --- |
| 1 | Ladepunkt: Zähler, Ladestatus, Stromlimit |
| 200 | Station: Name, Firmware, Temperatur |

Bei Wallboxen mit zwei Ladepunkten hat der zweite laut Alfen die Geräte-ID 2 und dieselben Adressen. Dafür die Zeilen mit der ID 1 kopieren und die ID auf 2 ändern (nicht getestet).

## Laden steuern

- `Set_Max_Current`: Stromlimit in Ampere. Der Wert gilt nur eine begrenzte Zeit (ab Werk 60 Sekunden) und muss vorher neu geschrieben werden. Sonst nimmt die Wallbox den Wert aus `Safe_Current`.
- `Max_Current_Valid_Time`: zeigt, wie lange das Limit noch gilt.
- `Set_Charge_Phases`: 1 = einphasig, 3 = dreiphasig laden.

> [!WARNING]
> Nur ein Programm darf das Laden steuern. Wenn zum Beispiel evcc die Wallbox regelt, diese beiden Datenpunkte in ioBroker nur lesen.

Quelle der Adressen: [Alfen, Modbus TCP/IP für die NG9xx-Plattform](https://alfen.com/media/1047/download)
