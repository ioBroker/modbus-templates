# Marstek Venus E Gen 3

Holding-Register für Venus E 3.0 (Generation 3): Ladestand, AC-Leistung und die Register zum Laden und Entladen.

Ladestand und Steuerung haben Nutzer mit Venus E 3.0 bestätigt, die Vorlage selbst ist noch nicht am Gerät getestet.

## Einstellungen im modbus-Adapter

| Einstellung | Wert |
| --- | --- |
| IP-Adresse | Adresse des Speichers (oder des RS485-Umsetzers) |
| Port | 502 |
| Geräte-ID | 1 |
| Maximale Adresslücke zum Zusammenfassen | 0 |

Die Adresslücke 0 ist wichtig: Sonst fragt der Adapter auch Adressen ab, die es im Speicher nicht gibt, und manche Geräte lehnen dann die ganze Abfrage ab.

- Pro Speicher eine eigene Instanz anlegen.
- Es sollte immer nur ein Programm gleichzeitig per Modbus auf den Speicher zugreifen.

## Register

- `AC_Power`: + entladen, − laden
- `RS485_Control_Mode`: 21930 übernimmt die Steuerung, 21947 gibt sie an den Speicher zurück. Nur mit übernommener Steuerung wirken die folgenden Register.
- `Force_Mode`: 0 = Stopp, 1 = Laden, 2 = Entladen
- `Set_Charge_Power`, `Set_Discharge_Power`: Leistung in W, nach dem Modus setzen

Solange die Steuerung übernommen ist, regelt der Speicher nicht mehr selbst.

Quelle der Adressen: [evcc-Vorlagen für Marstek](https://github.com/evcc-io/evcc/tree/master/templates/definition/meter) (MIT)
