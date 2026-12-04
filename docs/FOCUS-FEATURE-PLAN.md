# Plan: Feature „Focus“ (externe Fokus-Sitzung, z. B. aus Tagwerk)

Auftrag für Claude Code auf Daniels Mac, im Ordner `~/vorssaint-utils`.
Erst `CONTRIBUTING.md` und `docs/AI-CONTRIBUTIONS.md` lesen. Nach jedem Schritt
`./build.sh --dev` und `./build.sh --test-suite=...` laufen lassen, am Ende
`./build.sh --test` und `./build.sh --install`. Builds ohne Warnungen.

## Ziel (Daniels Worte)
Der Fokus aus Tagwerk soll NICHT mehr den eingebauten Timer nutzen, sondern ein
eigenes Feature sein:
- unter **Features** ein- und ausschaltbar wie jedes andere Feature, gehört zur Dynamic Island,
- eigene **Seite (Section)** in der Insel,
- eigene **Kachel im Controls-Bereich**,
- dauerhaft als **Live-Aktivität** neben der Kamera: Zeit in der Quest-Farbe, Fortschrittsring;
  Musik soll daneben weiter sichtbar bleiben (Begleiter-Mechanik wie beim Timer),
- aufgeklappt: Aufgabentitel, große Zeit, breiter Fortschrittsbalken, Pause/Weiter.

## Vorlage
Das Feature **Watch** ist fast dieselbe Form (Feature + Seite + Live-Aktivität +
eigene Strings-Datei). Jede Stelle, die `notchWatch`, `NotchWatch` oder
`.watch` nennt, zeigt, wo „Focus“ eingetragen werden muss (rund 26 Dateien):
`grep -rln 'notchWatch\|NotchWatch\|\.watch\b' Sources Tests Resources`

## Datenquelle: Links
Neues Präfix `vorssaint://focus/…` (Developer-App `vorssaint-dev://focus/…`):
- `start?title=…&color=RRGGBB&elapsed=SEKUNDEN&goal=SEKUNDEN` – Sitzung anlegen oder ersetzen (läuft)
- `pause`, `resume`, `stop`
Optional `source=Tagwerk` (Anzeigename, Klick auf die Seite öffnet die App über
`NSWorkspace` per Bundle-ID `bundle=…`, falls angegeben).

Die bestehenden `vorssaint://timer/…`-Links und `NotchTimerLabel` (aus den
Commits „feat(notch): start and control the timer…“ und „…title, color and
progress“) werden danach wieder entfernt, damit der eingebaute Timer
unverändert bleibt. `NotchTimerCommand.decode` und die Tests dazu sind eine
gute Vorlage für `NotchFocusCommand`.

## Schritte
1. **Modell + Links** (`Services/Notch/NotchFocusSupport.swift`): `NotchFocusSession`
   (title, color: ColorValue?, anchor/pausedReading wie `NotchTimerSession` für eine
   Stoppuhr, goal), `NotchFocusCommand.decode(URL)`. Tests in neuer Suite
   `NotchFocusTests` (in `Tests/TestSuite`-Liste und `build.sh` TEST_SOURCES eintragen).
2. **Service** (`NotchFocusService`, ObservableObject, memory-only wie der Timer).
   `AppDelegate.application(_:open:)` leitet `focus`-Links weiter.
3. **Feature-Katalog**: `AppFeature.notchFocus` in `Core/FeatureCatalog.swift`
   (Symbol z. B. `scope`), Verfügbarkeit, Defaults-Key `notchFocusEnabled`,
   Presets, Feature-Hub, Sichtbarkeit. Alle Stellen wie bei `notchWatch`.
4. **Modul/Seite**: `NotchModule.focus` (Symbol, Kürzel-Taste, Verfügbarkeit,
   Reihenfolge), `UI/Notch/NotchFocusView.swift` (Titel, Zeit, `NotchMeter`,
   Pause/Weiter). In `NotchView` einhängen.
5. **Live-Aktivität**: `NotchCompactActivity.focus` mit Strip wie
   `NotchTimerStrip` (Zeit rechts in Quest-Farbe, links Ring oder Begleiter, z. B. Musik).
   In `NotchSupport.compactActivities(...)` und den Live-Activity-Einstellungen eintragen.
6. **Controls-Kachel**: `NotchControlItem.focus` (zeigt Titel/Zeit, Tippen öffnet die Seite).
7. **Strings**: `Core/NotchFocusStrings.swift` mit allen Sprachen aus
   `AppLanguage.allCases` (Deutsch und Englisch sorgfältig, die anderen sinnvoll).
8. Timer-Link-Code aus Schritt „Datenquelle“ zurückbauen, Tests anpassen.

## Fertig, wenn
- `./build.sh --test` grün, `./build.sh` ohne Warnungen.
- `open "vorssaint://focus/start?title=Test&color=4CD97B&elapsed=600&goal=1800"`
  zeigt die Live-Aktivität; Feature unter Features abschaltbar; Seite und Controls-Kachel da.
- Musik läuft parallel und bleibt sichtbar.

## Tagwerk-Seite (danach, im Tagwerk-Repo)
`TimerStore.syncVorssaint()` schickt dann `vorssaint://focus/start…`, `pause`/`stop`
statt `vorssaint://timer/…`.
