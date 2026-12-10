# UI-Umbau Step 1: Element-Prefabs mit Fallback auf den alten Switch

**Teil von:** Variante C, Stufe 1 (entspricht Variante A). Hintergrund: `Docs/ui-architecture-evaluation.md`
**Code-Basis:** TRACER, Commit `d2f8e16`. Alle Pfade sind relativ zum TRACER-Repo.
**Unity:** Unity 6.3 LTS. Packages u. a. uGUI (enthält in Unity 6 auch TextMeshPro), Input System, Burst, Splines. Details in Abschnitt 1a.

---

## 1. Ziel und Leitplanken

**Ziel:** Das Menü-UI wird nicht mehr von einem großen Switch erzeugt, sondern aus **Prefabs mit kleinen View-Scripten**. Farben und Schriften kommen **aus dem Prefab** und nicht mehr aus dem Code.

**Am Ende von Step 1 sieht alles exakt so aus wie vorher und funktioniert genauso.**

Leitplanken:

1. **Der alte Switch bleibt als Fallback.** Hat ein Element keinen Eintrag im Katalog, läuft der bisherige Code unverändert.
2. **Ein Schalter `forceLegacy`** im Katalog schaltet alles auf den alten Weg zurück. Er dient zum Vergleichen und als Notbremse vor der Deadline.
3. **Keine Änderungen im Core.** `MenuTree`, `MenuItem`, `UIManager`, `VPETUISettings` und alle Module, die Menüs bauen, bleiben unverändert.
4. **Views setzen nur Inhalt** (Text, Wert, Aktion, Icon) und **nie** Farbe, Schrift oder Layout. Das Aussehen machen ausschließlich die `Themed*`-Komponenten und das Prefab selbst.
5. **Kein `Find`/`GetChild` in neuem Code.** Prefab-Teile werden über Inspector-Referenzen innerhalb des Prefabs angesprochen.
6. **Bekannte Eigenheiten des alten Codes werden 1:1 übernommen** und nicht nebenbei „repariert“ (siehe Abschnitt 8). Ausnahme ist die Wert-Aktualisierung, die neue Views automatisch richtig machen.

### 1a. Umgebung und was daraus folgt

- **Unity 6.3 LTS** ist die Zielversion. Die Unity-Version und die Packages liegen **nicht** im Repository. Die Datei `VPET_Unity2/ProjectSettings/ProjectVersion.txt` im VPET-Fork ist veraltet (2022.3) und wird **ignoriert**.
- **Sprachstand:** C# 9 [Annahme: Unity 6 nutzt weiterhin C# 9 / .NET Standard 2.1]. Keine neueren Sprachfeatures (z. B. `required`, Primary Constructors für Klassen, Collection Expressions).
- **TextMeshPro** ist in Unity 6 Teil des uGUI-Packages. Der Namespace bleibt `TMPro`. [Annahme] Die bestehenden asmdef-Referenzen funktionieren heute bereits. Step 1 legt alle neuen Dateien in die bestehende `MenuCreatorModuleAssembly` und **ändert keine asmdef**.
- **Keine veralteten APIs in neuem Code:**
  - `TMP_Text.textWrappingMode` statt `enableWordWrapping`
  - `Object.FindObjectsByType` / `FindAnyObjectByType` statt `FindObjectsOfType` / `FindObjectOfType`

  Der alte Code im `LegacyElementBuilder` wird trotzdem **unverändert** verschoben. Er nutzt z. B. `enableWordWrapping` (TEXTSECTION). Mögliche Compiler-Warnungen dort sind bekannt und kein Grund für Änderungen in Step 1.
- **Input System:** Klicks auf UI laufen über das EventSystem (`IPointerClickHandler`, `Button.onClick`). Das gilt unabhängig davon, ob das alte oder das neue Input-Modul aktiv ist. Step 1 berührt den Input nicht.
- **Burst und Splines** spielen für Step 1 keine Rolle.
- **Package-Quellcode ist nicht im Repo.** Wer ohne Unity Code schreibt, kann die APIs von uGUI und TMP nicht nachlesen. Er nutzt daher nur gängige, stabile APIs (`Button`, `Toggle`, `TMP_InputField`, `TMP_Dropdown`, `ScrollRect`, `LayoutGroup`, `Graphic.color`, `Selectable.colors`) und markiert jede Stelle, an der er unsicher ist.

---

## 2. Namensregel: Suffix = Rolle

| Suffix / Präfix | Rolle | Liegt auf / ist |
|---|---|---|
| `…View` | bindet **Inhalt** eines `MenuItem` an ein Prefab | MonoBehaviour auf einem Prefab |
| `Themed…` | setzt **Aussehen** aus dem Theme (`DATA_VPET_Colors`) auf eine Unity-Komponente. Der Name sagt, welche (`ThemedText` → Text). | MonoBehaviour auf einem Prefab |
| `…Builder` | **erzeugt** GameObjects aus dem `MenuTree` | reine C#-Klasse |
| `…Catalog` | **Zuordnung** Element → Prefab | ScriptableObject-Asset |
| `…Key` | **Schlüssel** für den Katalog | Struct |
| `…Dependencies` | was ein View von außen **bekommt** | reine C#-Klasse |
| `…Validator` | **Prüfung** im Editor | Editor-Code |
| `…Token` | **benannter Theme-Wert** (Farbe, Schriftgröße) | Enum |

## 3. Ordnerstruktur

Alle Dateien liegen in der bestehenden Assembly `MenuCreatorModuleAssembly`, also ohne neues asmdef.

```
Modules/UIManagerModules/MenuCreatorModule/
├─ Scripts/
│  ├─ MenuCreatorModule.cs                 (bestehend, wird in 1C angepasst)
│  ├─ NumberInputFieldUpdate.cs            (bestehend, unverändert)
│  ├─ GenericMenuClickListener.cs          (bestehend, unverändert)
│  ├─ Contract/      ← Schritt 1.0 (eingefroren)
│  ├─ Theme/         ← Schritt 1A
│  ├─ Views/         ← Schritt 1B
│  └─ Builder/       ← Schritt 1C
└─ Resources/
   ├─ Prefabs/       (bestehende Prefabs + neue aus 1B)
   └─ MenuCreator/   ← Katalog-Asset aus 1C (Präfix-Ordner gegen Namenskollisionen in Resources)
```

---

## 4. Ablauf und Abhängigkeiten

```
            ┌───────────────────────────┐
            │ 1.0 Vertrag (3 Dateien)   │  ← einmal auf die Basis-Branch, VOR dem Verzweigen
            └─────────────┬─────────────┘
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
   ┌──────────┐    ┌──────────────┐  ┌───────────────┐
   │ 1A Theme │    │ 1B Views     │  │ 1C Builder    │   ← parallel, in beliebiger
   └────┬─────┘    └──────┬───────┘  └───────┬───────┘     Reihenfolge mergebar
        └─────────────────┼──────────────────┘
                          ▼
              Rollout: Katalog Element für Element befüllen
```

**Was „ohne Abhängigkeiten“ hier genau heißt:**

- **Code:** 1A, 1B und 1C kompilieren jeweils allein. Sie brauchen nur den Bestand und den Vertrag aus 1.0, aber nichts voneinander. Jeder Unterschritt allein lässt das Verhalten **unverändert**. 1A und 1B sind „inaktiv“, solange der Katalog leer ist. 1C mit leerem Katalog nimmt immer den alten Weg.
- **Warum 1.0 zuerst?** Unity erzeugt für jede neue `.cs`-Datei eine `.meta` mit zufälliger GUID. Legen zwei Branches dieselbe Datei an, entstehen zwei GUIDs und damit ein Merge-Konflikt. Deshalb wird der Vertrag **einmal** angelegt, mit `.meta`, und erst danach wird verzweigt.
- **Prefabs:** 1A und 1B bearbeiten teils **dieselben Prefab-Dateien** in Unity. Prefab-YAML lässt sich schlecht mergen. Die **Unity-Arbeit** von 1A und 1B daher **nacheinander** erledigen, durch eine Person oder abgesprochen. Der Code kann parallel entstehen.

---

## 5. Schritt 1.0: Vertrag (eingefroren)

Diese drei Dateien werden **wörtlich** übernommen. Sie sind die einzige Schnittstelle zwischen 1B und 1C. Ändern nur nach Rücksprache mit dem Architekten.

`Scripts/Contract/MenuElementView.cs`

```csharp
using UnityEngine;

namespace tracer
{
    //! Base class for all menu element views. A view only binds CONTENT
    //! (text, value, action, icon) of a MenuItem to its prefab. It never sets
    //! colors, fonts or layout values - that is the job of the Themed* components
    //! and the prefab itself.
    public abstract class MenuElementView : MonoBehaviour
    {
        //! Where child elements of this item are placed (containers only).
        public virtual Transform ChildRoot => transform;

        //! Called once right after instantiation.
        public abstract void Bind(MenuItem item, MenuViewDependencies dependencies);

        //! Views that subscribe to parameter events MUST unsubscribe here.
        //! Menus are destroyed and rebuilt every time they are opened.
        protected virtual void OnDestroy() { }
    }
}
```

`Scripts/Contract/MenuViewDependencies.cs`

```csharp
namespace tracer
{
    //! Everything a view may get from outside. Extended only via the architect.
    public sealed class MenuViewDependencies
    {
        public UIManager UiManager { get; }

        public MenuViewDependencies(UIManager uiManager)
        {
            UiManager = uiManager;
        }
    }
}
```

`Scripts/Contract/MenuCanvasView.cs`

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

namespace tracer
{
    //! Sits on the MenuCanvas prefab and replaces the lookups by name
    //! (Find("Panel"), FindDeepChild("Text"), FindDeepChild("Button")).
    public class MenuCanvasView : MonoBehaviour
    {
        [SerializeField] private GameObject m_contentRoot;   // formerly "Panel"
        [SerializeField] private ScrollRect m_scrollRect;    // on "Panel"
        [SerializeField] private TMP_Text   m_title;         // formerly FindDeepChild("Text")
        [SerializeField] private Button     m_closeButton;   // formerly FindDeepChild("Button")

        public GameObject ContentRoot => m_contentRoot;
        public ScrollRect ScrollRect  => m_scrollRect;
        public TMP_Text   Title       => m_title;
        public Button     CloseButton => m_closeButton;
    }
}
```

**Fertig, wenn:** Die drei Dateien sind mit ihren `.meta`-Dateien auf der Basis-Branch, das Projekt kompiliert in Unity, und das Verhalten ist unverändert.

---

## 6. Die drei Unterschritte

### 1A: Theme ins Prefab

**Ziel:** Jede Farbe und Schrift, die der alte Code setzt, kann auch eine Komponente **am Prefab** setzen, mit **denselben Werten** aus `DATA_VPET_Colors`. Die Designerin sieht und ändert das Aussehen im Prefab.

**Neue Scripte (`Scripts/Theme/`)**

| Script | Aufgabe |
|---|---|
| `ThemeColorToken.cs` | Enum mit einem Wert je Feld in `Colors` (`FontColor`, `MenuTitleBG`, `ButtonBG`, `DropDown_TextfieldBG`, `ElementSelection_Highlight`, …) |
| `ThemeFontSizeToken.cs` | Enum `Default`, `Small`, `Title`. `Title` = `defaultFontSize + 1`, wie heute beim Menütitel. |
| `ThemedComponent.cs` | Abstrakte Basis: lädt `DATA_VPET_Colors` einmal (statisch, per `Resources.Load`) und wendet das Theme in `OnEnable` an. Kontextmenü **„Apply Theme“** für die Vorschau im Editor. **Keine** automatische Änderung von Assets beim bloßen Öffnen eines Prefabs. |
| `ThemedGraphic.cs` | setzt die Farbe eines `Graphic` (Image, RawImage …) |
| `ThemedText.cs` | setzt bei `TMP_Text` Font, Größe (Token) und optional Farbe und Stil. Farbe ist optional, weil der alte Code z. B. bei TEXTBOX keine Farbe setzt. |
| `ThemedSelectable.cs` | setzt im `ColorBlock` eines `Selectable` (Button, Toggle, Dropdown, InputField) **nur die Zustände, die man anhakt**, jeweils mit Token |
| `ThemedInputField.cs` | setzt `selectionColor` eines `TMP_InputField` |

Eine eigene `ThemedDropdown` ist nicht nötig. Das Dropdown wird aus `ThemedText` (Caption/Item), `ThemedSelectable` und `ThemedGraphic` auf den Kind-Images zusammengesetzt.

**Änderungen an Bestehendem:** keine Code-Änderungen.

**Unity-Arbeit (Mensch):** Komponenten auf die Prefabs legen, **exakt** nach dieser Tabelle. Sie ist aus `MenuCreatorModule.cs` abgeleitet.

| Prefab | Objekt | Komponente und Werte |
|---|---|---|
| `MenuCanvas` | `Panel_Menu` (Image) | `ThemedGraphic`: `MenuTitleBG` |
| | Titel `Text` (TMP) | `ThemedText`: Font default, Größe `Title`, Farbe `FontColor` |
| `MenuButton` (ACTION) | Button-Image | `ThemedGraphic`: `ButtonBG` |
| | Button | `ThemedSelectable`: pressed = `ElementSelection_Highlight` |
| | Text (TMP) | `ThemedText`: default, `FontColor` |
| `MenuButtonList` (RPC-INT) | Button | `ThemedSelectable`: pressed = `ElementSelection_Highlight` (der alte Code setzt hier **keine** Image-Farbe) |
| | Text (TMP) | `ThemedText`: default, `FontColor` |
| `MenuToggle` | Toggle | `ThemedSelectable`: normal, highlighted, pressed, selected, disabled = `DropDown_TextfieldBG` |
| `MenuText` (TEXT) | Root (TMP) | `ThemedText`: default, `FontColor`, Stil Normal |
| `MenuTextSection` (siehe 1B) | Root (TMP) | `ThemedText`: default, `ElementSelection_Highlight`, Stil Bold |
| `MenuTextBox` | Text (TMP) | `ThemedText`: Größe `Small`, **ohne** Farbe, Stil Normal |
| `MenuNumberInputField` | Root-Image | `ThemedGraphic`: `DropDown_TextfieldBG` |
| | Text (TMP) | `ThemedText`: default, `FontColor` |
| `MenuInputField` | Root-Image | `ThemedGraphic`: `DropDown_TextfieldBG` |
| | Text (TMP) | `ThemedText`: default, `FontColor` |
| | Input Field | `ThemedInputField`: `ElementSelection_Highlight` |
| `MenuDropdown` | Root-Image **und alle Kind-Images, auch inaktive (Template)** | `ThemedGraphic`: `DropDown_TextfieldBG` |
| | Caption- und Item-Text | `ThemedText`: default, `FontColor` |
| | Dropdown | `ThemedSelectable`: pressed = `ElementSelection_Highlight` |
| `MenuPanel`, `MenuImg` | – | nichts (der alte Code setzt hier kein Aussehen) |

Neue Prefabs aus 1B bekommen ihre `Themed*`-Komponenten, sobald beide Schritte gemergt sind. Wer zuletzt kommt, zieht nach.

**Fertig, wenn:**

- Das Projekt kompiliert.
- Im Prefab-Modus zeigt „Apply Theme“ die richtigen Farben.
- Im Play-Mode sieht alles unverändert aus. Das ist erwartet: Solange der alte Weg läuft, setzt er dieselben Werte noch einmal.

---

### 1B: Element-Views

**Ziel:** Für jeden Fall des alten Switches gibt es ein View-Script, das **genau denselben Inhalt** bindet wie der alte Code, nur ohne Aussehen.

**Neue Scripte (`Scripts/Views/`)**, alle erben von `MenuElementView`:

| Script | Für | Prefab | Bind macht (wie der alte Code) |
|---|---|---|---|
| `TextView.cs` | TEXT, TEXTSECTION | `MenuText`, `MenuTextSection` | Text = `ClassParameter<string>.value`, Update bei `hasChanged` |
| `TextBoxView.cs` | TEXTBOX | `MenuTextBox` | wie `TextView` (der Text liegt im Kind-Objekt, über Referenz) |
| `ImageView.cs` | IMAGE | `MenuImg` | Ist `iconData` gesetzt: Textur laden, Sprite erzeugen, `sizeDelta` quadratisch nach Höhe |
| `SpacerView.cs` | SPACE | `MenuPanel` | nichts (macht das Prefab katalogfähig) |
| `SplitView.cs` | HSPLIT, VSPLIT | **neu:** `MenuHSplit`, `MenuVSplit` | Ist die Aktion `ONCLICK`: `GenericMenuClickListener` mit `genericMenuAction` anhängen. **Keine** Layout-Logik. |
| `ButtonView.cs` | PARAMETER / ACTION | `MenuButton` | Label = `Parameter.name`; Klick → Aktion ausführen, dann `InvokeHasChanged()` |
| `ToggleView.cs` | PARAMETER / BOOL | `MenuToggle` | `isOn` ↔ Parameter, Update mit `SetIsOnWithoutNotify` |
| `TextInputView.cs` | PARAMETER / STRING | `MenuInputField` | Text ↔ Parameter bei `onEndEdit`, Update mit `SetTextWithoutNotify` |
| `NumberInputView.cs` | PARAMETER / INT, FLOAT | `MenuNumberInputField` | INT: `onEndEdit` → `setValue(RoundToInt(float.Parse(text)))`, danach Text = Wert; `NumberInputFieldUpdate.m_int = true`. FLOAT: `setValue(float.Parse(text))`. Caret ans Ende. Update mit `SetTextWithoutNotify`. |
| `DropdownView.cs` | PARAMETER / LIST | `MenuDropdown` | Optionen = Namen der `parameterList`; Wert ↔ `select()`, Update mit `SetValueWithoutNotify` |
| `RpcButtonView.cs` | PARAMETER / INT als `RPCParameter<int>` | `MenuButtonList` | Label = Name; Klick → `getCall()(value)`, dann `InvokeHasChanged()`; Icon in das Kind-Image (über Referenz, nicht `GetChild(0)`), Button quadratisch. **Keine** Änderung am Eltern-Layout. |
| `VectorInputView.cs` | VECTOR2/3/4, QUATERNION, COLOR | **neu:** `MenuVectorField` | erzeugt n Felder aus einer Referenz auf `MenuNumberInputField` in einem eigenen Container. Eingabe-Logik wie heute, inkl. COLOR-Clamp 0–255 (siehe Abschnitt 8). |

Allgemeine Regeln für alle Views:

- Updates: direkt auf `hasChanged` des Parameters hören (gibt es für `Parameter<T>` und `ClassParameter<T>` über `BaseParameter<T>`). In `OnDestroy` wieder abmelden.
- **Kein** `Find`/`GetChild`/`GetComponentInChildren` ohne Not, stattdessen `[SerializeField]`-Referenzen. Fehlt eine Referenz: einmal klar loggen (`Helpers.Log`, Warnung) und nicht abstürzen.
- **Keine** Farbe, Schrift, LayoutGroup-Werte.

**Änderungen an Bestehendem:** keine Code-Änderungen.

**Unity-Arbeit (Mensch):**

1. Views auf die bestehenden Prefabs legen und Referenzen setzen.
2. `MenuCanvasView` (aus 1.0) auf `MenuCanvas` legen und die vier Referenzen setzen.
3. Neue Prefabs anlegen. Aussehen und Layout sind fest eingestellt und **identisch** zum alten Code:
   - `MenuHSplit`: Prefab Variant von `MenuPanel` + `HorizontalLayoutGroup` (childAlignment MiddleCenter, forceExpand W/H aus, controlChild W/H aus, spacing 2) [aus `MenuCreatorModule.cs`, Z. 204–210]
   - `MenuVSplit`: Prefab Variant von `MenuPanel` + `VerticalLayoutGroup` (MiddleCenter, forceExpand W/H aus, controlChild W/H an, spacing 2, padding top/bottom 3) [Z. 221–229]
   - `MenuTextSection`: Das bestehende `MenuTextSection.prefab` wird heute **nirgends geladen**. Prüfen, ob es dem alten TEXTSECTION-Aussehen entspricht (Farbe Highlight, Bold, Ausrichtung Midline, Word-Wrap an) [Z. 251–261]. Falls nicht: durch eine Prefab Variant von `MenuText` mit genau diesen Werten ersetzen und den Namen beibehalten.
   - `MenuVectorField`: Container ohne sichtbares Aussehen. Er soll mit n Feldern so aussehen wie heute n lose Felder im Eltern-Element. Wird **zuletzt** verglichen, siehe Rollout.

**Fertig, wenn:** Das Projekt kompiliert, alle Prefabs haben ihren View mit gesetzten Referenzen, und im Play-Mode ist alles unverändert (die Views werden noch nicht aufgerufen).

---

### 1C: Builder und Weiche

**Ziel:** Der Renderer entscheidet pro Element: Katalog-Prefab mit View oder alter Switch.

**Neue Scripte (`Scripts/Builder/`)**

| Script | Aufgabe |
|---|---|
| `MenuElementVariant.cs` | Enum `Default`, `RpcButton`. Varianten als Enum statt String. |
| `MenuElementPrefabKey.cs` | Struct aus `MenuItem.IType`, `AbstractParameter.ParameterType` (nur bei PARAMETER, sonst `NONE`) und `MenuElementVariant`. `static FromItem(MenuItem)`. **`RpcButton` genau dann, wenn `item.Parameter.GetType() == typeof(RPCParameter<int>)`**, also dieselbe exakte Prüfung wie der alte Code. |
| `MenuPrefabCatalog.cs` | ScriptableObject (`CreateAssetMenu`): Liste von Einträgen *Key → Prefab* und `bool forceLegacy`. `TryGetPrefab(key, out GameObject)`. |
| `LegacyElementBuilder.cs` | **Der bisherige Switch und `updateItem` mit Parameter-Mapping**, aus `MenuCreatorModule` herausgezogen und **inhaltlich unverändert**. Nur zwei Änderungen: (1) Kinder werden über `MenuElementBuilder` gebaut, nicht über einen rekursiven Aufruf. (2) Die zwei Eltern-Layout-Regeln (siehe nächste Zeile) wandern aus den Cases TEXT und RPC in den `MenuElementBuilder`. |
| `MenuElementBuilder.cs` | **Die Weiche**, siehe Pseudocode unten. Wendet nach **jedem** gebauten Kind die zwei alten Eltern-Layout-Regeln an, egal auf welchem Weg das Kind gebaut wurde. So gibt es kein abweichendes Layout, wenn alte und neue Elemente gemischt sind. |
| `MenuPrefabCatalogValidator.cs` *(optional)* | in `#if UNITY_EDITOR`: Menüpunkt „TRACER/Validate Menu Prefab Catalog“. Prüft: Prefab ohne `MenuElementView`, doppelte Keys, fehlende Referenzen in Views (Felder `null`). |

Pseudocode der Weiche:

```
Build(item, parent):
    key = MenuElementPrefabKey.FromItem(item)
    if not catalog.forceLegacy and catalog.TryGetPrefab(key, out prefab):
        go = Instantiate(prefab, parent)
        view = go.GetComponent<MenuElementView>()
        if view != null:
            view.Bind(item, dependencies)
            register parameter at DynamicParameterObject (as before, see below)
            for each child: objs = Build(child, view.ChildRoot); ApplyLegacyParentLayoutRules(view.ChildRoot, child)
            return [go]
        Destroy(go); warn once "prefab for <key> has no MenuElementView"
    return legacy.Build(item, parent)          // old switch; its children call Build(...) again
```

**Alte Eltern-Layout-Regeln** (jetzt zentral im `MenuElementBuilder`, wirken wie vorher):

- **TEXT:** Ist das Kind vom Typ TEXT, hat der Parent eine `HorizontalLayoutGroup`, hat er nach dem Einfügen mehr als ein Kind, und trägt sein erstes Kind eine `TextMeshProUGUI`: dann `childControlWidth = true`. [aus Z. 237–240; dort vor dem Einfügen mit `childCount > 0` geprüft]
- **RPC-INT:** Ist das Kind ein `RPCParameter<int>`: an der `HorizontalLayoutGroup` des Parents `childForceExpandWidth = true` und `childControlWidth = true`. [aus Z. 337–339]

**DynamicParameterObject:** Der neue Weg verhält sich wie der alte. Ein Parameter ohne `_parent` wird mit `m_dynPo.AddParameter(...)` registriert. Das Update-Mapping (`m_parameterMapping`, `ParameterObject.hasChanged`) bleibt **nur** im Legacy-Weg, denn neue Views aktualisieren sich selbst.

**Änderungen an Bestehendem**

| Datei | Änderung |
|---|---|
| `MenuCreatorModule.cs` | `Init`: Katalog laden (`Resources.Load<MenuPrefabCatalog>("MenuCreator/DefaultMenuPrefabCatalog")`). Fehlt er: **eine** Warnung, danach immer Legacy. `MenuViewDependencies` erzeugen. `createMenu`: wenn `MenuCanvasView` vorhanden, dessen Referenzen nutzen, sonst die bisherigen `Find`-Aufrufe. Titel-Text und Schließen-Klick setzen wie bisher. Die **Farb- und Schriftzeilen für den Menütitel bleiben vorerst** (Legacy-Verhalten). Einträge der obersten Ebene über `MenuElementBuilder` bauen. Scroll-Logik (`content` bzw. Scrollbar entfernen) unverändert. `destroyMenu`: unverändert, plus Legacy-Mapping über `LegacyElementBuilder` leeren. |

**Unity-Arbeit (Mensch):** Asset `Resources/MenuCreator/DefaultMenuPrefabCatalog.asset` anlegen, **leer**, `forceLegacy` aus.

**Fertig, wenn:** Das Projekt kompiliert, und mit leerem Katalog ist alles unverändert (Vergleich mit den Referenz-Screenshots).

---

## 7. Rollout: Katalog befüllen (nach 1A + 1B + 1C)

Das ist keine Programmierarbeit, sondern pro Element: Katalog-Eintrag setzen, im Play-Mode mit `forceLegacy` an/aus vergleichen und mergen. Reihenfolge von einfach nach schwierig:

1. SPACE, TEXT, TEXTSECTION, TEXTBOX, IMAGE
2. HSPLIT, VSPLIT
3. ACTION, BOOL, STRING
4. INT, FLOAT, LIST
5. INT + `RpcButton`
6. VECTOR2/3/4, QUATERNION, COLOR. Nur wenn es pixelgleich aussieht, sonst bleibt es nach der Deadline im Legacy-Weg.

Danach (letzter Schritt von Step 1):

- Die Farb- und Schriftzeilen für den Menütitel in `createMenu` entfernen, sobald `MenuCanvas` die `Themed*`-Komponenten hat.

**Vergleichsmenüs:** Start (inkl. Rollen-Dropdown), Settings (inkl. Log-Textbox und About-Button), SunPosition (viele Text/INT-Paare in HSPLIT), SceneBrowser (HSPLIT mit ONCLICK, Bild, RPC/Buttons). Jeweils auf Desktop, Tablet und mit Controller-Navigation prüfen.

**Erst nach der Deadline:** Legacy-Switch, `LegacyElementBuilder` und die alten `m_*`-Prefab-Felder löschen, sobald alle Keys abgedeckt sind.

---

## 8. Bewusst übernommene Eigenheiten (nicht nebenbei ändern)

| Eigenheit | Wo | Warum übernehmen |
|---|---|---|
| `float.Parse` ohne Kultur. Auf einem deutschen System erwartet es ein Komma als Dezimaltrennzeichen. | INT/FLOAT/VECTOR-Eingabe | Gleiches Verhalten. Später als eigenes Ticket prüfen. |
| COLOR-Felder werden auf 0–255 begrenzt, Unity-Farben liegen aber bei 0–1 | COLOR-Eingabe | wahrscheinlich ein Fehler, aber eigenes Ticket |
| RPC-Erkennung exakt über `typeof(RPCParameter<int>)`. Die Unterklasse `RPCParameter` wird **nicht** erkannt. | `MenuElementPrefabKey` | gleiches Verhalten |
| **Abweichung (gewollt):** Neue Views aktualisieren **jeden** Parameter. Der alte Weg aktualisiert pro `ParameterObject` nur den ersten. | `LegacyElementBuilder` bleibt wie er ist | Behebung ist ein Nebeneffekt. Im Team abnicken. |

## 9. Offene Punkte vor dem Start

1. **Schreibbares TRACER-Repo:** Das UI liegt im Submodul `FilmakademieRnd/TRACER`. Für die Umsetzung braucht es einen Fork oder Branch mit Schreibrechten.
2. **Wer macht die Unity-Arbeit** (Prefabs, Katalog, Screenshots)? Der Code entsteht ohne Unity und wird erst dort kompiliert.
