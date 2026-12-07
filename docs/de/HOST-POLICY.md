# Audio-Einstellungen des Rechners: power_save und RTKit

[English](../HOST-POLICY.md)

Geschrieben am 2026-10-14 als Antwort auf eine Übergabe des Projekts
macbook91-hw-fixes, das `journalctl -b -p4` auf dem Testrechner durchgesehen
hat. Beide Fragen betreffen Rechnerkonfiguration, die nicht diesem Paket gehört.
Kennzeichen: **VERIFIED** = auf dem MacBook9,1 mit dem genannten Befehl gelesen
oder gemessen; **NOT VERIFIED** = gefolgert oder berichtet, nicht gemessen;
**REFUTED** = geprüft und als falsch befunden. Namen lokaler Hooks der
Energieverwaltung stehen als `legacy-hook-<name>`; die echten Dateinamen weichen
ab.

## 1. snd_hda_intel power_save

### 1.1 Entscheidung

Das Paket liefert **keine power_save-Regel**: keine udev-Regel, keine Datei in
`/etc/modprobe.d`. Die Werte, die Werkzeuge des Rechners setzen, bleiben. Die
Vorgabe des Kernels ist 10 (`CONFIG_SND_HDA_POWER_SAVE_DEFAULT=10`).
cachyos-settings verlangt am Netz 0 und stellt im Akkubetrieb den gesicherten
Wert wieder her, oder 10, wenn keiner gesichert ist. Auf dem Testrechner gilt 1
im Akkubetrieb und am Netz (beides VERIFIED, 1.2). TLP schreibt den Wert bei
einem Start im Akkubetrieb (VERIFIED); dass TLP ihn auch am Netz bei jedem
Ereignis der Stromversorgung wieder auf 1 setzt, ist gefolgert (NOT VERIFIED,
1.2). Die udev-Fehlermeldungen sind ein Fehler in cachyos-settings, den das
Ursprungsprojekt schon behoben hat (1.4); sie sind hier beschrieben, nicht
übersteuert.

### 1.2 Belege

| Aussage | Stand | Wie |
| --- | --- | --- |
| Im Akkubetrieb ist `power_save` 1 und `power_save_controller` Y | VERIFIED 2026-10-14 | `cat /sys/module/snd_hda_intel/parameters/power_save{,_controller}`, BAT0 `Discharging`, ADP1 `online=0` |
| Am Netz ist `power_save` ebenfalls 1, obwohl die Netz-Regel von cachyos-settings 0 schreibt | VERIFIED 2026-10-14 09:53 | derselbe Befehl, BAT0 `Charging`, ADP1 `online=1`; die Zustandsdatei der Regel enthält `1` (um 09:43:28 von der Netz-Regel geschrieben, die den alten Wert sichert, bevor sie 0 schreibt) |
| Die Vorgabe des Kernels ist 10 | VERIFIED 2026-10-14 | `zcat /proc/config.gz \| grep SND_HDA_POWER_SAVE_DEFAULT` gibt `CONFIG_SND_HDA_POWER_SAVE_DEFAULT=10` aus; kein `power_save` in `/etc/modprobe.d`, `/usr/lib/modprobe.d` oder `/proc/cmdline` |
| TLP schreibt den Akku-Wert 1 | VERIFIED 2026-10-14 für Starts im Akkubetrieb | Start 0 im Akkubetrieb: Die card0-Regel schlägt um 08:57:20 fehl, `journalctl -b 0 -u tlp` zeigt um 08:57:22 `tlp[1045]: Applying power save settings...done.`, und danach liest man im Akkubetrieb 1; `SOUND_POWER_SAVE_ON_BAT` von TLP hat die Vorgabe 1 (`/usr/share/tlp/defaults.conf:49`) |
| TLP setzt ihn am Netz wieder auf 1 | NOT VERIFIED (gefolgert) | tlp 1.10.2 ist aktiv (`systemctl is-active tlp`); `/usr/lib/udev/rules.d/85-tlp.rules` führt bei jeder power_supply-Änderung `tlp auto` aus; `/usr/share/tlp/func.d/05-tlp-func-pm:165-195` schreibt `SOUND_POWER_SAVE_ON_AC`, Vorgabe 1 (`/usr/share/tlp/defaults.conf:48`), und `/etc/tlp.d/99-legacy-hook-tlp.conf` setzt es nicht. Welche Regel zuletzt schrieb, wurde nicht verfolgt (kein udev-Debuglauf) |
| Mit 1 ist der CS4208-Codec fast die ganze Leerlaufzeit abgeschaltet: 2037 s suspendiert gegen 4 s aktiv nach 34 min Laufzeit | VERIFIED 2026-10-14 | `/sys/bus/hdaudio/devices/hdaudioC0D0/power/runtime_{suspended,active}_time` |
| Jedes Aufwachen aus dem Runtime-Suspend spielt die ganze A1534-Initialisierung erneut ab, weil `cs_suspend()` bei jedem Wechsel nach D3 `bringup_valid` löscht | VERIFIED (Quelltext) | Kommentar über `a1534_resume()` in `src/cs420x-a1534/a1534_pcm.h`, `cs_suspend()` in `local-changes.patch` |
| Dieses Abspielen verursacht ein hörbares Knacken oder einen abgeschnittenen Anfang | NOT VERIFIED | die Dauer ist ungemessen (derselbe Kommentar); der Maintainer hat im Akkubetrieb nie ein Knistern, Knacken oder einen abgeschnittenen Anfang bemerkt (Maintainer, 2026-10-14) |
| `power_save=0` kostet messbar mehr Akku als 1 | NOT VERIFIED | der Maintainer hat die Messung am 2026-10-14 abgelehnt; das Stromsparkonzept des Kernels schaltet den ungenutzten Codec ab, die Richtung ist also erwartet, die Größe unbekannt |
| Das Repository enthält Belege für Knistern bei irgendeinem power_save-Wert | REFUTED | `rg -n -i 'power_save\|crackl\|knack' docs src tools` findet nur das Auslesen durch den Sammler |

### 1.3 Warum das Paket nichts vorgibt

1. cachyos-settings setzt am Netz 0 wegen Knisterns „auf mancher Hardware“.
   Dieser Codec hat beim Akku-Wert 1 keines gezeigt (Bericht des Maintainers).
   Ob der Maintainer auch am Netz beim Wert 1, den TLP dort setzt, zugehört hat,
   ist NOT VERIFIED. Der Kommentar in der TLP-Konfiguration dieses Rechners
   sagt, `SOUND_POWER_SAVE_ON_AC=0` nur zu setzen, wenn der erste Ton nach einer
   Pause knistert; das ist der Schalter des Rechners, und der, den man dann
   nutzt.
2. `power_save` gehört zum Treiber des HDA-Controllers und gilt auch für den
   HDMI-Codec (`hdaudioC0D2`). Ein CS4208-Paket, das den Wert überschreibt,
   bestimmte über Hardware, die ihm nicht gehört.
3. Eine eigene `/etc/udev/rules.d/20-audio-pm.rules` aus diesem Paket würde die
   Regel des Ursprungsprojekts verdecken, und damit auch dessen Korrektur,
   solange das Paket installiert ist.

Neu prüfen nur, wenn im Akkubetrieb ein Knacken oder ein abgeschnittener Anfang
zu hören ist, der am Netz nicht auftritt. Dann zuerst messen: Der erste
Verdächtige ist das erneute Abspielen der Initialisierung, nicht der
power_save-Wert.

### 1.4 Die zwei udev-Meldungen: ein Fehler in cachyos-settings

Die Regeldatei ist `/usr/lib/udev/rules.d/20-audio-pm.rules` aus
cachyos-settings 1:1.4.1-1 (VERIFIED, `pacman -Qo`).

**card0, einmal je Start im Akkubetrieb.** Die add-Regel führt
`touch <Zustand>; [[ <BAT0-Status> != "Discharging" ]] && <sichern> && echo 0 > power_save`
aus. Im Akkubetrieb ist der Test falsch, die `&&`-Kette endet mit Status 1, und
udev protokolliert „failed with exit code 1“. Nichts geht kaputt: power_save
bleibt auf der Kernel-Vorgabe 10, bis TLP zwei Sekunden später 1 schreibt
(08:57:22 am 2026-10-14). VERIFIED: je eine solche Zeile in den letzten drei
Starts (2026-10-13 20:22:48, 2026-10-14 08:44:42, 08:57:20), jeweils im
Akkubetrieb gestartet.

**ADP1, nach einem erneuten Abspielen der udev-change-Ereignisse.** Dieselbe
add-Regel legt die Zustandsdatei vor dem Test mit `touch` an, ein Start im
Akkubetrieb lässt also `/run/udev/snd-hda-intel-powersave` leer (VERIFIED:
Größe 0 beim Start im Akkubetrieb, um 08:57:20 von der card0-Regel angelegt;
seit dem Anstecken ans Netz um 09:43:28 steht `1` darin, als die Netz-Regel den
alten Wert dort sicherte). Die Akku-Regel führt dann
`echo $(cat <Zustand> || echo 10) > power_save` aus. `cat` einer leeren Datei
gelingt, der Ersatzwert 10 greift nie, eine leere Zeichenkette wird geschrieben,
und das Schreiben scheitert mit Status 1. Der Kernel weist die leere
Zeichenkette ab: VERIFIED 2026-10-14 gegen 09:54 durch Schreiben einer leeren
Zeile in den Parameter als root, `tee` meldete `Invalid argument` und der Wert
blieb 1. Die drei ADP1-Zeilen (2026-10-13 22:11:59 und 22:22:37, 2026-10-14
08:53:41) fallen jeweils in dieselbe Sekunde, in der systemd-logind alle
Eingabegeräte neu ankündigt, also in ein erneutes Abspielen der
udev-change-Ereignisse nach Snapshot- oder Paketvorgängen (VERIFIED,
Zeitstempel im Journal; welcher Befehl es auslöste, ist NOT VERIFIED).
`tlp auto` von TLP läuft bei denselben power_supply-Ereignissen (1.2), auf dem
Testrechner folgt dem fehlgeschlagenen leeren Schreiben also eine 1 von TLP
(NOT VERIFIED, Reihenfolge nicht verfolgt). Die Vermutungen der Übergabe: „die
Datei ist leer“ VERIFIED; „die Datei fehlt“ REFUTED für diese Starts; „das
Schreiben scheitert, während der Codec suspendiert ist“ NOT VERIFIED und zur
Erklärung der Zeilen nicht nötig.

**Ursprungsprojekt.** Der Commit `c8e575bbd4` von CachyOS-Settings,
„udev/audio-pm: Misc fixes (#245)“, 2026-09-24, ersetzt die eingebetteten Regeln
durch ein Hilfsprogramm `/usr/lib/udev/audio-pm-ctl`, dessen Schritt `init` im
Akkubetrieb 0 zurückgibt und dessen Schritt `battery` 10 schreibt, wenn die
Zustandsdatei leer ist oder fehlt (gelesen am 2026-10-14 im
[Repository CachyOS-Settings](https://github.com/CachyOS/CachyOS-Settings),
Zweig master, von der Planungssitzung des Audits; die umsetzende Sitzung hat es
nicht erneut geholt). Das installierte 1:1.4.1-1 enthält ihn noch nicht
(VERIFIED: Text der installierten Regel; `pacman -Si` führte am 2026-10-14
1:1.4.1-1 als neueste Fassung). Nichts lokal zu tun: Die Meldungen verschwinden
mit dem ersten Release von cachyos-settings, das den Commit enthält. Dann zu
erwartende Nebenwirkung: Bei einem Start im Akkubetrieb ohne Netz zuvor kann der
Akku-Wert 10 statt 1 werden. Beide Werte schalten das Stromsparen ein. Auf dem
Testrechner schreibt TLP den Wert ohnehin danach neu (1.2).

Prüfung nach einem Update von cachyos-settings (die zweite Zeile muss
`helper-present` ausgeben, die dritte `0`):

```fish
pacman -Q cachyos-settings
test -x /usr/lib/udev/audio-pm-ctl; and echo helper-present
journalctl -b -p4 | grep -c -E 'snd-hda-intel-powersave|snd_hda_intel/parameters'
```

## 2. RTKit

### 2.1 Entscheidung

**rtkit bleibt installiert** (installiert am 2026-10-14). Keine Konfiguration
für module-rt und nichts in diesem Paket: Echtzeit-Scheduling für PipeWire ist
nicht CS4208-spezifisch.

### 2.2 Belege

| Aussage | Stand | Wie |
| --- | --- | --- |
| Die Übergabe: „pipewire und wireplumber melden RTKit-Fehler“ | VERIFIED für den Anmeldebildschirm, REFUTED für die Benutzersitzung | jede Zeile `mod.rt: RTKit …` bei `-p4` in den Starts vom 2026-10-13 und 2026-10-14 hat `_UID=957` (`plasmalogin`); pipewire, wireplumber und pipewire-pulse des Benutzers haben keine protokolliert (`journalctl -b <n> -p4 -o verbose`, nach `_UID` gruppiert) |
| Die Übergabe: Echtzeit kommt aus `99-realtime-privileges.conf` | REFUTED | der Benutzer ist in `audio`, nicht in `realtime` (`id -nG`); die Grenze ist `@audio - rtprio 99` aus `/etc/security/limits.d/20-audio.conf` (cachyos-settings); `/proc/<pid>/limits` und `LimitRTPRIO` lesen 99 |
| Vor rtkit: Datenschleifen-Threads SCHED_FIFO 88 (pipewire), 83 (wireplumber, pipewire-pulse) | VERIFIED 2026-10-14 09:30 | `ps -L -o tid,cls,rtprio,comm` auf Prozessen, die um 08:57 starteten, bevor rtkit um 09:15 installiert wurde |
| Nach rtkit, mit neu gestarteten Benutzerdiensten: 88 (pipewire), 83 (wireplumber), 83 (pipewire-pulse); seit dem Neustart keine RTKit- oder mod.rt-Zeile bei `-p4` (die einzigen `-p4`-Zeilen in diesem Zeitraum sind Hinweise `No object for name …` von plasmashell und kded6 durch den Neustart selbst); rtkit-daemon inaktiv | VERIFIED 2026-10-14 | `systemctl --user restart pipewire pipewire-pulse wireplumber` am 2026-10-14 09:56:11, derselbe `ps`-Befehl, `journalctl -b --since 2026-10-14 09:56:11 -p4` |
| module-rt in PipeWire 1.6.9 kennt `rtkit.enabled` und `rtportal.enabled` | VERIFIED | `strings /usr/lib/pipewire-0.3/libpipewire-module-rt.so`; auch `nice.level`, `rt.prio`, `rt.time.soft`, `rt.time.hard`, `rlimits.enabled`, `uclamp.min`, `uclamp.max` |
| Die RTKit-Meldungen von Anmeldebildschirm und Portal sind mit installiertem rtkit weg | VERIFIED 2026-10-15 | der Start vom 2026-10-14 12:29:53, nach der Installation von rtkit, hat keine RTKit- oder RealtimeKit-Zeile bei `-p4` (Befehl in 2.4); die drei Starts, deren Anmeldebildschirm vor rtkit lief, hatten 21, 21 und 36 |

### 2.3 Warum Weg (b)

- **(a) so lassen**: behält 18 Zeilen des Anmeldebildschirms und 3 des Portals im
  `-p4`-Journal jedes Starts (VERIFIED für den Start vom 2026-10-14: 12 + 6
  Zeilen des Anmeldebildschirms, 3 Zeilen von `xdg-desktop-portal`).
- **(c) module-rt mit `rtkit.enabled = false`**: Die Benutzersitzung fragt RTKit
  ohnehin nie, stummschalten würde es also die Zeilen des Anmeldebildschirms,
  was systemweite Drop-ins für `/etc/pipewire` und WirePlumber bedeutet. Der
  Anmeldebildschirm hat kein `RLIMIT_RTPRIO`, dort nähme es also das
  Echtzeit-Scheduling weg, nicht eine Meldung. Außerdem bliebe die Meldung des
  Portals, die keine PipeWire-Einstellung erreicht.
- **(b) rtkit**: Der Anmeldebildschirm bekommt Echtzeit über RTKit, das Portal
  findet `org.freedesktop.RealtimeKit1`, und die Benutzersitzung bleibt auf
  ihrem rlimit-Weg mit den oben gemessenen Prioritäten.

### 2.4 Noch offen

- Erledigt 2026-10-15: Beim Start vom 2026-10-14 12:29:53, nach der Installation
  von rtkit, gibt dies `0` aus (VERIFIED; bei den drei Starts, deren
  Anmeldebildschirm vor rtkit lief, waren es 21, 21 und 36):
  `journalctl -b -p4 | grep -c -i -E 'rtkit|realtimekit'`
- Nicht RTKit und hier nicht behandelt: WirePlumber im Anmeldebildschirm
  protokolliert `Failed to get percentage from UPower: NameHasNoOwner`
  (2026-10-14 08:57:25), zwei Sekunden bevor `upower.service` aktiv wurde
  (08:57:27). Ein Effekt der Startreihenfolge in dieser Sitzung (Zeitstempel
  VERIFIED; die Ursache ist NOT VERIFIED), zurückgegeben an macbook91-hw-fixes.
