# Herkunft und Lizenzen

[English](../LICENSING.md)

Verbindlich sind die Lizenztexte in `LICENSES/`; bei Abweichungen gilt die
englische Seite.

Das Modul stammt von Mainline `sound/hda/codecs/cirrus/cs420x.c` ab; die
lokale Änderung wird klein und eingegrenzt gehalten und steht in
`src/cs420x-a1534/local-changes.patch`.

Lizenzen nach Pfad. Quell-, Skript- und Konfigurationsdateien nennen dieselbe
Lizenz in einer Zeile `SPDX-License-Identifier`; Dokumentation, Daten, Patches,
`VERSION` und die erzeugte `.SRCINFO` tragen keine und folgen der Tabelle.
`LICENSE` enthält den Text der GPL-3.0 (auch als
`LICENSES/GPL-3.0-or-later.txt`), `LICENSES/` die anderen.

| Pfad | Lizenz |
| --- | --- |
| `src/cs420x-a1534/<series>/cs420x.c`, `upstream/` und `kheaders/` (beim Bauen von Linux geholt, nie versioniert), `src/cs420x-a1534/local-changes.patch` | GPL-2.0-or-later, wie in Linux |
| `src/cs420x-a1534/vendored/ORIGINAL-a1534_sequence.h` (Markierung: `ORIGINAL-a1534_sequence.h.license`), `a1534_sequence.patch` und das abgeleitete `a1534_sequence.h` | GPL-2.0-only, eine Annahme: `vendored/PROVENANCE.md` |
| `src/cs420x-a1534/a1534_*.h`, `tests/*.c` | GPL-2.0-or-later: ins Kernelmodul eingebaut oder mit dessen Headern |
| was das Modul baut oder seine Quellen zusammensetzt: `src/cs420x-a1534/Makefile` und `dkms.conf`, `packaging/fetch-upstream.sh` und `packaging/upstream.lock`, und die Protokolle, die der Abruf für den Build schreibt (`UPSTREAM.lock`, `UPSTREAM.sha256`, `vendored/PROVENANCE.sha256`, `kheaders/KERNEL-SERIES`) | GPL-2.0-or-later: Abschnitt 3 der GPLv2 zählt die Skripte, die Übersetzen und Installieren des Moduls steuern, zu seinem Quelltext |
| `src/cs420x-a1534/contrib/acp/` | LGPL-2.1-or-later, wie die alsa-card-profile-Dateien, von denen sie abstammen; der ursprüngliche Hinweis steht weiter in jeder Datei |
| `tools/macbook91-fetch-macos-recovery`, `tools/macbook91-verify-recovery-image` | BSD-3-Clause, abgeleitet von `macrecovery.py` aus OpenCorePkg (`LICENSES/BSD-3-Clause.txt`) |
| alles andere: Werkzeuge, Tests, Paketierung, das `Makefile` der obersten Ebene, Konfiguration, Dokumentation, Daten | GPL-3.0-or-later |

GPL-3.0 darf nicht ins Kernelmodul, weil der Kernel GPL-2.0-only ist, und wer
ein gebautes Modul weitergibt, muss dessen Build-Dateien ebenfalls unter der
GPLv2 bereitstellen. Ein aus diesen Quellen gebautes Modul verbindet
GPL-2.0-or-later- und GPL-2.0-only-Code; `MODULE_LICENSE("GPL")` in `cs420x.c`,
unverändert aus Linux, meldet dem Kernel GPL Version 2.

Die beiden Recovery-Werkzeuge stammen von
`Utilities/macrecovery/macrecovery.py` aus OpenCorePkg
(<https://github.com/acidanthera/OpenCorePkg>) und behalten dessen
BSD-3-Clause-Lizenz und Urheberhinweise. Die A1534-Verbsequenz kommt aus
<https://github.com/leifliddy/macbook12-audio-driver>, das keine Lizenz nennt;
`src/cs420x-a1534/vendored/PROVENANCE.md` hält fest, woher sie kommt, wer sie
geschrieben hat und warum sie als GPL-2.0-only behandelt wird. Wenn du Rechte
daran hast und der Aufnahme widersprichst, eröffne ein Issue, dann wird sie
entfernt. Für Zitate aus anderen Werken in `docs/` gelten die Bedingungen jener
Werke. Frühere Releases (bis 20261020.01) erschienen unter eigener Lizenzierung;
sie sind nicht Teil dieses Repositorys.

`docs/AMPLIFIER-PROTOCOL.md` und `docs/APPLE-I2C-AUDIT.md` beschreiben eine
Schnittstelle, die durch Disassemblieren von Apples eigenem Treiber gewonnen
wurde, allein um Hardware zu betreiben, die ihrem Besitzer bereits gehört.
**Es sind keine Apple-Binärdateien enthalten, und weder Code noch Daten von
Apple sind kopiert.** Für die Interoperabilitätsforschung beschreibt `docs/`,
was aus Apples AppleHDA-Treiber gewonnen wurde: Pseudocode-Beschreibungen von
sechs seiner Routinen, für dieses Projekt aus der Disassemblierung geschrieben
(`docs/APPLE-I2C-AUDIT.md`, Abschnitte 2 bis 5 und 8; die Abschnitte 2.1 bis
2.3 und 3 von `docs/AMPLIFIER-PROTOCOL.md` geben vier davon knapper wieder),
und Fakten wie Registeradressen und -werte, I2C-Adressen und
Layout-Einstellungen, in eigenen Worten und Tabellen des Projekts.
