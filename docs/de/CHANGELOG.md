# Änderungen

[English](../CHANGELOG.md)

Versionen haben die Form JJJJMMTT.NN (Releasedatum, NN zählt die Releases eines
Tages); der letzte Abschnitt fasst die frühere Zählung zusammen. Nur
`release/20261119.01/` und `release/20261208.01/` sind Teil dieses Repositorys;
ältere Release-Ordner, die unten genannt werden, wurden entfernt, die Verweise
sind Geschichte.

## 20261208.01 (2026-12-08): Meldungen der Prüfung auf Deutsch, deutsche Dokumentation

**Keine Änderung am Treiberverhalten.** Modul, Hook, Installationstext und
Fetcher sind gleich wie in 20261119.01. NICHT auf Hardware gelaufen
(`docs/test-status.json`, `hw.runtime_20261208_01`).

- `macbook91-audio-verify` spricht Deutsch, wenn `LANGUAGE`, `LC_ALL`,
  `LC_MESSAGES` oder `LANG` es verlangen; die neue optionale Abhängigkeit
  `gettext` liefert das. Befehle, Optionen, `PASS`, `WARN`, `FAIL` und die
  letzte Zeile bleiben englisch; `LC_ALL=C` liefert die englischen Texte.
- Deutsche Dokumentation: `README.de.md` und `docs/de/`.
- Das Paket braucht `gettext` zum Bauen (es übersetzt den Meldungskatalog).

## 20261119.01 (2026-11-19): kürzeres README, Seiten für Nutzer und Entwickler unter docs/, kurze Hilfe des Runners

**Keine Änderung am Treiberverhalten.** `macbook91-runner --help` gibt
Umgebung, Dateien und Exit-Status nicht mehr aus; sie stehen in `--help all`.
Ein Skript, das diese Abschnitte aus `--help` liest, muss `--help all` aufrufen.

- README auf 99 Zeilen gekürzt: Installation in `docs/INSTALL.md`, Lizenzübersicht
  in `docs/LICENSING.md`, Belege in `docs/WHAT-IS-PROVEN.md`, Bauen, Werkzeuge,
  Tests und Aufbau in `docs/entwicklung/BUILD.md`.
- Der Suspend-Fehler hat eine eigene Seite, `docs/entwicklung/SUSPEND-DEFECT.md`.
- `tests/run-tests.sh` liest die Testzahl des README aus der Textzeile.

## 20261115.01 (2026-11-15): der Build holt von einem Spiegel, wenn git.kernel.org nicht antwortet

**Keine Änderung am Treiberverhalten.** Das Tarball unterscheidet sich von
20261109.01 nur in `README.md` und `VERSION`.

- `packaging/fetch-upstream.sh` versucht git.kernel.org mit 10 Sekunden
  Verbindungs-Timeout und nimmt beim ersten Fehlschlag den Rest des Laufs vom
  GitHub-Spiegel gregkh/linux (CI-Runner erreichten git.kernel.org nicht).
- Neue Option `--source auto|kernel.org|github`.
- Unverändert: Jede Datei wird gegen `packaging/upstream.lock` geprüft; eine
  falsche Prüfsumme ist ein harter Fehler, egal welche Quelle sie lieferte.
- Sieben neue Prüfungen in `tests/run-tests.sh` für den Ausweichweg.

## 20261109.01 (2026-11-09): Dokumentation folgt der house HIG, Teil Dokumentation

**Keine Änderung am Treiberverhalten.** Nur Markdown-Dateien geändert.

- README: Die Installation ist eine Liste nummerierter Schritte mit einer
  Prüfung nach der Installation und dem Rückweg
  (`sudo pacman -R macbook91-cs4208-dkms`); neuer Abschnitt „Usage“ für den
  Runner.
- CHANGELOG-Überschriften tragen ISO-Daten; inkompatible Änderungen stehen zuerst.
- Veraltete Aussagen berichtigt (`docs/INCIDENT-20261019.md`,
  `docs/PROJECT_STATE.md`); Codeblöcke in `docs/` nennen eine Sprache.

## 20261102.01 (2026-11-02): Befunde eines Audits der Textoberflächen

Modul und Hook-Logik sind unverändert. Korrekturen aus einem Audit der
Textoberflächen gegen die house HIG, Teil Text.

- `macbook91-audio-verify`: Hilfezeilen passen in 80 Spalten; Prüfzeilen, Urteil
  und Exit-Status sind unverändert.
- Installationstext: Der Rückweg lautet `sudo pacman -R macbook91-cs4208-dkms`
  (ohne root scheiterte er wie angegeben).
- `promote-release.sh` nennt jeden Release-Ordner, den es löscht (alle außer den
  zwei neuesten). `macbook91-runner` und `dev-audio-collect.sh` schreiben nach
  `$XDG_STATE_HOME/macbook91-cs4208/`, unter sudo ins Home des aufrufenden
  Benutzers.
- Acht neue Prüfungen in Abschnitt 7f von `tests/run-tests.sh`.

## 20261026.02 (2026-10-26): Textoberflächen folgen der house HIG, Teil Text

**Inkompatibel:** `tools/dev-audio-collect.sh` gibt auf stdout nur den
Ausgabeordner aus. Ein Skript, das daraus die Zeilen `baseline written to:` und
`files:` las, muss stattdessen den Ordner lesen. Das Modul ist unverändert.

- `macbook91-audio-verify`: `-h/--help`, `-V/--version`, `-y`, `--no-input`,
  `--color=WHEN`; eine falsche Option endet mit 2; Strg+C endet mit 130, SIGTERM
  mit 143; ohne Terminal werden die Hörprüfungen als SKIPPED gemeldet.
- Pacman-Hook, `kernel-series` und das Installationsskript: ein Warnblock
  (`==> WARNING: macbook91-cs4208`), 80 Spalten, `--help` und `--version`.
- Entwicklerwerkzeuge (nicht ausgeliefert) haben `--help` und `--version`. Das
  PKGBUILD setzt `depends` in `package()`, damit makepkg ohne CachyOS-Repositorys
  baut.

## 20261026.01 (2026-10-26): Kernelserie 7.3, der LTS-Kernel als Vorgabe, eine Serienliste

**Inkompatibel:** Das Paket hängt jetzt von `linux-cachyos-lts-headers` ab, ein
Upgrade installiert es also. Die Übersteuerung `A1534_ALLOW_SERIES_MISMATCH`
entfällt: Ein Kernel einer anderen Serie als 6.18, 7.2 oder 7.3 bekommt kein
Modul. Prüfe nach dem Upgrade die Kernel, die du nutzt, mit
`macbook91-audio-verify`.

- Treiber: Linux 7.3 wird neben 6.18 (LTS) und 7.2 unterstützt. Seine neuen
  Quirk-Zeilen für das PCI-Subsystem 8086:7270 wählen CS4208_MBA6
  (Lautsprecher-Pin nicht verbunden); die Probe setzt jetzt in jeder Serie
  zuerst CS4208_GPIO0. Nach der Kopfhörersequenz folgt ein laufender Stream dem
  Zustand der Buchse.
- Eine Serienliste (`kheaders/KERNEL-SERIES`), ein pacman-Hook und eine Prüfung
  im Prüfwerkzeug.
- Quellidentität: 6.18 `c7580fd7...`, 7.2 `c6661a7c...`, 7.3 `6a7014b2...`.

## 20261021.01 (2026-10-21): erstes öffentliches Release; nur Kommentare, Namensnennung, Lizenzzeilen und Dateien ohne Code

**Inkompatibel:** Der Sammler für den Audio-Ausgangsstand heißt jetzt
`tools/dev-audio-collect.sh` (er trug den Namen des Rechners des Maintainers);
sein Standard-Ausgabeordner ist
`${XDG_STATE_HOME:-~/.local/state}/macbook91-cs4208/baselines`.

**Keine Änderung am Treiberverhalten.** Die Quellidentität ändert sich, weil sie
umformulierte Kommentare mit hasht (7.2 `3459bbf7be37223c`, 6.18
`2fc8b8ad2d1b2deb`). Commit-Hashes in älteren Einträgen gehören zur privaten
Historie des Maintainers.

- `vendored/PROVENANCE.md` neu geschrieben (die übernommene Aufzeichnung wird als
  GPL-2.0-only behandelt, eine als solche benannte Annahme); die
  ACP-Profildateien tragen SPDX- und Herkunftshinweise; keine
  Apple-Binärdateien, kein Apple-Code, keine Apple-Daten; unbelegte Aussagen
  berichtigt.
- Tests: 253 bestanden, 0 fehlgeschlagen, 9 blockiert. Hardware: NOT RUN,
  übernommen.

## 20261020.03 (2026-10-20): baut für die LTS-Serie 6.18 und für 7.2

**6.18: `macbook91-audio-verify` PASS auf Hardware; Suspend/Resume unter 6.18 NOT
VERIFIED.** Das Modul für 7.2 ist unverändert (Quellidentität
`79b16c8b296a3821`). Unter 6.18.55-2-cachyos-lts: 31 bestanden,
0 fehlgeschlagen, 2 übersprungen; Hörprüfungen vom Maintainer bestätigt.

- Ein Quellbaum, mehrere Serien: `upstream/<series>/`, `kheaders/<series>/` und
  das abgeleitete `cs420x.c` gibt es für jede Serie, die
  `packaging/upstream.lock` festlegt (v6.18.55, v7.2.6); das Makefile des Moduls
  verweigert andere Serien.
- `packaging/fetch-upstream.sh` nimmt mehrere `--tag`.
- `dkms.conf` bekommt `BUILD_EXCLUSIVE_KERNEL="^(6\.18|7\.2)\."`.
- Nicht gelaufen: Suspend und Resume unter 6.18, der DKMS-Neubau bei einem
  Kernel-Update.

## 20261020.02 (2026-10-20): GPL-3.0-or-later außerhalb des Kernelmoduls; Herkunftsnachweis aktualisiert

**Keine Änderung am Treiberverhalten.** Die Quellidentität
(`+79b16c8b296a3821`) ist unverändert.

- Lizenz, Entscheidung des Maintainers vom 2026-10-20: Alles außerhalb des
  Kernelmoduls ist GPL-3.0-or-later. Das Modul, seine Header und was es baut,
  bleiben GPL-2.0-or-later; nichts aus anderen Werken Abgeleitetes wird neu
  lizenziert.
- Eigene Dateien nennen ihre Lizenz in einer SPDX-Zeile; `tests/run-tests.sh` 4e
  prüft die Zeilen gegen die Übersicht im README.
- `vendored/PROVENANCE.md` hält die Aufnahmemessung vom 2026-10-20 und die Lizenz
  von `ORIGINAL-a1534_sequence.h` fest (ursprünglich keine Lizenz;
  GPL-2.0-only).
- Durchgehend Englisch; `docs/HEADSET-MIC.md` hält die Frage zum
  Headset-Mikrofon fest.

## 20261020.01 (2026-10-20): Einstecken eines Kopfhörers stoppt keine laufende Aufnahme mehr

**Treiberkorrektur.** Wurde während einer Aufnahme ein Kopfhörer eingesteckt,
stoppte sie, und spätere Aufnahmen blieben stumm, bis der Codec suspendierte
(`docs/INCIDENT-20261019.md`). `a1534_pcm.h` programmiert den
Aufnahmekonverter jetzt nach jeder Kopfhörersequenz und bei jedem Vorbereiten
einer Aufnahme neu. Gemessen am 2026-10-20: `macbook91-runner jackstream`, Lauf
`20261020T063948Z-5274`, PASS. Nicht gelaufen: ein echter Anruf mit Headset.

- `macbook91-runner jackstream` wartet vor jeder Aufforderung auf einen echten
  Steckerzustand.
- Der Kopfhörerschritt von `macbook91-audio-verify` lässt während des
  Einsteckens eine Aufnahme laufen.
- `tests/test_lock_discipline.py` prüft die Sperrreihenfolge beim erneuten
  Abgleich der Aufnahme.
- `regress.concurrent_capture` ist FAIL für 20261015.01 und früher, PASS seit
  2026-10-20.

## 20261015.01 (2026-10-15): korrigiertes Prüfwerkzeug und Werkzeuge aus einem Audit des Baums

**Keine Änderung am Treiberverhalten.** Kommentare und zwei Meldungen im
Makefile geändert; die übersetzte Logik ist die von 20261006.01.

- `macbook91-audio-verify` endet bei Strg+C, prüft den eigenen Sink dieser Karte
  und den DKMS-Eintrag des laufenden Kernels und spielt im Hotplug-Schritt einen
  leisen Ton.
- `macbook91-codec-state` spricht Verstärkung und Stummschaltung nach Richtung
  und Kanal an.
- Der Runner stellt die Aufweckquellen bei jedem Ende wieder her.
- `tests/run-tests.sh`: `contains_str` scheitert unter `pipefail` nicht mehr mit
  141.
- `docs/RELEASING.md` sammelt den Release-Ablauf.

## 20261006.01 (2026-10-06): Versionen nach Datum

**Keine Änderung an Treiber oder Inhalt.** Das Paket ist 0.5.1 unter einer neuen
Versionsnummer. pacman sortiert `20261006.01` nach `0.5.1`, das Update braucht
also keine Epoch; DKMS baut das Modul neu. Release-Tags sind `v<VERSION>`.

## 0.1.0 bis 0.5.1 (2026-09-14 bis 2026-10-06)

Vor 20261006.01 hießen die Versionen 0.1.0 bis 0.5.1; ihre Releases sind nicht
Teil dieses Repositorys, und es beschreibt diese Zeit nach Datum. Kurz: 0.1 war
die erste Inbetriebnahme (2026-09-14); 0.2 und 0.3 brachten den Resume-Weg und
die optionale Verstärker-Initialisierung; 0.4.4 behob stumme Lautsprecher nach
einem Deep-Suspend; 0.4.5 das fehlende Audiogerät bei eingestecktem Kopfhörer;
0.4.6 benannte das Paket in `macbook91-cs4208-dkms` um; 0.5.0 führte keinen
Kernel-Quelltext mehr mit; 0.5.1 machte das Tarball reproduzierbar und
korrigierte den Buchsen-Callback.
