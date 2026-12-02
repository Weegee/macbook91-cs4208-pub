# macbook91-cs4208

[English](README.md)

Interne Lautsprecher, Kopfhörer, Mikrofon und **Ton nach dem Tiefschlaf** für den
Cirrus Logic CS4208 im **MacBook9,1 (A1534)**, als DKMS-Modul außerhalb des Kernels
für Arch-Derivate.

Der Mainline-Kernel kennt für diesen Codec kein MacBook9,1. Ohne diesen Eintrag
kann der generische HD-Audio-Parser dem Lautsprecherpfad kein PCM zuordnen, und
nach einem Suspend bleiben die Lautsprecher bis zum Neustart stumm. Dieses Paket
behebt beides.

## Installieren

Voraussetzungen: `base-devel`, `dkms`, die Header jedes Kernels, den du nutzt,
und für Kernel, die mit clang gebaut sind (CachyOS), `clang`, `lld` und `llvm`.

1. Lade `PKGBUILD`, `macbook91-cs4208.install`, das Quell-Tarball
   `macbook91-cs4208-dkms-VERSION.tar` und `SHA256SUMS` aus dem
   [neuesten Release](https://github.com/Weegee/macbook91-cs4208-pub/releases/latest)
   in einen neuen Ordner.
2. Prüfe in diesem Ordner die Dateien, baue, installiere und starte neu:

   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   makepkg -si
   ```

   Die Prüfung gibt drei `OK`-Zeilen aus (`PKGBUILD`, die `.install`-Datei und das
   Tarball). Achte auf alle drei: der Exit-Status allein zeigt das nicht.

3. Starte nach dem Neustart die Prüfung in einem Terminal und beantworte die
   Hörfragen (`--no-sound` führt nur die Softwareprüfungen aus):

   ```bash
   macbook91-audio-verify
   ```

Zum Rückgängigmachen entfernst du das Paket und startest neu; der Standard-Codec
des Kernels ist wieder da:

```bash
sudo pacman -R macbook91-cs4208-dkms
```

## Was es tut

| | |
| --- | --- |
| Interne Lautsprecher | vier Kanäle über Wandler `0x0a` → Pin `0x1d`, 44,1 kHz, 16 Bit |
| Kopfhörer | Wandler `0x02` → Pin `0x10`, mit Hotplug in beide Richtungen |
| Mikrofon | intern, wie im generischen Pfad; ein Headset-Mikrofon wird nicht erkannt (`docs/HEADSET-MIC.md`, englisch) |
| Tiefschlaf | die Lautsprecher funktionieren nach S3 weiter |
| Rückweg | `pacman -R` und Neustart bringen den Standard-Codec zurück |

Es wird **nur** auf diesem Gerät aktiv: DMI muss `MacBook9,1` melden und der Codec
muss ein CS4208 sein. Jede andere CS420x-Maschine behält das Mainline-Verhalten.

## Was belegt ist

Auf dem Gerät bestätigt: vierkanalige Lautsprecher ab Kaltstart, Kopfhörer mit
Hotplug, internes Mikrofon, Ton vor und nach einem Tiefschlaf, sauberer Rückweg,
DKMS-Build mit clang.

Die Suite in `tests/` hat 343 hermetische Tests; sie brauchen weder root noch
Hardware noch Ton und sagen deshalb nichts über die Lautsprecher selbst.

Nicht bestätigt: Release 20261119.01 ist nicht auf Hardware gelaufen, und kein
Kernel der Serie 7.3 hat dieses Modul geladen. Ein echtes Telefonat mit Headset
ist nicht gelaufen. HDMI ist nicht Teil des Umfangs. Je Release und Kernel:
`docs/de/WHAT-IS-PROVEN.md`.

## Weiterlesen

| Du willst | Lies |
| --- | --- |
| Installation im Detail, Entfernen, was nicht gelaufen ist | `docs/de/INSTALL.md` |
| was auf Hardware gelaufen ist | `docs/de/WHAT-IS-PROVEN.md` |
| was sich je Release geändert hat | `docs/CHANGELOG.md` (englisch) |
| warum die Lautsprecher verstummten | `docs/entwicklung/SUSPEND-DEFECT.md`, `docs/ROOT-CAUSE.md` (englisch) |
| Bauen, Werkzeuge, Tests, Release, Aufbau | `docs/entwicklung/BUILD.md`, `docs/RELEASING.md`, `STRUCTURE.md` (englisch) |

## Mitarbeit von KI

Claude (ein KI-Modell von Anthropic) hat Code, Tests und Doku des Projekts
geschrieben; der Maintainer hat die Richtung vorgegeben und entschieden.
Hardwareprüfungen liefen auf einem MacBook9,1 unter Anleitung des Maintainers und
zählen nur so weit, wie `docs/test-status.json` sie als gelaufen ausweist. Commits
mit Claudes Beitrag tragen einen Co-Authored-By-Trailer. Lies den Code, bevor du
ein Kernelmodul lädst oder ein Skript als root ausführst.

## Fehler melden und Lizenz

Eröffne ein Issue unter <https://github.com/Weegee/macbook91-cs4208-pub/issues>
und nenne Kernel (`uname -r`), Paketversion (`pacman -Q macbook91-cs4208-dkms`)
und die Ausgabe von `macbook91-audio-verify`.

Das Modul stammt vom Mainline-`cs420x.c` ab (GPL-2.0-or-later); alles andere ist
GPL-3.0-or-later, mit benannten Ausnahmen: `docs/LICENSING.md`.
