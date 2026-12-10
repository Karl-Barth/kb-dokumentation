# Querverweise und Links (`<ref>`)

## Übersicht der Verweis-Typen

| Typ | TEI | Ziel |
|---|---|---|
| Bibelstelle | `<ref type="can" subtype="bible" target="…">` | Pop-up mit Bibeltext |
| Innerhalb der KBGA | `<ref type="pub" target="…">` | Seite/Fussnote eines publizierten Bandes |
| Noch nicht publizierter Band | `<ref type="pub-" target="…">` | wie `pub`, aber Band noch nicht online |
| Innerhalb desselben Textes | `<ref type="cross" target="…">` | Anker im selben Text/Band |
| Karl Barth-Archiv | `<ref type="kba-objects-id" target="…">` | Objekt im Karl Barth-Archiv |
| KBA-Signatur bei der Erfassung | `<idno type="kba-objects-identifier">` | wird in die `<ref>`-Form umgewandelt |
| Externe URL | `<ref type="url" target="https://…">` | externer Link (neuer Tab) |
| Vorlage | `<ref corresp="B">Mskr.</ref>` | Pop-up mit Vorlagen-Info aus teiHeader |
| Archivalie, kein Bestandseintrag | `<bibl type="archival">` | Klartext, kein Literatur-Pop-up |
| Archivalie mit Bestandseintrag | `<bibl corresp="kbga-bibls-…">` | Pop-up mit den Bestandsangaben |

Für Bibelstellen siehe [Textelemente → Bibelstellen](bibelstellen.md).
Für Vorlagen-Verweise in textkritischen Anmerkungen siehe
[Textstruktur → Anmerkungen](../textstruktur/anmerkungen.md#verweis-auf-vorlagen).

## Querverweise innerhalb der KBGA (`type="pub"`)

Jedes Ziel wird über die **Bandnummer** (zweistellig) und die
**Seitenzahl** (dreistellig) oder die **Filenummer** adressiert.

### Auf eine bestimmte Seite

Die Seitenangabe wird zweimal eingetragen: einmal für die Datenbanksuche
nach dem richtigen File, einmal für den Browser-Anker:

```xml
<ref type="pub" target="../volume/04/p306#p306">S. 306</ref>
```

### Auf eine Seite und Fussnote

```xml
<ref type="pub" target="../volume/01/p299#fn_n22">S. 299 Anm. 22</ref>
```

### Mit Filenummer (empfohlen bei kurzen Texten)

Bei kurzen Texten (Briefen, Predigten) können mehrere Files auf derselben
Buchseite beginnen. Die Filenummer macht den Verweis eindeutig:

```xml
<ref type="pub" target="1005">Nr. 3</ref>
<ref type="pub" target="1005#fn_n15">Nr. 3, Anm. 15</ref>
<ref type="pub" target="1001#pr006">S. VI</ref>
```

### Auf einen ganzen Band (Inhaltsseite)

Das Ziel ist die Bandseite; sie öffnet das Inhaltsverzeichnis des Bandes,
dessen Kennung im Fragment steht (`vol-` und die zweistellige Bandnummer):

```xml
<ref type="pub" target="../volumes#vol-55">Vorträge und kleinere Arbeiten 1935–1937</ref>
```

Die frühere Form `../texts?facet-volume=55` führte nur auf eine gefilterte
Trefferliste und wird nicht mehr verwendet.

### Vorwort

Das Vorwort hat immer die Filenummer `001`. Seitenangaben im Vorwort
beginnen mit `pr` (römische Paginierung):

```xml
<ref type="pub" target="55001#pr006">S. VI</ref>
```

### Fussnote im gleichen File

```xml
<ref type="pub" target="#fn_n18">Anm. 18</ref>
```

### Seite, die in zwei Files vorkommt

Beginnt ein File mitten auf einer Seite, so trägt dieselbe Seitenzahl das
vorangehende und das neue File. Die Suche nach `../volume/NN/pNNN#pNNN`
findet dann zwei Treffer, kann sich nicht entscheiden und liefert keinen
Inhalt («the server did not return any content»). Zwei Wege führen weiter.

**Filenummer angeben.** Das ist der eindeutige Weg und der bevorzugte, wenn
die Stelle in einem bestimmten File steht:

```xml
<ref type="pub" target="4009#p018">S. 18</ref>
```

**Seitenzahl um eins erhöhen.** Nimmt der Verweis die Folgeseite ohnehin mit,
genügt deren Seitenzahl; sie kommt nur einmal vor:

```xml
<ref type="pub" target="../volume/04/p019#p019">S. 18f.</ref>
```

Die frühere Form mit `<anchor>` und `?id=` wird nicht mehr verwendet: ein
`<anchor>` ist hier obsolet.

## Noch nicht publizierte Bände (`type="pub-"`)

Für Bände, die noch nicht online verfügbar sind, wird `type="pub-"`
verwendet. Sobald der Band publiziert ist, wird `pub-` durch `pub` ersetzt.

## Querverweise innerhalb desselben Textes (`type="cross"`)

Für Verweise innerhalb desselben Textes oder Bandes wird `<ref type="cross">`
mit einem `<anchor>`-Ziel verwendet:

```xml
<anchor xml:id="kbga-texts-55012_1"/>
<!-- … -->
<ref type="cross" target="kbga-texts-55012_1">S. X</ref>
```

Von-bis-Verweise benennen Anfangs- und End-Anker im `@target`:

```xml
<ref type="cross" target="kbga-texts-55012_2a kbga-texts-55012_2b">S. X–Y</ref>
```

## Links ins Karl Barth-Archiv

### Bevorzugte Form

Verweise ins Karl Barth-Archiv werden mit `<ref type="kba-objects-id">` und der
**Objekt-ID** im `@target` ausgezeichnet — unabhängig davon, ob die Signatur im
Text steht oder nicht:

```xml
<ref type="kba-objects-id" target="23143">KBA 9234.23</ref>
<ref type="kba-objects-id" target="11854">Brief im Karl Barth-Archiv</ref>
```

Der Elementinhalt bleibt der Text der Edition: die Signatur, wenn sie im Text
steht, sonst eine Umschreibung («Brief im Karl Barth-Archiv»,
«Taschenkalender»). Die Objekt-ID ist stabil und überlebt eine Umsignierung im
Archiv.

### Erfassung mit `<idno>`

Steht die Signatur im Text und ist die Objekt-ID nicht zur Hand, darf bei der
Erfassung `<idno>` gesetzt werden:

```xml
<idno type="kba-objects-identifier">KBA 9234.303</idno>
```

Diese Form wird regelmässig automatisch in die bevorzugte `<ref>`-Form
überführt; der Elementinhalt bleibt dabei unverändert. `<idno>` kann kein
`@target` tragen — die RNG lässt darauf nur `@xml:id` und `@type` zu —, die
Auflösung läuft deshalb über den Signatur-String und setzt voraus, dass die
Signatur unverändert im Archiv verzeichnet ist.

Nicht auflösbar und damit dauerhaft als `<idno>` stehen bleiben Signaturen, die
im Archiv kein eigenes Objekt haben. Das betrifft vor allem editorische
Unterscheidungen physisch getrennter Exemplare innerhalb einer
Verzeichnungseinheit, etwa `KBA 11109.1` und `KBA 11109.2` für zwei
Durchschläge desselben Dossiers `KBA 11109`.

## Externe Links (`type="url"`)

Links auf externe Webseiten beginnen mit `https://`:

```xml
<ref type="url" target="https://www.jacomet.ch/…">www.andijacomet.ch</ref>
```

## Archiv-Verweise

Für Archivalien gibt es zwei Formen. Welche gilt, hängt davon ab, ob der Bestand in der Literaturdatenbank erfasst ist.

### Bestand erfasst: `corresp`

Ist der Bestand in der Lit-DB als `Archivbestand` angelegt, verweist die Stelle mit `corresp` darauf — ohne `@type`. Im Anzeigetext bleibt die Angabe des Drucks stehen, also auch die Stück- oder Aktensignatur, die in der DB nichts verloren hat:

```xml
<bibl corresp="kbga-bibls-8059">Nachlaß R. Bultmann, UB Tübingen Mn 2/2356</bibl>
<bibl corresp="kbga-bibls-8056">EZA Berlin, Best. 7/384</bibl>
```

Das ist der Regelfall; welche Bestände erfasst werden, steht unter [Datenbank → Literatur, «Archivbestände und Archivquellen»](../datenbank/literatur.md#archivbestande-und-archivquellen).

### Bestand nicht erfasst: `type="archival"`

Solange kein Bestandseintrag besteht — etwa weil der Druck nur eine Signatur ohne auflösbaren Bestand nennt —, wird die Angabe mit `<bibl type="archival">` ausgezeichnet. Diese Form erhält kein Literatur-Pop-up, weil es keinen Eintrag gibt, auf den es zeigen könnte.

### Die verwahrende Institution bleibt Text

Das Archiv, die Bibliothek oder die Kirchenverwaltung, die das Stück verwahrt, wird nicht als Organisation ausgezeichnet — die Regel und ihre zwei Ausnahmen stehen bei [Akteure → Organisation](akteure.md#organisation-orgname). Im Nachweis steht der Name, wie der Druck ihn nennt:

```xml
<bibl type="archival">StA Marburg A 3a/307<hi rend="sup">a</hi>. acc. 1962/12, Nr. 19</bibl>
<bibl corresp="kbga-bibls-8060">LKA Bielefeld, Best. 5.1, Nr. 53,2</bibl>
```

Wo ein Bestandseintrag besteht, nennt dessen Pop-up die verwahrende Institution; im Eintrag selbst steht sie als Text, ohne Verweis ins Akteursregister. Eine Abkürzung, die weder der Band in seinem Siglenverzeichnis noch ein Bestandseintrag auflöst, bleibt unaufgelöst.

Nicht mit `type="archival"` ausgezeichnet werden verkürzte Wiederholungszitate («Ebd.», «Protokoll, S. 421», «a.a.O., S. 430»), auch wenn sie auf eine Archivalie zurückgreifen, und unpublizierte Manuskripte, deren Verbleib der Druck nicht nennt.
