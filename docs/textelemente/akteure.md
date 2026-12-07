# Akteure (`<persName>`, `<orgName>`, `<rs>`)

Für die TEI-Auszeichnung stehen drei Elemente zur Verfügung:

- `<persName>` für Personen
- `<orgName>` für Organisationen
- `<rs type="person">` für Gruppen oder nur umschriebene Personen

Namen-Konventionen, Biogramm-Regeln und Datenbank-spezifisches siehe
[Datenbank → Akteure](../datenbank/akteure.md).

Im Browser wird pro Textseite oder Fussnote nur das erste Vorkommen über das
ODD farblich hervorgehoben.

Gemeinsames ID-Schema für Personen und Organisationen: `kbga-actors-NNNN`.

## Allgemein

Kollektiv-Personen-Bezeichnungen ohne konkrete Organisationsstruktur werden
weder als Person noch als Organisation getaggt. Beispiele: "die Deutschen",
"die Italiener", "die Christen", "die deutschen Truppen",
"die deutschen Kirchenführer".

## Person `<persName>`

```xml
<persName ref="kbga-actors-313">Paulus</persName>
```

Personen werden ausgezeichnet, wenn sie im Haupttext oder in den
Originalfussnoten genannt sind. Erscheint der vollständige Name, wird mit
**Vor- und Zuname** ausgezeichnet.

Die Auszeichnung umfasst stets den **vollen Namensausdruck**, einschliesslich
abgekürzter Vornamen bzw. Initialen — also der gesamte Name, nicht nur der
Zuname:

```xml
<persName ref="kbga-actors-35">J. T. Beck</persName>
```

Akademische oder höfliche Titel unmittelbar vor dem Namen (`D.`, `Dr.`, `Prof.`)
gehören **nicht** in die Auszeichnung (siehe Ausnahmen unten); abgekürzte
Vornamen hingegen schon.

Innerhalb eines Absatzes wird eine Person mindestens einmal getaggt. Bei
sehr langen oder sehr kurzen Absätzen wird davon abgewichen.

Nicht namentlich erwähnte Personen werden nur getaggt, wenn sie inhaltlich
von Relevanz sind ("Grüsse an Ihre Frau" wird in der Regel nicht getaggt,
der "Führer" schon). Im Zweifelsfall wird eher getaggt als nicht getaggt.

Ausnahmen — keine Auszeichnung erhalten:

- Titel vor dem Namen, sofern sie nicht unmittelbar zum Namen gehören (nicht "D. Karl Barth" oder "Dr. Karl Barth", sondern nur "Karl Barth").
- Namen innerhalb eines Buch- oder Aufsatz-**Titels**.
- Autoren von Artikeln, die erst nach dem vorliegenden Text erschienen sind (sie konnten zur Erfassung nicht zur Verfügung stehen).
- Herausgebernamen in Literaturtiteln (in der Regel).
- Von einem Personennamen abgeleitete Formen, sofern sie nicht sehr eng auf die Person verweisen: "Aristotelismus" wird nicht mit Aristoteles, "Lutheraner" und "lutherisch" nicht als Person getaggt.

### Autoren in `<bibl>`

Autoren in einer `<bibl>` werden nur dann als Person ausgezeichnet und in
die Datenbank aufgenommen, wenn sie im Sinnhorizont des Haupttextes stehen
— also wenn der Autor des Haupttextes den Namen gekannt und vermutlich im
Sinn gehabt haben kann.

Autoren reiner Sekundärliteratur der Editoren erhalten keine
`kbga-actors-id` und erscheinen in den neuen Bänden auch nicht im Register.

## Organisation `<orgName>`

```xml
<orgName ref="kbga-actors-9056">Heilsarmee</orgName>
```

Als Organisation gilt z.B.:

1. Eine Firma oder ein Verlag, wenn nicht Teil einer bibliographischen Angabe.
2. Eine Institution oder ihre Abteilung (Fakultät, Direktion, Reichstag, …).
3. Ein Staat oder eine Stadt, sofern er oder sie handelt ("Frankreich erklärt den Krieg …").
4. Eine Zeitschrift oder Zeitung, wenn sie als Herausgeberin oder Redaktion handelt oder im Text als Instanz erläutert wird (Biogramm in `<seg type="org">`) — nicht als Teil einer bibliographischen Angabe. Für die bibliographische Erfassung siehe [Datenbank → Literatur](../datenbank/literatur.md).

Ausnahmen (keine Auszeichnung als Organisation):

- **Unbestimmte Plural-Kollektive** wie "die" Deutschen oder "das" Volk Israel. "Israel" wird nur dann ausgezeichnet, wenn sicher der heutige Staat oder das antike Nordreich gemeint ist.
- **Unbestimmte Kollektive von Organisationen**, die es als eigene Organisation nicht gibt: "die" Staaten Westeuropas, die alliierten Armeen, "die" evangelische/katholische/orthodoxe Kirche, die theologischen Fakultäten. Ist aus dem Kontext ersichtlich, dass eine bestimmte, abgrenzbare Organisation gemeint ist, wird doch ausgezeichnet.
- **Verwahrorte.** Das Archiv, die Bibliothek oder die Kirchenverwaltung, die ein zitiertes Stück verwahrt, wird nicht ausgezeichnet. Verwiesen wird auf den Bestandseintrag in der Literaturdatenbank, nicht zusätzlich auf das Archiv als Körperschaft; in der Edition wird kein Archiv ausser dem Karl Barth-Archiv selbst zum Thema. Zwei Institutionen bleiben darum als Akteure geführt: das **Karl Barth-Archiv**, das in Einleitungen und Vorworten selbst Thema ist, und das **Evangelische Zentral-Archiv, Berlin**, damit das Kürzel «EZA» dort aufgelöst ist, wo der Band es nicht in seinem Siglenverzeichnis erklärt. Kommt eine solche Institution nicht als Verwahrort, sondern handelnd vor — als Absenderin eines Schreibens, als Urheberin eines Protokolls —, wird sie wie jede andere Organisation ausgezeichnet. Zur Form des Nachweises siehe [Querverweise → Archiv-Verweise](querverweise.md#archiv-verweise).

!!! note ""
    Grundregel: Bei nicht eindeutig erkennbarer, abgrenzbarer Institution
    erfolgt keine Auszeichnung als Organisation; die Form bleibt für eine
    spätere Auszeichnung als Begriff offen.

## Personen-Gruppen `<rs type="person">`

```xml
<rs type="person" ref="kbga-actors-316 kbga-actors-315">Ehepaares Pestalozzi</rs>
```

Das Element `<rs>` wird eingesetzt, wenn mehrere Personen zusammen genannt
sind ("seine Brüder", "das Ehepaar") oder wenn eine Person nur umschrieben
erscheint ("Kaiser", "Mutter").

Voraussetzungen:

1. Die Personen sind für den Sinn des Textes wichtig.
2. Sie haben Relevanz für die Ziele der Edition.
3. Sie wurden im engeren Kontext nicht bereits mit `<persName>` ausgezeichnet.

Die IDs werden mit Leerzeichen getrennt in `@ref` eingetragen.

## Biogramme

Biogramme zu Personen (`<seg type="bio">`) und Organisationen
(`<seg type="org">`) stehen in Sachanmerkungen. Siehe
[Textstruktur → Anmerkungen](../textstruktur/anmerkungen.md#biogramme-seg-typebio-seg-typeorg).
