# Änderungen

Was sich in dieser Dokumentation an **Regeln** geändert hat, neueste Änderung zuerst. Verbesserungen an der Darstellung, Tippfehler und neue Beispiele stehen hier nicht; wann eine einzelne Seite zuletzt bearbeitet wurde, steht jeweils am Fuss der Seite.

Die Dokumentation beschreibt den Soll-Zustand der Auszeichnung. Eine Regeländerung heisst also nicht, dass die Daten ihr schon folgen — wo der Bestand nachzuziehen ist, steht das beim Eintrag.

## Dezember 2026

- **9.12.** [Querverweise → Auf einen ganzen Band](textelemente/querverweise.md#auf-einen-ganzen-band-inhaltsseite): Der Verweis auf einen ganzen Band lautet jetzt `../volumes#vol-NN` und führt auf die Bandseite mit geöffnetem Inhaltsverzeichnis. Die alte Form `../texts?facet-volume=NN` führte nur auf eine gefilterte Trefferliste. Der Bestand ist umgestellt.
- **5.12.** [Querverweise → Archiv-Verweise](textelemente/querverweise.md#die-verwahrende-institution-bleibt-text) und [Akteure → Organisation](textelemente/akteure.md#organisation-orgname): Die verwahrende Institution eines Archivstücks wird **nicht** mehr als Organisation ausgezeichnet — Archive führt die Edition nicht als Akteure. Der Name steht als Text, wie der Druck ihn gibt. Zwei Ausnahmen: das EZA Berlin bleibt als Akteur geführt, und eine Körperschaft, die handelnd vorkommt statt verwahrend, wird wie sonst mit `<orgName>` verknüpft.

## November 2026

- **27.11.** [Querverweise → Archiv-Verweise](textelemente/querverweise.md#archiv-verweise) und [Literatur → Archivbestände](datenbank/literatur.md#archivbestande-und-archivquellen): Neuer Abschnitt zu Archivalien. Wo ein Bestandseintrag besteht, verweist `<bibl corresp="kbga-bibls-…">` darauf; wo keiner besteht, bleibt `<bibl type="archival">` Klartext.
- **20.11.** [Akteure → Organisation](textelemente/akteure.md#organisation-orgname): Eine Zeitschrift wird als Organisation erfasst, wenn sie als Herausgeberin oder Redaktion handelt oder im Text als Instanz erläutert wird — nicht als Teil einer bibliographischen Angabe.
- **20.11.** [Literatur → Zeitschriftenartikel ohne Autor und ohne Titel](datenbank/literatur.md#zeitschriftenartikel-ohne-autor-und-ohne-titel): Solche Artikel werden als Eintrag vom Typ Zeitschrift (`periodical`) erfasst, nicht als Reihe.
- **12.11.** [Literatur → Musikwerke](datenbank/literatur.md#musikwerke): Neue Regel. Musikwerke sind Werkeinträge ohne Druckausgabe, mit Ort und Jahr der Uraufführung; für die Autorisierung braucht es keinen Katalognachweis.
- **8.11.** [Anmerkungen → Verweis auf Vorlagen](textstruktur/anmerkungen.md#verweis-auf-vorlagen): Der Verweis auf eine Vorlage steht als `<ref corresp="B">` ohne umgebendes `<bibl>`, und er nennt die Vorlage, nicht das Exemplar.

## Oktober 2026

- **28.10.** [Texte → Titel im teiHeader](datenbank/texte.md#titel-im-teiheader): Die Titel der `<titleStmt>` sind dokumentiert. Sie werden beim Export aus der Datenbank erzeugt und nicht im XML gepflegt; neu dabei ist die Abteilung als `<title type="section">`.

## September 2026

- **30.9.** [Predigten → Ort und Zeitpunkt](textsorten/predigten.md#ort-und-zeitpunkt-dateline): Die Datumszeile folgt dem Druck. Eine abgesetzte zweite Angabe steht in einer eigenen `<dateline rend="right">`, ein Anlass zwischen den beiden Angaben als `<head type="event">`.
- **29.9.** [Predigten → Predigtkopf](textsorten/predigten.md#predigtkopf-div-typeopener): Die Reihenfolge der Elemente im `opener` folgt dem Druck; die übliche Folge und die Abweichung in Bd. 12 sind beschrieben.
- **4.9.** [Lieder → Abkürzungen für die Kirchengesangbücher](datenbank/lieder.md#abkurzungen-fur-die-kirchengesangbucher): Durchgängig «Gesangbuch» statt «Gesangsbuch».
