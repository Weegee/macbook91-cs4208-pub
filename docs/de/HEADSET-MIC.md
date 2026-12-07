# Headset-Mikrofon: wird nicht erkannt

[English](../HEADSET-MIC.md)

**Stand: offen. Anrufe nutzen das interne Mikrofon, auch wenn ein vierpoliges
Headset eingesteckt ist. Nichts hier ändert den Treiber; die Messung unten ist
noch nicht gelaufen.**

## Was gemessen ist

Am 2026-10-19, unter 20261015.01, mit einem vierpoligen Headset in der
kombinierten Buchse während eines Anrufs:

- der Kopfhörer spielte, und die Aufnahmequelle blieb das interne Mikrofon,
  das KDE auch so benannte;
- `alsactl monitor` sah `Headphone Jack`-Ereignisse für Ein- und Ausstecken
  und kein `Mic Jack`-Ereignis (`docs/INCIDENT-20261019.md`);
- Pin `0x18`, der Pin für das externe Mikrofon, las in
  `/proc/asound/card0/codec#0` `Pin-ctls: 0x20: IN VREF_HIZ` und
  `Power: setting=D3, actual=D3`, mit aktivierten unaufgeforderten Antworten
  (Tag 2).

Im Leerlauf mit ausgestecktem Kopfhörer, gelesen nach der Reproduktion, las
derselbe Pin `Pin-ctls: 0x24: IN VREF_80`, die Vorspannung, die der generische
Parser setzt, und D3.

Pin `0x18` meldet Anwesenheitserkennung und die Referenzspannungen HIZ, 50,
GRD und 80 (`Pincap 0x00001724`); seine Standardkonfiguration ist eine rosa
Buchse für ein externes Mikrofon an einem Kombistecker (`Pin Default
0x00ab9030`). Der generische Parser bietet deshalb ein `Mic Jack`-Element an
und würde die Aufnahme bei einem Buchsenereignis über den ADC `0x07` auf
diesen Pin umschalten. Dieses Ereignis kam nie.

## Was die Kopfhörersequenz mit dem Pin macht

`headphones_a1534()` in `src/cs420x-a1534/vendored/ORIGINAL-a1534_sequence.h`
(die versionierte Quelle des abgeleiteten `a1534_sequence.h`, das an zwei
Stellen abweicht, die diese Funktion nicht berühren), die der Treiber bei jedem
Einstecken eines Kopfhörers abspielt, liest die Anwesenheit am Pin einmal (die
Sequenz erwartet 0), setzt seine Pin-Steuerung auf `0x04` und dann `0x20`
(Eingang an, keine Vorspannung) und versetzt ihn in D3. Sie liest sich wie für
einen Stecker ohne Mikrofon geschrieben. Wie der ursprüngliche Autor die
Sequenz gewonnen hat, ist nicht dokumentiert
(`src/cs420x-a1534/vendored/PROVENANCE.md`), deshalb sagt diese Datei nicht,
woher sie stammt. Für ein Headset abgespielt, lässt sie dessen Mikrofon ohne
Vorspannung, sodass selbst ein richtiges Umschalten auf den Pin Stille
aufnehmen würde.

## Was macOS auf diesem Rechner macht

Die macOS-Audiolayouts für diesen Codec im macOS-Recovery-Abbild
(`layout121.xml`, `layout127.xml` und `layout129.xml`, dekodiert; Codec
`0x10134208`, Path Map 73) stimmen in diesen Punkten überein:

- das externe Mikrofon ist Pin `0x18` in den ADC `0x07`, mit Eingangs-Boost 3
  (`Platforms.xml`, Path Map 73);
- ein Block `InternalMikey`: `MikeyDetectDelay` 500, `HeadsetRetryTimeout`
  250, `JackConfig1` 17555 (`0x4493`), `JackConfig2` 6931 (`0x1b13`);
- `ExtMic` mit `MikeyDriverRequired` false.

„Mikey“ ist Apples Name für seine Headset-Erkennung und die Tasten der
Fernbedienung. Der `AppleMikeyDriver` im Archiv ist der Weg der
Headset-Fernbedienung über I2C/SMBus (alle 194 passenden Zeichenketten sind
`AppleMikeyI2C*`). Keiner der beiden `JackConfig`-Werte kommt in der
übernommenen Sequenz vor. macOS entscheidet „Headset“ also möglicherweise nach
einer Wartezeit aus der Mikey-Logik und nicht aus dem Anwesenheitsbit des Pins.
Ob das Anwesenheitsbit den vierten Kontakt überhaupt sieht, ist unbekannt.

## Die Messung, die es entscheidet

Sie liest den Codec-Zustand dreimal: Buchse leer, Headset eingesteckt und,
falls vorhanden, Kopfhörer ohne Mikrofon eingesteckt. Sie braucht root, und ihr
einziger Schreibzugriff ist der Koeffizientenindex, den sie sichert und
wiederherstellt. Eine stille Wiedergabe hält den Codec zwischen den Messungen
wach, damit kein Runtime-Suspend den Pin zurücksetzt. In fish auf dem
Testrechner, im Checkout, ohne laufenden Anruf und ohne Aufnahme:

```fish
aplay -D hw:0,0 -q -f S16_LE -r 44100 -c 4 -t raw /dev/zero &
set apid $last_pid
sudo ./tools/macbook91-codec-state capture /tmp/hs-0-empty.json
# vierpoliges Headset einstecken, fünf Sekunden warten
sudo ./tools/macbook91-codec-state capture /tmp/hs-1-headset.json
# ausstecken; Kopfhörer ohne Mikrofon einstecken, fünf Sekunden warten
sudo ./tools/macbook91-codec-state capture /tmp/hs-2-headphones.json
kill $apid
./tools/macbook91-codec-state diff /tmp/hs-0-empty.json /tmp/hs-1-headset.json
./tools/macbook91-codec-state diff /tmp/hs-0-empty.json /tmp/hs-2-headphones.json
```

Meldet `aplay`, dass das Gerät belegt ist, schließe die Programme, die Audio
nutzen, und beginne neu. Die Zeile, die die Frage beantwortet, ist Knoten
`0x18`, Feld `pin_sense_volatile`: Ist Bit 31 (`0x80000000`) gesetzt, meldet
der Pin Anwesenheit. Die Dateien enthalten nur Codec-Register.

## Was welches Ergebnis bedeutet

| Anwesenheitsbit an `0x18` | Bedeutung | nächster Schritt |
| --- | --- | --- |
| gesetzt mit Headset, gelöscht bei leerer Buchse und mit einfachem Kopfhörer | der Pin sieht das Headset; Linux verpasst es, weil nach der Sequenz nichts den Pin erneut liest und die Sequenz die Vorspannung entfernt | eine Treiberänderung: nach der Kopfhörersequenz den Pin lesen; ist etwas da, D0 und Pin-Steuerung `0x24` setzen und die Buchse melden, damit der generische Parser umschaltet; danach eine Hardwareprüfung |
| in jedem Fall gelöscht | der Pin sieht den vierten Kontakt nicht | die Erkennung braucht den Mikey-Weg oder eine Auswahl des Headset-Mikrofons von Hand; beides sind eigene Untersuchungen |
| gesetzt mit Headset und mit einfachem Kopfhörer | das Bit meldet jeden Stecker, nicht ein Mikrofon | wie in der Zeile darüber |

Eine Messung, die den Pin beschreibt (Vorspannung an, D0, dann Anwesenheit
lesen), würde einen Pin, der nur mit Vorspannung misst, von einem trennen, der
nie misst. Sie ist nicht vorbereitet: Sie braucht ein Werkzeug, das
Codec-Verben sendet (`hda-verb` aus `alsa-tools` ist nicht installiert), und
die Entscheidung des Maintainers.

## Nicht behandelt

Die Tasten des Headsets (Wiedergabe, Lautstärke): Sie gehören zu Mikey, und
nichts hier untersucht sie.
