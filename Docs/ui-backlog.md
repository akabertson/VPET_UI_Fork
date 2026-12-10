# UI-Umbau: Backlog

Gesammelte Punkte, die bewusst **nicht** im laufenden Schritt erledigt werden. Jede Änderung an dieser Datei wird unten im Changelog mit Datum festgehalten.

**Status:** offen · geplant (Schritt angegeben) · erledigt · verworfen
**Code-Repo:** `akabertson/TRACER_UI_Fork`. Pfade relativ zu `Modules/UIManagerModules/MenuCreatorModule/`.

| ID | Thema | Beschreibung | Herkunft | Status |
|---|---|---|---|---|
| B-01 | Farbwähler als Popup | Runder Farbwähler mit Farbfeld als Popup (Szenario 5). Seit `696e740` gibt es `ColorInputView` (Farbring + Feld) **direkt im Menü**. Offen ist nur noch das Popup, das einen Popup-Host braucht (Szenario 4). | Step-1-Abschluss | teilweise erledigt |
| B-02 | Zahlen-Eingabe kulturabhängig | `float.Parse` ohne `CultureInfo` in Legacy, `NumberInputView` und `VectorInputView`. Ob Komma oder Punkt als Dezimaltrenner gilt, hängt von der Systemsprache ab. | Plan Step 1, Abschnitt 8 | offen |
| B-03 | COLOR-Clamp 0–255 | Die COLOR-Felder werden auf 0–255 begrenzt, Unity-Farben liegen bei 0–1. Wahrscheinlich ein Fehler. Betrifft nur noch den Legacy-Weg, denn COLOR läuft jetzt über `ColorInputView`. | Plan Step 1, Abschnitt 8 | offen |
| B-04 | RPC-Erkennung | Erkannt wird nur `typeof(RPCParameter<int>)`, die Unterklasse `RPCParameter` nicht (`MenuElementPrefabKey.FromItem`). | Plan Step 1, Abschnitt 8 | offen |
| B-05 | Validator meldet optionale Referenzen | `MenuPrefabCatalogValidator` meldet auch absichtlich leere Felder (z. B. `VectorInputView.m_fieldContainer`, `RpcButtonView.m_icon`). Vorschlag: ein Attribut für optionale Referenzen, das der Validator überspringt. | Step-1-Abschluss | offen |
| B-06 | Prefab-Benennung | Neue Prefabs heißen `MenuPanel_(hSplit)`, `MenuPanel_(vSplit)`, `MenuButton Variant (RPC)`, der Plan nennt `MenuHSplit`, `MenuVSplit`. (`MenuVectorInputField` ist bereits umbenannt.) Vor Stufe 2, in der die Designerin eigene Prefabs anlegt, eine Namensregel festlegen. | Step-1-Abschluss | offen |
| B-07 | Scroll-Inhalt sauber lösen | Die vSplit-Variante hat einen `ContentSizeFitter`, damit Scroll-Menüs bis zum Ende scrollen. Nebenwirkungen: Start vertikal mittig, und der Fitter steckt auch in verschachtelten vSplits (Unity-Warnung bei Layout-Group im Parent). Ziel: ein fester Scroll-Content im Menü-Rahmen mit eigenem Fitter (oben verankert). vSplit wieder ohne Fitter. | Step-1-Abschluss | geplant (Step 2B) |
| B-08 | Legacy entfernen | `LegacyElementBuilder`, `forceLegacy` und alte Codepfade löschen. Der Katalog deckt seit `696e740` alle Keys ab, technisch wäre das also möglich. | Plan Step 1, Abschnitt 7 | geplant (nach der Deadline) |
| B-09 | Theme-Komponenten teilen | Die `Themed*`-Komponenten in eine gemeinsame Unity-UI-Assembly verschieben, sobald `MenuSelectorCreatorModule`, `UICreator2DModule` usw. sie nutzen sollen. **Nicht** in den Core. | Plan Step 1, Fallstricke | offen |
| B-10 | Doppelte Ressourcen-Namen | `Images/button_frame_BG.png` und `Images/button_network.png` gibt es mehrfach in `Resources`. Welche Datei geladen wird, ist zufällig. | Evaluation 1.4 | offen |
| B-11 | Legacy-Vergleich im Testmenü | `forceLegacy` zur Laufzeit im Katalog-Testmenü umschalten können, um alt und neu direkt nebeneinander zu vergleichen. | Step-1-Abschluss | offen |
| B-12 | Update-Bug im Legacy-Weg | Der alte Weg aktualisiert pro `ParameterObject` nur den ersten Parameter. Erledigt sich mit B-08. | Evaluation 1.4 | offen |
| B-13 | Manipulatoren und Undo/Redo in die Shell | `UICreator2DModule` (Manipulatoren) in den Detail-Inspektor (`Right`) umziehen. Undo/Redo dorthin oder als eigenes Floating-Fenster. | Plan Step 2, Abschnitt 1 | offen |
| B-14 | Floating weicht Nicht-Shell-Canvases nicht aus | Toolbar, 2D-UI, Dialoge und andere Modul-Canvases gehören nicht zur Shell. Floating-Fenster können sie überdecken. Erledigt sich, sobald diese in die Shell umziehen (B-13). | Plan Step 2, offene Frage 3 | offen |
| B-15 | Controller-Navigation über Bereiche | Mit mehreren gleichzeitig offenen Menüs prüfen, ob die Controller-Navigation (`ControllerModule`) zwischen den Bereichen funktioniert. | Plan Step 2 | offen |
| B-16 | Fitter aus dem Core | `CanvasScaleFitter` und `SafeAreaFitter` liegen in Step 2 in `Core/UnityHelper/UI/`. Zusammen mit B-09 in eine gemeinsame Unity-UI-Assembly verschieben. | Plan Step 2A | offen |
| B-17 | Timeline ohne `Find`/`GetChild` | `TimelineModule` sucht seine Prefab-Teile über Namen. Auf eine `TimelinePanelView` mit `[SerializeField]`-Referenzen umstellen. | Plan Step 2D | offen |

---

## Changelog

| Datum | Änderung |
|---|---|
| 2026-12-04 | Backlog angelegt mit B-01 bis B-12 (aus Evaluation, Plan Step 1 und Step-1-Abschlussdokument). |
| 2026-12-04 | B-13 bis B-17 aus dem Plan zu Step 2 ergänzt. B-07 dem Schritt 2B zugeordnet. |
| 2026-12-10 | Stand nach dem Step-1-Abschluss (`696e740`): B-01 teilweise erledigt (`ColorInputView`), B-03, B-06 und B-08 aktualisiert. |
