# Paket installieren und entfernen

[English](../INSTALL.md)

Für Arch Linux und Derivate. Die Kurzfassung steht im README.

Voraussetzungen: `base-devel`, `dkms`, die Header jedes Kernels, den du nutzt,
und für Kernel, die mit clang gebaut sind (CachyOS), `clang`, `lld` und `llvm`.
Der Build bricht ab, wenn die Toolchain-Familie nicht zu der des Kernels passt,
statt ein Modul zu bauen, das sich lädt und falsch arbeitet.

1. Öffne das [neueste Release](https://github.com/Weegee/macbook91-cs4208-pub/releases/latest)
   und lade `PKGBUILD`, `macbook91-cs4208.install`, das Quell-Tarball
   `macbook91-cs4208-dkms-VERSION.tar` und `SHA256SUMS` in einen neuen Ordner.
   VERSION ist die Version des Releases, zum Beispiel `20261102.01`.
2. Prüfe in diesem Ordner die Dateien:

   ```bash
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   Die Ausgabe nennt drei Dateien, jede mit `OK`:

   ```text
   PKGBUILD: OK
   macbook91-cs4208.install: OK
   macbook91-cs4208-dkms-VERSION.tar: OK
   ```

3. Baue und installiere das Paket:

   ```bash
   makepkg -si
   ```

4. Starte neu.
5. Prüfe die Installation in einem Terminal und beantworte die Hörprüfungen,
   wenn sie gefragt werden:

   ```bash
   macbook91-audio-verify
   ```

`--ignore-missing` überspringt die Zeilen von `SHA256SUMS`, deren Dateien du nicht
geladen hast (`.SRCINFO`, `STATUS.txt`, `upstream.lock` oder eine der drei Dateien
oben). Es schlägt fehl, wenn keine der gelisteten Dateien da ist, endet aber
erfolgreich, sobald eine da ist. Der Exit-Status allein zeigt also nicht, dass die
drei Dateien geprüft wurden: achte auf die drei `OK`-Zeilen.
`macbook91-audio-verify --help` listet die Optionen der Prüfung; `--no-sound`
führt nur die Softwareprüfungen aus und spielt und nimmt nichts auf.
Die Meldungen der Prüfung erscheinen auf Deutsch, wenn `LANGUAGE`, `LC_ALL`,
`LC_MESSAGES` oder `LANG` auf Deutsch stehen und das Paket `gettext` installiert ist.
Optionen und die Wörter PASS und FAIL bleiben englisch.

Zum Rückgängigmachen entfernst du das Paket und startest neu; der Standard-Codec
des Kernels ist wieder da:

```bash
sudo pacman -R macbook91-cs4208-dkms
```

Geprüft am 2026-11-09: Schritt 2, an den Dateien von Release 20261102.01. Für
diese Fassung des Textes nicht gelaufen: die Schritte 3 bis 5 und das Entfernen.
Was je Release auf Hardware gelaufen ist, steht unter
[Was belegt ist](WHAT-IS-PROVEN.md).

An diesem Release hängt kein gebautes Paket; baue es wie oben mit `makepkg`.
Führt ein späteres Release ein fertiges Paket auf, installiere stattdessen das mit
`sudo pacman -U`. Pakete sind nicht signiert. Wenn du ein eigenes pacman-Repository
pflegst, nimm das Paket wie üblich dort auf.
