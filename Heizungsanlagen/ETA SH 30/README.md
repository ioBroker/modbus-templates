# ETA Heiztechnik SH 30

Modbus-Holding-Register für den Holzvergaserkessel SH 30 des österreichischen
Herstellers ETA Heiztechnik.

## Inhalt

`holding-registers.tsv` enthält 58 Einträge mit Startadressen von 1000 bis 1134.
Alle Einträge verwenden `int32be` mit einer Länge von zwei Registern. Namen,
Beschreibungen, Einheiten, Skalierungen und Optionen wurden unverändert aus dem
bereitgestellten Export übernommen.

## Import in ioBroker.modbus

Die Datei `holding-registers.tsv` im Reiter **Holding Registers** importieren
oder die Vorlage über die Template-Bibliothek unter **Heizungsanlagen** auswählen.
Die Adressen werden ohne Alias-Offset verwendet (`addressing: raw`).

Verbindungseinstellungen und Slave-ID sind nicht Bestandteil des Exports und
müssen passend zur eigenen Anlage eingestellt werden. Die Zuordnung als
Holding-Register beruht auf der Angabe des Einreichers; ein Test am Gerät steht
noch aus. Registerbelegung und Bedeutung der Einträge vor der Verwendung mit
der eigenen Anlage abgleichen. Auch auffällige Einheiten und Rollen wurden aus
der Quelle übernommen.

## Quelle und Dank

Vielen Dank an **maik** aus dem [storion4you.de Forum](https://storion4you.de/)
für die Bereitstellung der Daten.
