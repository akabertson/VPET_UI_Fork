# UI-Umbau Step 2: Layout-Shell und mehrere Menüs gleichzeitig

**Teil von:** Variante C. Hintergrund: `Docs/ui-architecture-evaluation.md`, Vorgänger: `Docs/ui-step1-plan.md`, offene Punkte: `Docs/ui-backlog.md`
**Code-Repo:** `akabertson/TRACER_UI_Fork`, Basis `master` (`696e740` oder neuer). Pfade relativ zum Repo-Root.
**Unity:** 6.3 LTS, C# 9. Packages u. a. uGUI (inkl. TextMeshPro), Input System, Burst, Splines. Die Unity-Version steht nicht im Repo.

---

## 1. Ziel und Leitplanken

**Ziel:**

- Alle Menüs laufen über **ein Shell-Prefab** mit festen **Bereichen**: `Main`, `Left`, `Right`, `Top`, `Bottom`, `Floating`.
- In jedem Bereich kann ein Menü offen sein, in `Floating` beliebig viele. Mehrere Bereiche sind gleichzeitig sichtbar.
- `Main` (das bisherige einzelne Menü) zieht direkt in die Shell.
- Die Timeline zieht in `Bottom`.
- Die Canvas-Skalierung hängt nicht mehr an Objektnamen.

**Leitplanken:**

1. **Code sagt *was* und *wohin*, das Prefab sagt *wie*.** Der Code legt fest, in welchem Bereich ein Menü erscheint (`MenuTree.region`). Größe, Lage, Einklappbarkeit und Schließbarkeit eines Bereichs stellt die Designerin im Shell-Prefab ein.
2. **Fallback:** Fehlt das Shell-Prefab, öffnet sich jedes Menü wie bisher einzeln über `MenuCanvas`, exklusiv. Fehlt ein Bereich in der Shell, landet das Menü in `Main`, und es gibt eine Warnung (einmal pro Bereich).
3. **Bestehende Menüs ändern sich nicht im Code.** Ihr Bereich ist standardmäßig `Main`.
4. **Kein `Find`/`GetChild` und keine Namensprüfungen in neuem Code.**
5. **Noch nicht in Step 2:** Toolbar (`MenuSelectorCreatorModule`), Manipulatoren und Undo/Redo (`UICreator2DModule`), Dialoge und weitere Modul-Canvases bleiben eigenständig. Floating-Fenster weichen nur Menüs der Shell aus, diesen Canvases nicht (Backlog B-14).

## 2. Stand vor 2.0 (Step-1-Abschluss, geprüft am 10.12.2026 auf `696e740`)

Alle Vorab-Punkte sind erledigt [Code]. Vor 2.0 ist nichts mehr zu tun.

| # | Punkt | Stand |
|---|---|---|
| V1 | Katalog-Pfad | erledigt: `MenuCreatorModule/Resources/MenuCreator/DefaultMenuPrefabCatalog.asset`, passt zum Ladepfad im Code. |
| V2 | COLOR | erledigt: neuer `ColorInputView` (Farbring + Feld, Shader `TRACER/UI/ColorPicker`) auf `MenuColorPicker`. |
| V3 | ACTION, LIST, RPC | erledigt: ACTION → `MenuButton`, LIST → `MenuDropdown`, INT/`RpcButton` → `MenuButton Variant (RPC)`. Damit deckt der Katalog **alle** Keys ab. |
| V4 | Step-1-Abschluss T1–T3 | erledigt, **T1 eingeschlossen** (Style-Zeilen und `Panel_Menu` entfernt). Dazu: Testmenü mit Umschalt-Button und Hervorhebung, `VectorInputView` prüft sein Feld-Prefab, `MenuNumberInputField_(VectorField)` ist durch `MenuVectorInputField` ersetzt. |

**Folgen für Step 2:**

- In `MenuCreatorModule.createMenu` gibt es **nur noch** den `Find`-Fallback ohne `MenuCanvasView`. 2B entfernt ihn.
- `MenuPanel_(vSplit)` hat weiterhin den `ContentSizeFitter` (Vertical: MinSize). 2B entfernt ihn wie geplant (B-07).
- `MenuCatalogPreviewModule` erkennt sein Schließen über `menuSelected` (ein anderes Menü ersetzt es) und `menuDeselected`. **Mit mehreren gleichzeitig offenen Menüs stimmt das nicht mehr:** Öffnet sich z. B. die Timeline in `Bottom`, hält das Testmenü sich für geschlossen, obwohl es in `Main` offen bleibt. 2B stellt es deshalb auf `menuClosed` um (siehe 2B).

---

## 3. Ablauf und Abhängigkeiten

```
                 ┌──────────────────────────────────────┐
                 │ 2.0 Vertrag  (Core-API + 3 Shell-Typen) │  ← einmal auf master, mit .meta, VOR dem Verzweigen
                 └───────────────────┬──────────────────┘
      ┌──────────────────┬───────────┴───────┬──────────────────┐
      ▼                  ▼                   ▼                  ▼
 ┌──────────┐   ┌─────────────────┐   ┌──────────────┐   ┌──────────────┐
 │ 2A       │   │ 2B              │   │ 2C           │   │ 2D           │
 │ Canvas-  │   │ Menü-Hosting    │   │ Floating-    │   │ Timeline     │
 │ Skalier. │   │ (Shell, Main,   │   │ Fenster      │   │ → Bottom     │
 │          │   │  Bereiche)      │   │              │   │              │
 └──────────┘   └─────────────────┘   └──────────────┘   └──────────────┘
```

- **Code:** 2A, 2B, 2C und 2D kompilieren **jeweils allein**. Sie brauchen nur den Bestand und den Vertrag aus 2.0, nichts voneinander.
- **Wirkung:**
  - 2A, 2B und 2C können in beliebiger Reihenfolge gemergt werden.
  - **2D erst nach 2B mergen.** Die Timeline braucht für ihren eigenen Inhalt (`buildCustomContent`) den neuen Hosting-Code aus 2B. Ohne ihn öffnet sie ein leeres Menü.
  - 2C wirkt erst, wenn 2B die Shell instanziiert. Vorher ist es inaktiv.
- **Prefabs:** 2B legt `MenuFrame` und `MenuShellCanvas` an. 2A und 2C ergänzen dort Komponenten. Die Unity-Arbeit daher in der Reihenfolge **2B → 2A → 2C** erledigen, der Code kann parallel entstehen.
- **Text-Konflikte:** `UIManager.cs` wird in 2.0 und 2A geändert, an verschiedenen Stellen. `MenuCreatorModule.cs` und `MenuCatalogPreviewModule.cs` ändert nur 2B.

---

## 4. Schritt 2.0: Vertrag (eingefroren)

### 4.1 Core-Änderungen, exakt

Das ist die **einzige** Stelle von Step 2, an der der Core inhaltlich wächst. 2A entfernt danach nur noch die alte Schleife in `updateCanvasScales`.

| Datei | Art | Änderung |
|---|---|---|
| `Core/Menus/MenuRegion.cs` | **neu** | `public enum MenuRegion { Main, Left, Right, Top, Bottom, Floating }` (reines C#) |
| `Core/Menus/MenuTree.cs` | +3 Felder | `region`, `key`, `buildCustomContent` (Code unten) |
| `Core/Managers/UIManager/UIManager.cs` | +4 Events | `menuHideRequested`, `menuClosed`, `windowPositionsResetRequested`, `uiScaleFactorChanged` |
| ″ | +3 Methoden | `hideMenu(MenuTree)`, `reportMenuClosed(MenuTree)`, `resetWindowPositions()` |
| ″ | +1 Property | `uiScaleFactor` (dieselbe Formel wie bisher in `updateCanvasScales`) |
| ″ | geändert | `updateCanvasScales`: löst am Ende zusätzlich `uiScaleFactorChanged` aus. Die alte Schleife bleibt **bis 2A** unverändert. |
| ″ | geändert | `CreateSettingsMenu`: Button „Reset window positions“ neben „About“ |

**Unverändert bleiben** `showMenu(MenuTree)`, `hideMenu()` (schließt weiterhin das Menü in `Main`), `menuSelected` und `menuDeselected`. Bestehende Module und der Menü-Selector funktionieren also weiter.

`Core/Menus/MenuRegion.cs`

```csharp
namespace tracer
{
    //!
    //! Screen region a menu is shown in. Main is the exclusive main menu (the former single menu).
    //! Floating may hold several menus at once, all other regions exactly one.
    //!
    public enum MenuRegion
    {
        Main, Left, Right, Top, Bottom, Floating
    }
}
```

`Core/Menus/MenuTree.cs`: in `class MenuTree` nach `scrollable` einfügen

```csharp
        //!
        //! Region in which the menu is shown. Default Main = behaviour as before.
        //!
        public MenuRegion region = MenuRegion.Main;
        //!
        //! Stable, unique key of the menu (e.g. "timeline"), used to persist window positions.
        //! Empty = the caption is used as key.
        //!
        public string key = "";
        //!
        //! Optional builder for custom content instead of the Items. The parameter is the
        //! engine specific parent of the content (Unity: UnityEngine.Transform).
        //! Null = the Items are built as usual.
        //!
        public Action<object> buildCustomContent = null;
```

`Core/Managers/UIManager/UIManager.cs`: Ergänzungen

```csharp
        //!
        //! Event emitted when a specific menu shall be hidden, in whatever region it is shown.
        //!
        public event EventHandler<MenuTree> menuHideRequested;
        //!
        //! Event emitted after a menu has been closed (close button, replaced, hideMenu, off-screen, ...).
        //!
        public event EventHandler<MenuTree> menuClosed;
        //!
        //! Event emitted when all saved window positions shall be reset.
        //!
        public event EventHandler<EventArgs> windowPositionsResetRequested;
        //!
        //! Event emitted when the ui scale factor changed (uiScale setting or orientation).
        //!
        public event EventHandler<float> uiScaleFactorChanged;

        //!
        //! The scale factor for canvases that follow the uiScale setting.
        //!
        public float uiScaleFactor
        {
            get
            {
                // 0.04f to have default uiScale at 1f, Max/Min to prevent invalid UI
                float physicalDeviceScale = Mathf.Sqrt(Screen.width * Screen.width + Screen.height * Screen.height) / Screen.dpi / 12f;
                return Screen.dpi * 0.04f * Mathf.Min(Mathf.Max(settings.uiScale.value, 0.4f), 3f) * physicalDeviceScale;
            }
        }

        //!
        //! Hides the given menu, in whatever region it is shown.
        //!
        public void hideMenu(MenuTree menu)
        {
            if (menu != null)
                menuHideRequested?.Invoke(this, menu);
        }

        //!
        //! Called by the menu creator after a menu has been closed.
        //!
        public void reportMenuClosed(MenuTree menu)
        {
            menuClosed?.Invoke(this, menu);
        }

        //!
        //! Resets all saved window positions (settings button).
        //!
        public void resetWindowPositions()
        {
            windowPositionsResetRequested?.Invoke(this, EventArgs.Empty);
        }
```

In `updateCanvasScales(object sender, float e)` als **letzte Zeile**:

```csharp
            uiScaleFactorChanged?.Invoke(this, uiScaleFactor);
```

In `CreateSettingsMenu()` den About-Block ersetzen durch:

```csharp
            ClassParameter<Action> aboutButton = new ClassParameter<Action>(showAboutMenu, "About");
            ClassParameter<Action> resetWindowPositionsButton = new ClassParameter<Action>(resetWindowPositions, "Reset window positions");
            settingsMenu.Begin(MenuItem.IType.HSPLIT)
                .Add(aboutButton)
                .Add(resetWindowPositionsButton);
            settingsMenu.End();
```

### 4.2 Shell-Typen (neu, `Modules/UIManagerModules/MenuCreatorModule/Scripts/Shell/`)

`MenuFrameEventArgs.cs`

```csharp
using System;
using UnityEngine;

namespace tracer
{
    //!
    //! Payload of the frame events of a MenuRegionView.
    //!
    public sealed class MenuFrameEventArgs : EventArgs
    {
        public RectTransform Frame { get; }
        //! Effective menu key (MenuTree.key, or the caption if the key is empty).
        public string Key { get; }

        public MenuFrameEventArgs(RectTransform frame, string key)
        {
            Frame = frame;
            Key = key;
        }
    }
}
```

`MenuShellView.cs`

```csharp
using System.Collections.Generic;
using UnityEngine;

namespace tracer
{
    //!
    //! Sits on the root of the MenuShellCanvas prefab. Knows the safe frame and all regions.
    //!
    public class MenuShellView : MonoBehaviour
    {
        [SerializeField] private RectTransform m_safeFrame;
        [SerializeField] private List<MenuRegionView> m_regions = new List<MenuRegionView>();

        public RectTransform SafeFrame => m_safeFrame;
        public IReadOnlyList<MenuRegionView> Regions => m_regions;

        public bool TryGetRegion(MenuRegion region, out MenuRegionView view)
        {
            foreach (MenuRegionView r in m_regions)
            {
                if (r != null && r.Region == region)
                {
                    view = r;
                    return true;
                }
            }
            view = null;
            return false;
        }
    }
}
```

`MenuRegionView.cs`

```csharp
using System;
using UnityEngine;

namespace tracer
{
    //!
    //! Sits on every region of the MenuShellCanvas prefab. Holds the designer settings of the
    //! region, parents menu frames and reports what happened. Opening and closing menus is done
    //! by the MenuCreatorModule, not by this view.
    //!
    public class MenuRegionView : MonoBehaviour
    {
        [SerializeField] private MenuRegion m_region = MenuRegion.Main;
        [SerializeField] private RectTransform m_contentRoot;     // menu frames are placed here
        [SerializeField] private GameObject m_framePrefab;        // optional, null = default frame of the module
        [SerializeField] private bool m_allowMultiple = false;    // true only for Floating
        [SerializeField] private bool m_closable = true;          // false = close button of the frame is hidden
        [SerializeField] private bool m_collapsible = false;
        [SerializeField] private bool m_startCollapsed = false;
        [SerializeField] private GameObject m_collapsedContent;   // optional, shown while collapsed (e.g. a tab)

        public event EventHandler<MenuFrameEventArgs> frameAdded;
        public event EventHandler<MenuFrameEventArgs> frameRemoved;
        //! Somebody (e.g. the floating arranger) wants this frame closed. The MenuCreatorModule closes it.
        public event EventHandler<MenuFrameEventArgs> frameCloseRequested;
        public event EventHandler<bool> collapsedChanged;

        public MenuRegion Region => m_region;
        public RectTransform ContentRoot => m_contentRoot != null ? m_contentRoot : (RectTransform)transform;
        public GameObject FramePrefab => m_framePrefab;
        public bool AllowMultiple => m_allowMultiple;
        public bool Closable => m_closable;
        public bool Collapsible => m_collapsible;
        public bool IsCollapsed { get; private set; }

        private void Awake()
        {
            if (m_collapsible && m_startCollapsed)
                SetCollapsed(true);
            else if (m_collapsedContent != null)
                m_collapsedContent.SetActive(false);
        }

        public void AddFrame(RectTransform frame, string key)
        {
            frame.SetParent(ContentRoot, false);
            frameAdded?.Invoke(this, new MenuFrameEventArgs(frame, key));
        }

        public void RemoveFrame(RectTransform frame, string key)
        {
            frameRemoved?.Invoke(this, new MenuFrameEventArgs(frame, key));
        }

        public void RequestClose(RectTransform frame, string key)
        {
            frameCloseRequested?.Invoke(this, new MenuFrameEventArgs(frame, key));
        }

        public void SetCollapsed(bool collapsed)
        {
            if (collapsed && !m_collapsible)
                return;
            if (IsCollapsed == collapsed)
                return;

            IsCollapsed = collapsed;
            ContentRoot.gameObject.SetActive(!collapsed);
            if (m_collapsedContent != null)
                m_collapsedContent.SetActive(collapsed);
            collapsedChanged?.Invoke(this, collapsed);
        }

        //! For UnityEvents (e.g. Button.onClick) in the prefab.
        public void ToggleCollapsed() { SetCollapsed(!IsCollapsed); }
        public void Collapse() { SetCollapsed(true); }
        public void Expand() { SetCollapsed(false); }
    }
}
```

**Fertig, wenn:** Alle Dateien mit `.meta` liegen auf `master`, Unity kompiliert, und das Verhalten ist unverändert. Ausnahme ist der neue Button „Reset window positions“, der in den Settings erscheint und noch nichts bewirkt.

---

## 5. Die vier Unterschritte

### 2A: Canvas-Skalierung ohne Namensprüfung

**Ziel:** Ein Canvas sagt **selbst per Komponente**, ob er der Einstellung `uiScale` folgt. Ein RectTransform sagt selbst, ob er sich an die Safe Area anpasst. Damit fallen die Prüfungen auf `"MenuCanvas"` im Namen und auf `"CanvasSafeFrame"` als erstes Kind weg.

**Neue Scripte (`Core/UnityHelper/UI/`).** Sie liegen im Core, weil alle Modul-Assemblies den Core referenzieren. `UIManager` macht die Skalierung heute auch schon dort. Langfristig gehören sie in eine gemeinsame Unity-UI-Assembly (Backlog B-09).

| Script | Aufgabe |
|---|---|
| `CanvasScaleFitter.cs` | `[RequireComponent(typeof(CanvasScaler))]`, Feld `m_applyUiScale` (Standard an). Bei `OnEnable` setzt es `scaleFactor = uiManager.uiScaleFactor` und abonniert `uiScaleFactorChanged`, bei `OnDisable` meldet es sich ab. Wirkt nur bei `ScaleMode.ConstantPixelSize`, sonst gibt es einmal eine Warnung. Den `UIManager` findet es über den Core (vorhandenes Muster: `FindAnyObjectByType<Core>()`, statisch gecacht). Ist er bei `OnEnable` noch nicht verfügbar, versucht es das in `Start` erneut. |
| `SafeAreaFitter.cs` | Auf einem RectTransform. Setzt die **Anker** aus `Screen.safeArea`, normiert auf die Bildschirmgröße, die Offsets auf 0, und ist damit unabhängig vom `scaleFactor`. Felder für die Ränder links, rechts, oben und unten: **Standard links und rechts an, oben und unten aus**, wie heute. Wird bei `OnEnable`, bei `core.orientationChangedEvent` und bei `uiScaleFactorChanged` neu angewendet. |

**Core-Änderung:** In `UIManager.updateCanvasScales` die `foreach`-Schleife über `FindObjectsOfType<CanvasScaler>` **komplett entfernen**. Übrig bleibt nur `uiScaleFactorChanged?.Invoke(this, uiScaleFactor);`. Die Abos in `Start` und `Cleanup` bleiben.

**Unity-Arbeit (Mensch)**, damit sich nichts ändert:

| Prefab (ConstantPixelSize = heute skaliert) | `CanvasScaleFitter` | `SafeAreaFitter` auf |
|---|---|---|
| `MenuSelectorCreatorModule/…/MenuSelectorCanvas` | ja | Kind `CanvasSafeFrame` |
| `UICreator2DModule/…/PRE_Canvas_2DUI` | ja | Kind `CanvasSafeFrame` |
| `UICreator3DPointOnFloor/…/TransparentCanvas` | ja | – |
| `CameraSelectionModule/…/SafeFrame` | ja | – |
| `ControllerModule/…/ControllerCanvas` | ja | – |
| `MenuShellCanvas` (aus 2B) | **Entscheidung im Prefab**, siehe offene Frage 1 | Kind `SafeFrame` |

Canvases mit `ScaleWithScreenSize` (u. a. `MenuCanvas`, `DialogCanvas`, `TimeLineCanvas`, `AboutMenu`) waren von `scaleFactor` nie betroffen und brauchen nichts.

**Fertig, wenn:** Die Toolbar und das 2D-UI reagieren wie bisher auf die Einstellung `uiScale` und die Bildschirm-Orientierung. Auf dem Tablet stimmt die Safe Area im Hoch- und Querformat (links und rechts).

---

### 2B: Menü-Hosting (Shell, Main, Bereiche)

**Ziel:** `MenuCreatorModule` öffnet Menüs in ihrem Bereich. Mehrere Menüs gleichzeitig, `Main` in der Shell, Fallback ohne Shell.

**Neue Scripte (`Scripts/Shell/`)**

| Script | Aufgabe |
|---|---|
| `MenuInstance.cs` | Ein offenes Menü: `MenuTree`, Rahmen (`RectTransform` + `MenuCanvasView`), eigenes `DynamicParameterObject`, **eigener `MenuElementBuilder`**. Der Builder hält Zustand pro Menü und darf deshalb nicht geteilt werden. `Close()` räumt alles auf: Builder leeren, `core.removeParameterObject`, Rahmen zerstören. |
| `MenuRegionController.cs` | Pro Bereich: `Open(tree)`, `Close(tree)`, `CloseAll()`, `IsOpen(tree)`. Exklusiv, außer wenn `AllowMultiple` gesetzt ist. Hört auf `frameCloseRequested` des Bereichs. Ruft beim Schließen `regionView.RemoveFrame(...)` und `manager.reportMenuClosed(tree)` auf. |

**Änderungen an Bestehendem**

| Datei | Änderung |
|---|---|
| `MenuCreatorModule.cs` | **`Init`:** Katalog wie bisher laden. `Prefabs/MenuShellCanvas` laden und **einmal** instanziieren, dazu je `MenuRegionView` einen `MenuRegionController` anlegen. `Prefabs/MenuFrame` ist der Standard-Rahmen. **Ohne Shell:** genau ein Controller im Legacy-Modus. Er instanziiert pro Menü `Prefabs/MenuCanvas` als Wurzelobjekt mit `sortingOrder` 15 und funktioniert exklusiv wie heute. `MenuCanvas` hat ebenfalls `MenuCanvasView`, deshalb gilt für beide derselbe Codepfad. |
| ″ | **Events:** `menuSelected(tree)` öffnet im Bereich `tree.region` (fehlt der Bereich: `Main` + Warnung). Die bisherige Umschalt-Logik bleibt: Ist der Baum schon offen, wird er geschlossen. `menuSelected(null)` und `menuDeselected` schließen das Menü in `Main`. `menuHideRequested(tree)` schließt den Baum, wo immer er offen ist. |
| ″ | **Rahmen aufbauen:** Rahmen = `regionView.FramePrefab` oder der Standard-Rahmen. Titel = `caption`. Schließen-Button nur aktiv, wenn `Closable`. Inhalt: Ist `buildCustomContent` gesetzt, wird es mit `ContentRoot.transform` aufgerufen, sonst baut der eigene `MenuElementBuilder` die `Items`. Effektiver Key = `key`, sonst `caption`. Danach `regionView.AddFrame(frame, key)`, `tree.visible = true`. |
| ″ | **Scroll:** `MenuFrame` hat einen **festen Scroll-Inhalt**. Bei `scrollable` bleibt Scrollen an, sonst wird `scrollRect.vertical = false` gesetzt und die Scrollbar ausgeblendet (nicht zerstört). Der `ContentRoot` des `MenuCanvasView` zeigt auf diesen Inhalt. Die alte Zuweisung `rect.content = erstes Item` entfällt im Shell-Modus. |
| ″ | **Entfernt:** der `Find`-Fallback ohne `MenuCanvasView` (die Style-Zeilen sind seit dem Step-1-Abschluss schon weg). Ohne vollständigen `MenuCanvasView` am Rahmen gibt es eine Warnung, und das Menü öffnet nicht. |
| `Scripts/Debug/MenuCatalogPreviewModule.cs` | Schließ-Erkennung umstellen: `menuSelected` und `menuDeselected` **nicht mehr** abonnieren, stattdessen `manager.menuClosed` und nur reagieren, wenn `menu == m_previewMenu`. `TogglePreview`: zum Schließen `manager.hideMenu(m_previewMenu)`. Zum Öffnen bleibt `manager.hideMenu()` (schließt `Main`), dann `showMenu`. Das Hilfsfeld `m_isOpening` fällt weg. Sonst nichts ändern. |

**Unity-Arbeit (Mensch)**

1. **`Prefabs/MenuFrame`** aus `MenuCanvas` ableiten, **ohne** Canvas, CanvasScaler und GraphicRaycaster. Titelzeile, Schließen-Button und ScrollRect bleiben. Dazu kommt ein **fester Scroll-Inhalt** `Viewport/Content` mit `VerticalLayoutGroup` und `ContentSizeFitter` (Vertical: Preferred), **Pivot oben**. Den `MenuCanvasView` neu verknüpfen (ContentRoot = Content). Die `Themed*`-Komponenten bleiben.
2. **`MenuPanel_(vSplit)`**: den `ContentSizeFitter` **entfernen**, denn den Scroll-Fall übernimmt jetzt `MenuFrame`. Das erledigt Backlog B-07.
3. **`Prefabs/MenuShellCanvas`:** Canvas (`sortingOrder` 15 **im Prefab**), CanvasScaler, GraphicRaycaster. Kind `SafeFrame` (nicht „CanvasSafeFrame“) mit den sechs Bereichen, jeder mit `MenuRegionView`. `MenuShellView` am Root, Referenzen setzen. Vorschlag für den Start: `Main` dort, wo heute `MenuCanvas` sitzt; `Left` und `Right` als Seitenleisten (einklappbar; `Left` mit `closable` aus); `Top` und `Bottom` als Leisten; `Floating` über den ganzen SafeFrame, **ohne** LayoutGroup.
4. Optional ein eigener Rahmen für `Bottom`, z. B. ohne Scrollbar, für die Timeline (`m_framePrefab`).

**Fertig, wenn:**

- Alle bestehenden Menüs öffnen in `Main` und sehen aus wie vorher, bis auf die gewollten Änderungen der Designerin.
- Zwei Menüs mit verschiedenen Bereichen sind gleichzeitig offen.
- `hideMenu()` schließt nur `Main`.
- Ohne `MenuShellCanvas` verhält sich alles wie in Step 1.
- Das Katalog-Testmenü funktioniert weiter. Öffnet sich parallel ein Menü in einem anderen Bereich, bleibt der Button hervorgehoben, solange das Testmenü offen ist.

---

### 2C: Floating-Fenster

**Ziel:** Fenster im Bereich `Floating` folgen diesen Regeln:

| # | Regel |
|---|---|
| R1 | Ein Fenster erscheint an seinem **gespeicherten Platz**, sonst an seinem **Prefab-Platz** (Position des Rahmens im Bereich `Floating`). |
| R2 | Ein neues Fenster **schiebt vorhandene Floating-Fenster zur Seite**, sodass sie sich nicht überdecken. |
| R3 | Ein Fenster kann **nicht über andere Menüs geschoben werden**, weder über angedockte Bereiche noch über andere Floating-Fenster. Beim Ziehen gleitet es an Hindernissen entlang. |
| R4 | Klappt ein angedockter Bereich aus oder öffnet sich dort ein Menü, und liegt ein Floating-Fenster dahinter, wird es beiseitegeschoben. |
| R5 | Liegt ein Fenster **beim Loslassen** ganz oder teilweise außerhalb des sichtbaren Bereichs (SafeFrame), **schließt es sich und löscht seinen gespeicherten Platz**. Während des Ziehens darf es über den Rand hinaus, sonst könnte man es nie hinausschieben. [Annahme, siehe offene Frage 2] |
| R6 | Der Button „Reset window positions“ in den Settings löscht alle gespeicherten Plätze. Offene Fenster bleiben dort, wo sie sind. |
| R7 | Schiebt das System ein Fenster weg (R2, R4), bleibt es **im sichtbaren Bereich**. Gibt es keinen freien Platz, ist Überlappung als letzter Ausweg erlaubt, mit Log-Eintrag. Ein Schieben durch das System schließt nie. [Annahme] |

**Neue Scripte (`Scripts/Shell/Floating/`)**

| Script | Aufgabe |
|---|---|
| `FloatingLayoutSolver.cs` | **Reine Logik, statisch, ohne MonoBehaviour.** Arbeitet auf `Rect`s in einem gemeinsamen Koordinatenraum: `PushOut(Rect moving, IReadOnlyList<Rect> obstacles, Rect bounds)` liefert die kleinste Verschiebung aus allen Hindernissen, innerhalb von `bounds`, mit begrenzten Iterationen. `ConstrainMove(Rect current, Vector2 delta, IReadOnlyList<Rect> obstacles)` liefert die erlaubte Bewegung (achsengetrennt gleiten). `IsFullyInside(Rect r, Rect bounds)`. |
| `FloatingWindowPositionStore.cs` | Speichert pro Key die Position, **normiert** auf den Bereich (0–1), damit sie Auflösungswechsel übersteht. Alles in **einem** PlayerPrefs-Eintrag `tracer.ui.floatingWindowPositions` als JSON (`JsonUtility` + Wrapper-Klasse). Methoden: `TryGet`, `Set`, `Remove`, `Clear`. |
| `FloatingMenuArranger.cs` | MonoBehaviour auf dem Bereich `Floating` (`[RequireComponent(typeof(MenuRegionView))]`), findet die `MenuShellView` im Parent. Hört auf `frameAdded` und `frameRemoved` (R1, R2), auf `collapsedChanged` und `frameAdded` aller angedockten Bereiche (R4) und auf `UIManager.windowPositionsResetRequested` (R6). Hindernisse sind die Rechtecke der angedockten Bereiche, deren ContentRoot aktiv ist und Rahmen enthält, oder deren `collapsedContent` sichtbar ist. Rechnet über die Welt-Ecken in den lokalen Raum des Floating-Bereichs um. R5: `region.RequestClose(frame, key)` und `store.Remove(key)`. |
| `MenuDragHandle.cs` | Auf dem Griff (z. B. Titelleiste) des Floating-Rahmens, mit Referenz auf den Rahmen. `IBeginDragHandler`, `IDragHandler`, `IEndDragHandler` (EventSystem). Bewegt **nicht selbst**, sondern fragt den `FloatingMenuArranger` im Parent: `TryMove(frame, delta)` beim Ziehen, `EndMove(frame)` beim Loslassen (R3, R5, speichern). Ohne Arranger bewegt er frei. Kamera-Navigation wird nicht ausgelöst, weil Drags über UI als `dragUIEvent` laufen (`UnityInputModule`). |

**Änderungen an Bestehendem:** keine Code-Änderungen.

**Unity-Arbeit (Mensch):**

- Prefab Variant `MenuFrameFloating` von `MenuFrame`, `MenuDragHandle` auf der Titelleiste. Im Bereich `Floating` als `m_framePrefab` eintragen.
- `FloatingMenuArranger` auf den Bereich `Floating` legen.

**Optional:** EditMode-Tests für `FloatingLayoutSolver`, falls das Unity Test Framework im Projekt ist.

**Fertig, wenn:** R1–R7 mit zwei bis drei Floating-Testmenüs im Play-Mode nachvollziehbar sind. Gespeicherte Plätze überstehen einen Neustart, und der Reset-Button löscht sie.

---

### 2D: Timeline in `Bottom`

**Ziel:** Die Timeline ist kein eigener Canvas mehr, sondern ein Menü mit eigenem Inhalt im Bereich `Bottom`.

**Änderungen an Bestehendem (`Modules/UIManagerModules/TimelineModule/Scripts/TimelineModule.cs`)**

| Stelle | Änderung |
|---|---|
| `Init` | Statt `Prefabs/TimelineCanvas` wird `Prefabs/TimelinePanel` geladen (neues Prefab, siehe unten). Feld `m_timelineMenu = new MenuTree { caption = "Timeline", region = MenuRegion.Bottom, key = "timeline", buildCustomContent = parent => createTimeline((Transform)parent) }`. **Nicht** `addMenu`, denn der Toolbar-Button existiert schon. Dazu `manager.menuClosed` abonnieren und in `Dispose` abmelden. |
| `toggleTimeLine` | Ist `m_timelineMenu.visible` gesetzt: `manager.hideMenu(m_timelineMenu)`, sonst `manager.showMenu(m_timelineMenu)`. Den Zustand `m_showTimeLine` nur noch über die Events setzen. |
| `createTimeline` | bekommt `Transform parent`, instanziiert `TimelinePanel` darunter. Der bisherige Code arbeitet auf dieser Instanz statt auf `canvas.transform.GetChild(0)`. Die Zeile mit `sortingOrder` fällt weg. `StartAnimGen()` wird wie bisher nach dem Erzeugen aufgerufen. |
| neu: Handler `menuClosed` | Ist es `m_timelineMenu`: die bisherige Aufräum-Logik aus `destroyTimeline` ausführen, **aber das Wurzelobjekt nicht zerstören**, das erledigt der Bereich. `m_showTimeLine = false`. |
| `destroyTimeline` | wird nur noch über den Handler aufgerufen und zerstört keine Canvas-Wurzel mehr. |

Die internen `Find`- und `GetChild`-Aufrufe der Timeline bleiben in Step 2 (Backlog B-17). Es ändert sich nur, wo die Timeline hängt.

**Unity-Arbeit (Mensch):** `Prefabs/TimelinePanel` aus dem ersten Kind von `TimeLineCanvas` erstellen, ohne Canvas. Mit vollständiger Größe im Bereich `Bottom` testen.

**Risiko:** Die Timeline rechnet mit Bildschirm- und Rect-Positionen (Klick, Drag, Keyframes). Im neuen Canvas können sich Maßstab und Lage ändern. **Ziehen, Klicken und das Setzen von Keyframes gezielt testen.** [Annahme]

**Fertig, wenn:**

- Die Timeline lässt sich über den Toolbar-Button öffnen und schließen. Sie sitzt in `Bottom`, und Abspielen, Keyframes und Ziehen funktionieren.
- Das Schließen über den Rahmen setzt den Toolbar-Zustand korrekt zurück.

---

## 6. Namensregel (Ergänzung zu Step 1)

| Suffix | Rolle |
|---|---|
| `…Controller` | verwaltet den **Lebenszyklus** (öffnen/schließen) zur Laufzeit, reine C#-Klasse |
| `…Instance` | **ein** laufendes Exemplar mit seinem Zustand |
| `…Fitter` | **passt** Größe oder Skalierung einer Unity-Komponente an (wie Unitys `ContentSizeFitter`) |
| `…Solver` | **reine Berechnung** ohne Unity-Objekte |
| `…Store` | **speichert** dauerhaft |
| `…Arranger` | **ordnet** mehrere Objekte zur Laufzeit an |
| `…Handle` | **Griff** für eine Benutzer-Interaktion |
| `…EventArgs` | Nutzlast eines Events |

`MenuCanvasView` wird für `MenuCanvas` (Fallback) **und** `MenuFrame` (Shell) wiederverwendet. So ist es entschieden.

## 7. Aufwand (grob, Annahme)

| Schritt | PT |
|---|---|
| 2.0 Vertrag | 0,5–1 |
| 2A Skalierung | 1,5–2 |
| 2B Hosting | 4–5 |
| 2C Floating | 3–4 |
| 2D Timeline | 1–1,5 |
| **Summe** | **10,5–13,5** |

Das ist mehr als die frühere Schätzung von 9–11 PT, wegen `Top`, der Floating-Regeln und der Timeline.

## 8. Offene Fragen

1. **Soll die Shell der Einstellung `uiScale` folgen?** Heute ignoriert `MenuCanvas` sie (ScaleWithScreenSize), Toolbar und 2D-UI folgen ihr. Mit `CanvasScaleFitter` ist das jetzt nur noch eine Prefab-Einstellung. Vorschlag: einheitlich mit `uiScale`, damit eine Einstellung alles skaliert. Das verändert aber die Menügrößen.
2. **R5:** Gilt „aus dem Screen geschoben → schließen“ nur für das Ziehen durch den User (so geplant), oder auch, wenn das System schiebt?
3. **Gesperrte Bereiche:** Soll ein Floating-Fenster auch der Toolbar, den Manipulatoren und Undo/Redo ausweichen, bevor diese in die Shell umziehen (Backlog B-14)?
