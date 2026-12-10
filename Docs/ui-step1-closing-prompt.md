# Step 1: Abschluss

## Teil 1: Aufgaben für Menschen in Unity (vor oder parallel zum Coder)

| # | Aufgabe | Warum |
|---|---|---|
| H1 | **`Resources/MenuCreator/DefaultMenuPrefabCatalog.asset` mit `.meta` (und `MenuCreator.meta`) committen.** | **Kritisch:** Das Asset ist nicht im Repo (`git ls-files` prüfen). Auf allen anderen Rechnern ist der Katalog leer, und alles läuft still über den alten Weg. Es erscheint nur eine Warnung. |
| H2 | Katalog-Eintrag **PARAMETER/COLOR → `MenuNumberInputField_(VectorField)`** setzen, also dasselbe Prefab wie VECTOR. Den Eintrag mit `ImageView` entfernen. | `VectorInputView` unterstützt COLOR (4 Felder, wie bisher). `ImageView` erwartet `iconData` und zeigt bei COLOR nichts. Der „richtige“ Farbwähler steht als B-01 im Backlog. |
| H3 | vSplit-Variante, Übergangslösung: RectTransform-**Pivot y = 1** und Anker **oben** (anchorMin.y = anchorMax.y = 1). Dann prüfen, ob Scroll-Menüs oben beginnen und bis zum Ende scrollen. Auf Unity-Warnungen in der Konsole bei verschachtelten vSplits achten. | Der `ContentSizeFitter` wächst um den Pivot (heute 0.5), deshalb startet der Inhalt mittig. Die saubere Lösung kommt in Step 2 (B-07). [Annahme, bitte testen] |
| H4 | *(optional)* Prefabs nach Plan umbenennen (`MenuHSplit`, `MenuVSplit`, `MenuVectorField`). In Unity umbenennen, die Katalog-Referenzen bleiben über die GUID erhalten. | einheitliche Namen vor Stufe 2 (B-06) |
| H5 | Nach dem Coder-Schritt: im Play-Mode den neuen Toolbar-Button **„UI-Test“** prüfen und mit `forceLegacy` an/aus vergleichen. | Abnahme |

## Teil 2: Prompt für den Coder-Chat

Vorher `<AUTOR>` ersetzen (Name für den `@author`-Eintrag in den Datei-Köpfen).

```text
Du bist Senior C#/Unity-Entwickler. Es gelten ALLE Regeln aus Docs/ui-step1-coder-prompt.md
(Repo akabertson/VPET_UI_Fork, Branch claude/busy-clarke-wsxukz), mit diesen Anpassungen:
- Code-Repo: akabertson/TRACER_UI_Fork, Basis: master (Stand 3b34945 oder neuer).
- Unity 6.3 LTS, C# 9. Unity, Compiler und Package-Quellcode sind NICHT verfügbar.
- Vorgabe: Docs/ui-step1-plan.md. Backlog: Docs/ui-backlog.md (nur lesen, nichts davon umsetzen).

Auftrag: Abschluss von Step 1. Genau diese drei Aufgaben, je ein Commit, auf einer neuen Branch
claude/step1-closing:

T1 – Letzte Code-Styles im Menürahmen entfernen (Plan Abschnitt 7, letzter Schritt)
  In Scripts/MenuCreatorModule.cs, createMenu():
  - Entfernen: Find("Panel_Menu") inkl. Farbzeile sowie die drei Zeilen, die beim Titel
    font, fontSize und color setzen. Diese Werte setzen jetzt ThemedGraphic/ThemedText auf dem
    MenuCanvas-Prefab (dort vorhanden).
  - Behalten: menuTitle.text = menu.caption, closeButton-Listener, alles andere.
  - Der Find-Fallback für Panel/Text/Button (ohne MenuCanvasView) bleibt unverändert.

T2 – Datei-Köpfe
  Alle neuen Dateien aus Step 1 (Scripts/Contract, Scripts/Theme, Scripts/Views, Scripts/Builder)
  bekommen den Lizenzkopf des Projekts, wörtlich übernommen aus einer bestehenden Datei
  (z. B. Scripts/MenuCreatorModule.cs), plus //! @file, @brief (ein Satz), @author <AUTOR>, @version 0,
  @date 04.12.2026. Am Code selbst nichts ändern. Das gilt auch für die Vertragsdateien:
  nur der Kopf kommt dazu.

T3 – Testmenü für den Katalog: neues Script Scripts/Debug/MenuCatalogPreviewModule.cs
  Zweck: Im Play-Mode schließt ein Klick auf einen Toolbar-Button die aktuellen Menüs und zeigt
  ein dynamisch erzeugtes Menü, das jeden Eintrag des MenuPrefabCatalog einmal enthält.
  Vorgaben:
  - class MenuCatalogPreviewModule : UIManagerModule (wird wie alle Module automatisch gefunden).
  - Nur im Editor und in Development Builds: im Konstruktor
    load = Application.isEditor || Debug.isDebugBuild; (Feld Module.load existiert, siehe
    Core/Interfaces/ModuleInterface.cs).
  - In Start(): new MenuButton("UI-Test", ShowPreview) (keine Rollen, also für alle sichtbar),
    manager.addButton(...). In Dispose() wieder manager.removeButton(...).
  - ShowPreview(): manager.hideMenu(); danach ein neues MenuTree bauen (caption "Catalog Preview",
    scrollable = true) und mit manager.showMenu(tree) anzeigen. NICHT manager.addMenu
    (das Testmenü soll nicht im Menü-Selector erscheinen).
  - Katalog genauso laden wie MenuCreatorModule (Resources.Load<MenuPrefabCatalog>(
    "MenuCreator/DefaultMenuPrefabCatalog")). Fehlt er: Menü mit einem TEXT "Kein Katalog gefunden".
  - Aufbau: Root VSPLIT. Abschnitt 1 "Im Katalog": für jeden Eintrag in Catalog.Entries
    (Reihenfolge des Katalogs) eine TEXTSECTION mit key.ToString() und darunter das Element
    selbst, bei Parametern in einem HSPLIT [TEXT "Label", Element].
    Abschnitt 2 "Nicht im Katalog (Legacy)": dasselbe für alle bekannten Keys, die im Katalog fehlen.
  - Beispieldaten pro Key in einer privaten Fabrikmethode. Ein Switch ist hier erlaubt, weil das
    eine Test-Hilfe ist und nicht der Renderer:
      TEXT/TEXTSECTION/TEXTBOX: kurzer Text (TEXTBOX mehrzeilig)
      IMAGE: MenuItem.IType.IMAGE mit DynamicImageGenerator.GenerateAbstractLandscape32x32()
      SPACE: Add(MenuItem.IType.SPACE)
      HSPLIT: Begin(HSPLIT, ONCLICK, () => Helpers.Log("HSPLIT clicked")) mit zwei TEXT, End()
      VSPLIT: Begin(VSPLIT) mit zwei TEXT, End()
      ACTION: ClassParameter<Action>(() => Helpers.Log("Button clicked"), "Button")
      BOOL: Parameter<bool>(true, "Bool"), INT: Parameter<int>(42, "Int"),
      FLOAT: Parameter<float>(1.5f, "Float"), VECTOR2/3/4, QUATERNION (identity),
      COLOR (Color.red), STRING: ClassParameter<string>("Text", "String"),
      LIST: ListParameter mit drei Parameter<int>(i, "Option i"),
      INT + RpcButton: new RPCParameter<int>(7, "RPC", null) mit setCall(v => Helpers.Log("RPC " + v)).
    Die Parameter bekommen keinen Parent. Signaturen vorher im Core nachlesen (Core/Parameters).
  - Für jeden Eintrag mit leerem Prefab oder unbekanntem Key: TEXT "<key>: kein Prefab / kein Beispiel".
    Nicht abstürzen.
  - Die Parameter werden bei jedem Klick neu erzeugt (keine statischen Felder).
  - Keine Änderung an anderen Dateien.

Abgabe wie in Docs/ui-step1-coder-prompt.md (Punkte 1–6). Bei T3 zusätzlich: welche Keys das Testmenü
als "bekannt" führt und wie man den Button im Play-Mode findet.
```
