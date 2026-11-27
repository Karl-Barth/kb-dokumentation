# Literatur

Regeln für die TEI-Auszeichnung im Text (`<bibl corresp="…">`) siehe [Textelemente → Literatur](../textelemente/literatur.md).

`bibls` werden wie `actors` oder `places` als Entitäten in der Meta-Datenbank erfasst. Dieses Vorgehen ersetzt die detaillierte Auszeichnung von `<bibl>` im TEI. Dort müssen nur noch Kursivierungen gekennzeichnet werden.

Grundsätzlich wird versucht, die Entität `bibl` kompatibel zu [biblatex](https://mirror.init7.net/ctan/info/translations/biblatex/de/biblatex-de-Benutzerhandbuch.pdf) und zur TEI (`bibl`) umzusetzen. Eintragstypen und Eingabefelder entsprechen jeweils biblatex-Vorgaben.

Wenn Einträge mit den bestehenden Feldern und Typen nicht adäquat erstellt werden können, kann im Feld xml_raw die Angabe in XML direkt codiert werden.

!!! note ""
    Es soll versucht werden die Gesamtbibliografie konsistent zu halten. Kleinere Abweichungen in der Darstellung (o.ä.) zu konkreten Angaben in der gedruckten Ausgabe spielen normalerweise keine Rolle.

## Typen
Für das angezeigte Formular wie für die Formatierung des Eintrags, ist der Eintragstyp (Bibl Typ) entscheiden. Dieser ist deshalb zwingend auszufüllen. Die bereitstehenden Typen können bei Bedarf um weitere Typen erweitert werden.

| Bezeichnung in der DB | biblatex | Kommentar |
|-----------------------|----------|-----------|
| Monografie | book | Bücher, auch mehrbändige Werke |
| Buchteil | inbook | Kapitel, Aufsätze in einem Buch, bei dem der Verfasser identisch ist |
| Zeitschriftenartikel | article | auch Zeitungsartikel |
| Sammelband-Beitrag | incollection | Aufsätze in Bänden, die von anderen herausgegeben wurden |
| Sammelband | collection | mit mehreren unabhängigen Beiträgen (Aufsätze, Lexikonartikel, u.U. auch Quelleneditionen) |
| Reihe | series | Reihen; Abkürzung wenn möglich |
| Lexikonartikel | reference |  |
| Zeitschrift | periodical | Zeitschriften; Abkürzung wenn möglich |
| Lexikonartikel | reference |  |
| Doktorarbeit | thesis | wie Monografie, für die Angabe des Types (z.B. «Diss.») wird `edition` verwendet [Beispiel](https://meta.karl-barth.ch/bibls/349) |
| Anderes | generic | sollte keinesfalls verwendet werden |
| Website | online | Originaltexte im Internet [Beispiel](https://meta.karl-barth.ch/bibls/763) |
| xml-raw | \- | für Einträge verwenden, die zu komplexe für die DB sind |

## Autor(inn)en, Editor(inn)en und Orte

Autoren, Editoren und Orte können, müssen aber keine `kbga-actor-id` enthalten.

Bei Eingabe der `id` wird automatisch eine Verknüpfung zu den Akteuren/Orten gemacht.

## Titel

### Buchtitel (insb. bei mehrbändigen Werke)

Im Buchtitel kann mit `::` eine Segmentierung verschiedener Titelteile vorgenommen werden. Dabei können 3 Fälle unterschieden werden:

1) `Buchtitel :: Titelzusatz`  

2) `Hauptitel :: Bandangabe :: Buchtitel` 
   
   [ [Beispiel](https://meta.karl-barth.ch/bibls/1) ]  

3) `Hauptitel :: Bandangabe :: Buchtitel :: Titelzusatz`

Die zusätzlichen «Felder» entsprechen den Feldern `maintitle` und `titleaddon` in `biblatex`.

### Aufsatztitel

Bei Aufsatztiteln kann ebenfalls ein Titelzusatz angegeben werden:

- `Aufsatztitel :: Titelzusatz`

Standardmässig wird dieser in der Anzeige dann mit Komma abgetrennt. Handelt es sich um eine Jahresangabe (Originalerscheinungsjahr des Aufsatzes), wird dieses in Klammern gesetzt [`kbga-bibl-479`](https://meta.karl-barth.ch/bibls/479):

```plaintext
Das Evangelium in der Gegenwart :: [1935]
```

In Zeitschriften und insb. in Zeitungen wird manchmal kein Titel angegeben. Wenn es kein Titel gibt, wird nur die Zeitschrift als Ganzes getaggt.

### Titel von Zeitschriften und Reihen

Die Titel von Zeitschriften und Reihen werden häufig abgekürzt. In bibls kann sowohl die Abkürzung als auch bevorzugt die ausgeschriebene Variante verwendet werden. Wenn die abgekürzte Variante verwendet wird, muss diese über die Abkürzungen in der DB auflösbar sein, und zwar so, dass die Auflösung ausschliesslich den Titel der Zeitschrift oder Reihe enthält.

Die Abkürzungen der Zeitschriften werden durch den vollen Titel ersetzt werden, so dass die Verwendung des vollen Titels empfohlen ist. 

### Zeitschriftenartikel ohne Autor und ohne Titel

Werden Zeitschriftenartikel ohne Autor und ohne Titel zitiert, wird die Zeitschrift als Ganzes erfasst — als Eintrag vom Typ Zeitschrift (`periodical`, `<title level="j">`), nicht als Reihe. Reihen (`series`, `<title level="s">`) bleiben den Buchreihen vorbehalten.

Tritt die Zeitschrift dagegen selbst als Herausgeberin oder Redaktion auf oder wird sie im Text als Instanz erläutert, wird sie nicht als Literatur, sondern als Akteur (Organisation) erfasst und mit `<orgName>` getaggt — siehe [Textelemente → Akteure](../textelemente/akteure.md). Beide Rollen können nebeneinander bestehen.


<!-- TEI title @level
Die Angabe der Titel richtet sich grundsätzlich nach den `@level` wie sie in der TEI definiert sind.
| Bezeichnung in der DB | level | Kommentar |
|-----------------------|-------|-----------|
| Aufsatztitel | a | unselbständiger Titel |
| Buchtitel | m |  |
| Zeitschrift | j | auch abgekürzt verwendbar, wenn eine Auflösung in den Abkürzungen gefunden werden kann |
| Reihe | s | auch abgekürzt verwendbar, wenn eine Auflösung in den Abkürzungen gefunden werden kann |
| unpublizierter Titel | u | noch nicht realisiert |
-->


## Auflage, Ausgabe
Um die Auflage anzugeben, kann im Feld Auflgabe (edition) eine Zahl angegeben werden. Wenn mehr zur Ausgabe bekannt ist, kann hier auch der volle Text dazu eingegeben werden (z.B. «3. vollständig überarbeitete Ausgabe»). Ist beispielsweise das Jahr der Auflage bekannt kann es wie folgt angegeben werden: 3. Auflage 1988

### Mehrere Auflagen
Werden verschiedene Auflagen zitiert, ist festzustellen ob diese voneinander abweichen. Wenn zwei Ausgaben z.B. unterschiedlich umfangreich sind, werden beide Ausgaben als in einem eigenen `<bibl>`-Eintrag aufgenommen werden. Bei unveränderten Nachdrucken oder Neuauflagen genügt ein Eintrag in der Datenbank. Eine der verwendeten Auflagen wird als Haupteintrag geführt, weitere Auflagen werden in Klammerns gesetzt, z.B.: 

> H. Fr. Kohlbrügge: Das siebente Kapitel des Briefes Pauli an die Römer in ausführlicher Umschreibung, Elberfeld 1839 (2. Auflage: 1852).


!!! note "Für den Auflagenvergleich"
    - [https://portal.dnb.de](https://portal.dnb.de)
    - [https://kvk.bibliothek.kit.edu/?digitalOnly=0&embedFulltitle=0&newTab=0](https://kvk.bibliothek.kit.edu/?digitalOnly=0&embedFulltitle=0&newTab=0)

## Datum
Das Erscheinungsdatung wird wenn möglich als einfache Jahreszahl angegeben. Möglich sind auch:

> 1951/1952
> 1.3.1951–2.5.1953
> 1.3.1951 u. 2.5.1053

!!! note ""
    Es müssen beide Daten vollständig sein Oder es werden nur Jahre angegeben.

## Status

Der Status-Wert in der Datenbank (z.B. «Entwurf») wird beim Export automatisch in das `@status`-Attribut des `<bibl>`-Elements übernommen; er steuert nur die Anzeige in der automatisch generierten Bibliografie.

## Abkürzungen
Werden insbesondere dann verwendet, wenn eine Reihe oder eine Zeitschrift als Ganzes erfasst wird.

## URL
Es kann ein Link auf den Text/die Ausgabe im Internet und ein Datum, wann diese zuletzt gecheckt wurde, eingegeben werden. Bei originalen Webpublikationen ist der Typ «Website» auszuwählen.

## Klassiker
Für Klassiker, die ohne bibliografische Angaben zitiert werden, wird eine Referenzausgabe in der Datenbank aufgenommen. Beispiele: Confessio Augustana, Goethes Faust usw.

## Filme
<!-- Bei Filmen wird die ganze Angabe in der Fussnote getaggt.-->

In der DB werden folgende Felder ausgefüllt: 


| Bezeichnung in der DB | Kommentar |
|-----------------------|-----------|
| Bibl Typ  | Film |
| Autor:innen | Regisseur:in |
| Buchtitel | Filmtitel |
| Publikationsdatum | Erscheinungsjahr |

Als Resource wird der Wikipedia-Eintrag zum Film. Falls dieser nicht verfügbar ist, wird der englische Wikipedia-Eintrag (provider: wikipedia en) manuell verlinkt. Der Eintrag auf die IMDb ist ebenfalls manuell zu verlinken (z.B. Provider = IMDb, Provider-ID (letzter Teil der URL) = tt0021572, URL = [https://www.imdb.com/title/tt0021572/](https://www.imdb.com/title/tt0021572/))

## Musikwerke

Opern, Oratorien, Messen, Kammermusik und andere Musikwerke werden als Werkeintrag ohne Druckausgabe erfasst: Gemeint ist in den Texten fast immer das Werk oder eine Aufführung, nicht eine bestimmte Partitur oder ein Libretto-Druck. Lieder und Choräle gehören nicht hierher, sondern ins [Liederregister](lieder.md).

| Bezeichnung in der DB | Kommentar |
|-----------------------|-----------|
| Bibl Typ | Monografie |
| Autor:innen | Komponist:in, bei Opern und Oratorien danach Librettist:in |
| Buchtitel | Werktitel, mit Werkverzeichnisnummer in Klammern (z.B. «Die Zauberflöte (KV 620)», «Matthäus-Passion (BWV 244)») |
| Ort | Ort der Uraufführung |
| Publikationsdatum | Jahr der Uraufführung |
| Auflage | «Uraufführung: 30.9.1791», bei mehreren Fassungen auch die endgültige («Uraufführung: 20.11.1805; endgültige Fassung 23.5.1814») |

Ein Katalognachweis ist für die Autorisierung nicht nötig. Autorisiert wird, wenn Komponist, Titel, Ort und Datum der Uraufführung belegt sind, z.B. durch Werkverzeichnis, MGG oder Wikipedia; der Beleg steht im Kommentar. Beispiele: [Die Zauberflöte](https://meta.karl-barth.ch/bibls/2100), [Fidelio](https://meta.karl-barth.ch/bibls/2640), [Der Tod und das Mädchen](https://meta.karl-barth.ch/bibls/6923).

## Archivbestände und Archivquellen

Archivbestände werden in der Literaturdatenbank erfasst (Typ: `Archivbestand`).
Aufgenommen werden **alle in der Edition zitierten Archivbestände**, nicht
nur Nachlässe aus dem Umkreis Barths.

Erfassung erfolgt **auf Bestandsebene**, also pro Nachlass / Sammlung /
Tektonikgruppe — nicht pro einzelnem Archivobjekt. Bestandsebene meint
das, was im Archiv als geschlossene Überlieferungseinheit geführt wird;
Aktennummern, Faszikelnummern oder Akzessionsangaben innerhalb dieses
Bestands gehören nicht in die DB.

Beispiele:

| Stücksignatur (im Text / als KBA-Verweis) | Bestand (in der Lit-DB) |
|---|---|
| StA Marburg A 3a/307a, acc. 1962/12 | Universitätsarchiv Marburg, Bestand 307a (Theologische Fakultät) |
| EZA Berlin, Best. 7/384 | Evangelisches Zentralarchiv in Berlin, Bestand EZA 7 |
| Staatsarchiv Aargau, CA.0001/0815/01 | Staatsarchiv Aargau, Bestand CA.0001 (Aargauisches Versicherungsamt) |
| Universitätsarchiv VIII 5, 3 Schmidt, Karl Ludwig | Staatsarchiv Basel-Stadt, Universitätsarchiv VIII 5 |
| (ganzer Nachlass) | Nachlass Rudolf Bultmann, UB Tübingen |

Der Bestand steht nicht immer dort, wo die gedruckte Signatur es vermuten lässt:
Bestand 307a führt das **Universitätsarchiv** Marburg, das als Depositum im
Hessischen Staatsarchiv liegt — darum zitiert die Edition «StA Marburg».
Welcher Bestand gemeint ist, sagt das Findmittel des Archivs, nicht die Signatur.

Verweise auf einzelne Archivobjekte laufen über die KBA-Verknüpfung mit
`<ref type="kba-objects-id">`, siehe
[Anmerkungen → Digitale Anmerkungen](../textstruktur/anmerkungen.md#digitale-anmerkungen).

| Bezeichnung in der DB | Kommentar |
|-----------------------|-----------|
| Bibl Typ | Archivbestand |
| Provenienz | z.B. Nachlasser (damit kann dieser Eintrag mit einem Akteur verknüpft werden) |
| Titel | Titel im Archiv |
| Archiv | Name des Archivs; nach Möglichkeit mit einem Akteur verknüpft, damit das Archiv im Register auffindbar ist und seine Abkürzung dort aufgelöst wird |
| URL | Link auf den Bestand oder das Archiv |
| Signatur | Bestandssignatur (nicht Stück-/Aktensignatur) |
| Kommentar | intern: woher Titel, Laufzeit und Signatur belegt sind (Findmittel-URL, Vorwort des Bandes). Erscheint nicht in der Ausgabe. |

Autorisiert wird, wenn Titel, Signatur und — soweit das Findmittel sie nennt —
die Laufzeit belegt sind; der Beleg steht im Kommentar. Als Beleg gilt das
Online-Findmittel des Archivs ebenso wie die Edition selbst: Vorworte und
Anmerkungen nennen den Bestand oft genauer als der Nachweis an der Stelle.
Beispiele: [Theologische Fakultät Marburg](https://meta.karl-barth.ch/bibls/8058),
[Kirchenkampfsammlung LKA Bielefeld](https://meta.karl-barth.ch/bibls/8060),
[Aargauisches Versicherungsamt](https://meta.karl-barth.ch/bibls/8067).

Wie im XML auf einen Bestandseintrag verwiesen wird und was gilt, solange es
keinen gibt, steht unter
[Textelemente → Querverweise, «Archiv-Verweise»](../textelemente/querverweise.md#archiv-verweise).
