# Enter + Ctrl: macOS Globe

Die linke äußere und innere Daumentaste (Enter + Ctrl, Positionen 30 + 32)
senden jetzt `&kp GLOBE` statt `&mo NAV`. Beide Tasten innerhalb von 80 ms
drücken und für Kombinationen mit einer weiteren Taste gedrückt halten.
Beim Loslassen einer Daumentaste wird Globe freigegeben. Die mittlere
Daumentaste gehört nicht dazu: Alle drei zusammen schalten weiterhin Game.
Die Kombination gilt wie bisher im Basis-, Linux- und macOS-Modus. Der rechte
äußere Daumen aktiviert weiterhin NAV beim Halten.

Das gilt für Skeletyl und Corne Choc Pro, da Corne dieselbe Keymap einbindet.
Beide Gerätekonfigurationen aktivieren ausdrücklich den vollständigen
Consumer-HID-Report, damit Usage `0x029D` übertragen werden kann.

## Grenze zur echten Apple-Fn-Taste

ZMK v0.3 definiert `GLOBE` als Consumer Usage Page `0x0C`, Usage `0x029D`
(`C_AC_NEXT_KEYBOARD_LAYOUT_SELECT`). Das ist ein an den Host gesendeter
HID-Tastencode, keine Layer-Emulation. Es ist aber **nicht** Apples
`KeyboardFn` auf Usage Page `0x00FF`, Usage `0x0003`.

ZMK v0.3 hat für diese Apple-Vendor-Usage weder einen Report-Eintrag noch
einen passenden Übertragungspfad. Nur einen numerischen Keycode zu definieren
oder die USB-Kennung zu ändern würde das nicht beheben. `GLOBE` ist daher
kein belegter vollständiger Ersatz für die native Apple-Fn-Taste. ZMKs
Upstream-Tests berichten insbesondere Einschränkungen bei Fn+Backspace und
Fn+Pfeiltasten. Eine vollständige Fn-Implementierung ist hier nicht erreicht.
Falls diese Funktionen benötigt werden, ist eine zusätzliche macOS-Zuordnung
zu `fn` (z. B. über Karabiner-Elements) oder eine separat entwickelte und auf
USB und Bluetooth geprüfte Erweiterung der Firmware erforderlich.

Quellen:

- [GLOBE in ZMK v0.3](https://github.com/zmkfirmware/zmk/blob/v0.3/app/include/dt-bindings/zmk/keys.h#L1444)
- [HID-Report in ZMK v0.3](https://github.com/zmkfirmware/zmk/blob/v0.3/app/include/zmk/hid.h)
- [Upstream-Tests und Fn-Einschränkungen](https://github.com/zmkfirmware/zmk/pull/1938)

## Prüfung auf der Tastatur

Nach Build und Flashen der passenden linken Hälfte (gegebenenfalls eine in
ZMK Studio gespeicherte Keymap zurücksetzen):

1. Enter und Ctrl einzeln müssen ihr bisheriges Verhalten behalten.
2. Enter + Ctrl darf NAV nicht aktivieren. Die rechte Hand muss weiterhin
   die Basisbelegung statt der F-Tasten senden.
3. In einem HID-Event-Viewer muss die Kombination Consumer `0x0C/0x029D`
   mit Drücken und Loslassen erzeugen, ohne Enter oder Ctrl zusätzlich.
4. Die in macOS konfigurierte Globe-Aktion und Globe+E / Globe+C prüfen.
   Das tatsächliche Ergebnis hängt von macOS-Version und Einstellungen ab.
   Eine geöffnete Emoji-Übersicht allein beweist keine vollständige Fn-Funktion.
5. Beide Druckreihenfolgen, beide Loslassreihenfolgen, die Drei-Daumen-Game-
   Kombination und den rechten NAV-Daumen prüfen; USB und Bluetooth getrennt.

Lokal geprüft: `GLOBE` löst mit den Original-Headern von ZMK v0.3 zu
`0x000C029D` auf. Die unveränderten Consumer-Press/Release-Funktionen aus
dieser Version wurden isoliert kompiliert und über 100 Drück-/Loslasszyklen
geprüft; der FULL-Wertebereich akzeptiert den Code, BASIC weist ihn ab.
Das prüft die HID-Zustandsverwaltung, nicht die Übertragung oder macOS.
Die gemeinsame Combo und beide Gerätekonfigurationen wurden statisch geprüft;
`git diff --check` war erfolgreich.

Eine Bestätigung dieser Hardwaretests steht aus. Ein Firmware-Build ist
lokal ohne West, CMake/Ninja und ARM-/Zephyr-Toolchain nicht möglich. Der
vorhandene GitHub-Actions-Workflow baut die Firmware beim Push oder bei
manueller Ausführung.
