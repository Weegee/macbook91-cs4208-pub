# Was belegt ist und was nicht

[English](../WHAT-IS-PROVEN.md)

Verweise auf `docs/...` zeigen auf die englischen Seiten.

**Auf dem Gerät bestätigt:** vierkanalige Lautsprecher ab Kaltstart,
Software-Lautstärke, Kopfhörer mit Hotplug in beide Richtungen, internes Mikrofon,
kein hängender Codec, sauberer Rückweg zum Standard-Codec, DKMS-Build mit clang;
Ton vor *und* nach einem Tiefschlaf, über Suspends bis 1 h 44 min; und Ton über
die Kopfhörer, während die Karte ihr analoges Profil behält (ohne diese Korrektur
hatte das Gerät gar kein Audiogerät, sobald der Klinkenstecker steckte).

**Nicht funktionsfähig in 20261015.01 und früher:** Ein Kopfhörerstecker während
einer laufenden Aufnahme beendet diese Aufnahme, und jede danach geöffnete
Aufnahme bleibt stumm, auch nach dem Abziehen, bis der Codec in den Ruhezustand
geht (gemessen am 2026-10-19, `docs/INCIDENT-20261019.md`). In einem Telefonat
wird das Mikrofon still, sobald das Headset steckt. Die frühere Angabe, eine
Aufnahme überlebe das Einstecken, war falsch: Die Kopfhörer steckten schon, als
dieser Test das Einstecken verlangte. 20261020.01 programmiert den
Aufnahmewandler nach jedem Kopfhörer-Replay neu; auf Hardware gemessen am
2026-10-20 (`macbook91-runner jackstream`, `regress.concurrent_capture` PASS). Ein
echtes Telefonat mit eingestecktem Headset ist nicht gelaufen. Bei 20261015.01 oder
früher: Beende das Telefonat oder stoppe einige Sekunden lang jede Wiedergabe und
Aufnahme, dann funktioniert die nächste Aufnahme wieder.

**Nicht bestätigt:** 20261208.01 (Modulcode von 20261026.01) ist nicht auf
Hardware gelaufen, und kein Kernel der Serie 7.3 hat dieses Modul geladen: Es
baut für 7.3.0-4-cachyos ohne Compilerhinweis, mehr nicht. Ein Kernel-Update
innerhalb einer Serie ist vorgekommen, und DKMS hat das Modul dafür neu gebaut
(2026-09-21, Gate `hw.dkms_kernel_update`). Eine Serie, die das Paket nicht
unterstützt, scheitert geschlossen (DKMS überspringt sie, der pacman-Hook warnt
nach der Transaktion, ein direkter Build stoppt an der Serienprüfung, und die
falsche Compilerfamilie wird abgelehnt). **6.18 (LTS): `macbook91-audio-verify`
PASS auf Hardware** (2026-10-20, 6.18.55-2-cachyos-lts, Modul
`20261020.03+7fc96add428d9fce`: 31 bestanden, 0 fehlgeschlagen, 2 übersprungen;
Lautsprecherton, Mikrofon, Kopfhörererkennung und die Aufnahme über Einstecken und
Abziehen hat der Maintainer bestätigt). DKMS hat das Paket für
6.18.55-2-cachyos-lts und 7.2.11-1-cachyos installiert. **Nicht geprüft auf
6.18:** Suspend und Resume (in diesem Boot gab es keinen Suspend), ein echtes
Telefonat mit Headset, HDMI. Das Laufzeitergebnis von 20261020.03 unter 7.2 ist von
20261020.01 und .02 übernommen (gleicher Modulcode). **20261021.01 ist nicht auf
Hardware gelaufen:** Die Ergebnisse unter 6.18 und 7.2 stammen von 20261020.03 und
20261020.01. Das Tarball unterscheidet sich von 20261020.03 nur in Kommentaren,
Zuordnung, Lizenzköpfen und Dateien ohne Code (Version, Pins, READMEs,
Herkunftsnotizen); der Modulcode ist gleich (die Kennung der Quelle ändert sich,
`docs/de/CHANGELOG.md`). HDMI liegt bewusst außerhalb des geprüften Umfangs: Dieses
Gerät hängt praktisch nie an einem externen Bildschirm. Der in
`docs/AMPLIFIER-PROTOCOL.md` beschriebene I2C-Transport zum Verstärker ist **kein**
funktionierendes Messinstrument: Er kann eine belegte I2C-Adresse nicht von einer
leeren unterscheiden, daraus folgt also in keine Richtung etwas, und der
Verstärker-Bring-up bleibt standardmäßig aus.
