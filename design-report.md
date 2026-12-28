# Belegarbeit 2/4: Prototypenentwicklung (Low-Fidelity)

**Modul:** Mensch-Maschine-Interaktion (MMI)
**Projekt:** Mobile Applikation zur Reduktion des Wasserverbrauchs in Mieterhaushalten
**Gruppe 6:** P1, P2, P3, P4, P5
**Datum:** Juni 2026

---

## 1. Einordnung in den UCD-Prozess und ergänzende Anforderungen

### 1.1 Einordnung der Prototypenentwicklung im UCD-Prozess

Die in Belegaufgabe 1 durchgeführte Anforderungserhebung mittels Fokusgruppe und anschließendem Dot-Voting bildet einen zentralen Bestandteil der Analysephase im User-Centered-Design-Prozess gemäß ISO 9241-210 (ISO, 2019). Die dort gewonnenen Erkenntnisse – insbesondere das priorisierte Feature-Ranking mit (1) Benachrichtigungen/Warnungen, (2) Verbrauchsstatistik, (3) Spartipps, (4) Bonusprogramm sowie weiteren Zusatzfunktionen – wurden in der vorliegenden Belegarbeit in die Gestaltungsphase (*Produce Design Solutions*) überführt.

Konkret erfolgt dieser Übergang durch die Entwicklung von Low-Fidelity-Papierprototypen. Paper Prototyping ist eine bewährte Usability-Methode, bei der repräsentative Nutzende realistische Aufgaben an einer papierbasierten Version eines Interfaces durchführen (Snyder, 2003). Der zentrale Vorteil liegt in der Geschwindigkeit und den minimalen Kosten: Ein Papierprototyp kann mit Stift und Papier innerhalb von Minuten erstellt, getestet und auf Basis des Feedbacks sofort überarbeitet werden. Rettig (1994) betont darüber hinaus einen psychologischen Effekt: Probanden kritisieren handgezeichnete Skizzen offener als polierte digitale Interfaces, da der erkennbar vorläufige Charakter der Zeichnungen die Hemmschwelle für negative Rückmeldungen senkt.

### 1.2 Ergänzende Anforderungen aus MMI-Perspektive

Neben den in der Fokusgruppe erhobenen Nutzeranforderungen identifizierte das Entwicklungsteam eine zentrale ergänzende Anforderung, die sich aus der HCI-Literatur ergibt: die **Reduktion kognitiver Last im Alltag**. Der Wasserverbrauch ist für die meisten Menschen eine abstrakte Größe – keiner der fünf Fokusgruppen-Teilnehmenden konnte seinen täglichen Verbrauch auch nur annähernd schätzen. Die App muss daher Verbrauchsdaten so aufbereiten, dass sie ohne kognitive Anstrengung verständlich sind. Dies erfordert eine konsequente Anwendung der Prinzipien der präattentiven Wahrnehmung (Ware, 2012), eine minimalistische Informationsarchitektur und eine klare visuelle Hierarchie, die es ermöglicht, den eigenen Verbrauchsstatus buchstäblich auf einen Blick zu erfassen.

Darüber hinaus orientiert sich der Prototyp an den Interaktionsprinzipien der ISO 9241-110, insbesondere der Aufgabenangemessenheit und der Selbstbeschreibungsfähigkeit (ISO, 2020). Die wichtigsten Verbrauchsinformationen erscheinen unmittelbar auf der Startseite, während Detailinformationen wie wöchentliche Statistiken oder soziale Vergleiche erst durch Navigation zu dedizierten Screens erreichbar sind – ein Beispiel für progressive Informationsdarstellung.

---

## 2. Beschreibung und Designentscheidungen des Papierprototyps

Der Papierprototyp besteht aus sechs handgezeichneten Screens, die den vollständigen Funktionsumfang der Wasserspar-App abbilden. Jeder Screen wird nachfolgend vorgestellt und seine Gestaltung theoretisch begründet. Die Screens sind: (1) Startseite/Dashboard, (2) Statistik, (3) Vergleich, (4) Warnungen, (5) Spartipps und (6) Profil & Einstellungen. Die Navigation erfolgt über eine Bottom-Navigation-Bar mit fünf Icons.

### 2.1 Startseite (Dashboard)

[🖼️ HIER FOTO EINFÜGEN: 1. Startseite]

Der erste Screen des Papierprototyps zeigt die Startseite der App – das zentrale Dashboard. In der oberen Bildschirmhälfte befindet sich ein großer, handgezeichneter **kreisförmiger Fortschrittsanzeiger**. In seiner Mitte steht die Angabe *„42 L von 50 L"*, der Kreisbogen ist entsprechend zu ca. 84 % gefüllt. Unterhalb des Kreises befinden sich Kategoriekästchen mit handgezeichneten Symbolen (Duschkopf, Wasserhahn, Toilette), die den Verbrauch nach Aktivitäten aufschlüsseln.

Die Wahl des kreisförmigen Fortschrittsanzeigers als Zentralelement basiert auf der Theorie der **präattentiven Wahrnehmung** (Ware, 2012). Präattentive visuelle Attribute – darunter Form, Größe und der Füllgrad geschlossener Flächen – werden vom menschlichen visuellen System innerhalb weniger Millisekunden verarbeitet, ohne dass fokussierte Aufmerksamkeit erforderlich ist. Ramiz kann den Füllstand des Kreises auf einen Blick erfassen, ohne die Zahl lesen zu müssen. Dies erfüllt das Designprinzip der **Glanceability** – die Fähigkeit einer Anzeige, ihren Informationsgehalt bei flüchtiger Betrachtung zu kommunizieren.

Die Aufschlüsselung nach Verbrauchskategorien implementiert das Konzept der **disaggregierten Daten**, das in Belegaufgabe 1 als zentrale Designanforderung abgeleitet wurde: Rein aggregierte Verbrauchszahlen sind für Nutzende nicht handlungsleitend, weil sie nicht erkennen lassen, welche Aktivitäten den größten Verbrauch verursachen. Die Verwendung bekannter Alltagssymbole (Duschkopf, Wasserhahn) folgt dem Prinzip **„Wiedererkennung statt Erinnerung"** (Nielsen, 1994, Heuristik 6).

### 2.2 Statistik und Vergleich

[🖼️ HIER FOTO EINFÜGEN: 2. Statistik]

[🖼️ HIER FOTO EINFÜGEN: 3. Vergleich]

Im aktuellen Papierprototyp sind Statistik und Vergleich als **zwei separate Screens** realisiert, die über eigene Tabs in der Navigation erreichbar sind.

**Screen 2 – Statistik:** Die Handskizze zeigt ein **Liniendiagramm** für den Wochenverlauf. Die X-Achse bildet die Wochentage (Mo–So) ab, die Y-Achse die Literzahl. Die Linie zeigt den täglichen Gesamtverbrauch im Zeitverlauf. Unterhalb des Diagramms befindet sich eine Zusammenfassung mit dem Wochendurchschnitt.

Die Wahl eines Liniendiagramms für die temporale Darstellung folgt den Empfehlungen der Informationsvisualisierung: Liniendiagramme eignen sich besonders für die Darstellung von Veränderungen über die Zeit, da die verbindende Linie die Gestaltgesetze der **Kontinuität** und der **guten Fortsetzung** (Wertheimer, 1923) nutzt. Das menschliche visuelle System interpretiert die Linie automatisch als zusammenhängenden Verlauf und erkennt Trends (Anstieg, Abfall, Plateau) ohne bewusste Analyse. Die empirischen Befunde von Yun, Aziz und Lasternas (2015) zeigen zudem, dass Nutzende grafische Verbrauchsdarstellungen gegenüber rein numerischen Anzeigen bevorzugen – grafische Darstellungen führten in der SaveDrops-Studie zu einer Wassereinsparung von 31,78 %, verglichen mit nur 26,66 % bei rein numerischen Anzeigen.

**Screen 3 – Vergleich:** Die Handskizze zeigt ein **Balkendiagramm** für den sozialen Vergleich. Zwei Balken stehen nebeneinander: der eigene Verbrauch und der Durchschnittsverbrauch vergleichbarer Haushalte. Die unterschiedlichen Balkenhöhen ermöglichen eine sofortige Einordnung der eigenen Leistung.

Die Integration eines sozialen Vergleichs basiert auf der **Theorie des sozialen Vergleichs** (Festinger, 1954) und deren Anwendung im Bereich der Eco-Feedback-Technologie: Froehlich, Findlater und Landay (2010) dokumentieren, dass der Vergleich mit Referenzgruppen (normative Comparison) einer der wirksamsten Motivatoren für Verhaltensänderungen im Energiebereich ist. Die Fokusgruppe bestätigte dies: Der soziale Vergleich wurde als zweitwichtigstes Feature priorisiert.

Die Verwendung eines **Balkendiagramms** für den Vergleich nutzt das Gestaltgesetz der **Ähnlichkeit** (Wertheimer, 1923): Gleich gestaltete, nebeneinander platzierte Balken werden automatisch als vergleichbare Einheiten wahrgenommen. Die unterschiedlichen Höhen sind ein präattentives Merkmal, das sofort ins Auge fällt.

### 2.3 Warnungen

[🖼️ HIER FOTO EINFÜGEN: 4. Warnungen]

Der Warnungen-Screen zeigt eine Liste aktiver Meldungen. Die zentrale Warnung in der Handskizze lautet sinngemäß: *„Ihr heutiger Verbrauch liegt +20 Liter über dem gestrigen Tag."* Darunter befindet sich ein Hinweis auf die vermutliche Ursache (z. B. *„Lange Dusche"*) sowie ein Button *„Tipps anzeigen"*.

Die Gestaltung des Warnungen-Screens implementiert **Nielsens Heuristik 1 – Sichtbarkeit des Systemstatus**: Das System informiert Ramiz proaktiv über einen relevanten Zustandswechsel (Überschreitung des Normalverbrauchs), ohne dass er aktiv danach suchen muss. Die Angabe eines konkreten Delta-Werts (+20 Liter) statt einer abstrakten Prozentangabe folgt der Empfehlung von Froehlich et al. (2010), Verbrauchsdaten stets in einer für den Nutzenden unmittelbar verständlichen Einheit darzustellen.

Die explizite Benennung einer vermutlichen Ursache (*„Lange Dusche"*) adressiert das Prinzip der **Handlungsfähigkeit** (Actionability): Eine Warnung ohne Handlungsempfehlung erzeugt lediglich Stress, keine Verhaltensänderung. Die Kopplung von Warnung und Ursache schafft eine kognitive Brücke zur konkreten Maßnahme. Gleichzeitig zeigt die Skizze, dass Warnung und Ursache im aktuellen Entwurf optisch durch Linien voneinander getrennt sind – ein Gestaltungsproblem, das in der heuristischen Evaluation (vgl. Abschnitt 3) als Befund identifiziert wurde.

### 2.4 Spartipps

[🖼️ HIER FOTO EINFÜGEN: 5. Spartipps]

Der Spartipps-Screen zeigt eine scrollbare Liste konkreter Wasserspartipps, die nach Relevanz sortiert sind. Jeder Tipp enthält eine kurze Handlungsanweisung und eine quantifizierte Einsparangabe, beispielsweise: *„Dusche um 2 Minuten verkürzen – spart ca. 20 Liter."*

Die Gestaltung folgt dem Prinzip der **Handlungsökonomie**: Jeder Tipp muss direkt anwendbar und sofort verständlich sein, ohne dass der Nutzende zusätzliche Recherche betreiben muss. Die Quantifizierung des Einsparpotenzials (*„spart ca. 20 Liter"*) stärkt die **Selbstwirksamkeitserwartung** (Bandura, 1977): Ramiz sieht, dass eine kleine, konkrete Verhaltensänderung einen messbaren Effekt hat. Dies ist ein zentrales Designelement, das sich aus der Fokusgruppe ableitet – T4 forderte explizit motivierende statt belehrende Ansätze. Die bewusst positive Formulierung (*„spart"* statt *„Sie verschwenden"*) vermeidet den von den Fokusgruppen-Teilnehmenden kritisierten „erhobenen Zeigefinger".

Die Sortierung nach Relevanz implementiert zudem das Konzept des **Nudging** (Thaler & Sunstein, 2008): Die wirksamsten und einfachsten Maßnahmen stehen oben und werden somit mit höherer Wahrscheinlichkeit gelesen und umgesetzt.

### 2.5 Profil & Einstellungen

[🖼️ HIER FOTO EINFÜGEN: 6. Profil]

Der Profil-Screen zeigt eine vertikale Liste von Menüpunkten: Haushaltsgröße, Wohnungstyp, Tagesziel, Benachrichtigungs-Einstellungen sowie einen Eintrag *„Über die App"*. Jeder Menüpunkt ist mit einem Pfeil-Symbol (>) versehen, das die Antippbarkeit signalisiert.

Die Platzierung sekundärer Einstellungen auf einem dedizierten Profil-Screen folgt dem Prinzip der **Progressive Disclosure** (Lidwell, Holden & Butler, 2010): Primäre Informationen (Verbrauch, Warnungen) werden sofort auf der Startseite angezeigt; sekundäre Informationen (Konfiguration, Haushaltsdaten) werden erst bei expliziter Navigation offengelegt. Dies reduziert die Komplexität der Hauptscreens und vermeidet kognitive Überfrachtung.

Die Verwendung von Pfeil-Symbolen (>) am rechten Rand jedes Listeneintrags nutzt **kulturelle Constraints** (Norman, 1988): In mobilen Betriebssystemen signalisiert ein nach rechts zeigender Pfeil universell, dass ein Tippen auf diesen Eintrag eine Unterseite öffnet. Ramiz muss diese Konvention nicht erlernen – sie entspricht dem **mentalen Modell**, das er aus seiner täglichen Smartphone-Nutzung mitbringt.

### 2.6 Navigationskonzept

[🖼️ HIER FOTO EINFÜGEN: Navigation (unten, alle Screens)]

Am unteren Bildschirmrand befindet sich auf jedem Screen eine permanente **Bottom-Navigation-Bar mit fünf Icons**: Home (Haus-Symbol), Statistik (Diagramm-Symbol), Vergleich (Personen-Symbol), Spartipps (Glühbirne-Symbol) und Profil (Zahnrad-Symbol). Der jeweils aktive Tab wird durch Unterstreichung hervorgehoben.

Die ergonomische Platzierung im unteren Bildschirmbereich erleichtert die einhändige Bedienung – ein entscheidender Faktor für die Nutzung im Alltag. Die Nutzung etablierter Symbole folgt dem Prinzip **„Recognition rather than recall"** (Nielsen, 1994, Heuristik 6). Die aktuelle Fünf-Tab-Navigation wurde auf Basis des Dot-Votings gewählt, das diese Funktionen als die relevantesten identifizierte. Allerdings ergibt sich aus dem **Hick'schen Gesetz** (Hick, 1952) ein Spannungsfeld: Die Reaktionszeit bei Auswahlentscheidungen steigt logarithmisch mit der Anzahl der Optionen (*RT = a + b · log₂(n)*). Ob fünf Tabs die kognitive Belastung im Alltag übermäßig erhöhen, wurde in der heuristischen Evaluation (vgl. Abschnitt 3) überprüft.

Zusätzlich befindet sich auf jedem Screen oben rechts ein **Glocken-Symbol** für den Zugriff auf den Warnungen-Screen. Dieses Symbol ist ein permanenter Shortcut, der unabhängig von der Tab-Navigation auf jeder Seite verfügbar ist.

### 2.7 Beispielhafter Use Case

Ramiz ist 23 Jahre alt, Student und lebt in einer Zweier-WG in Dresden. Er hat die App vor einer Woche installiert und im Onboarding seinen Haushalt konfiguriert. Es ist ein Dienstagmittag. Ramiz bemerkt auf seinem Smartphone eine Push-Benachrichtigung der App: *„Verbrauchswarnung – Ihr Verbrauch liegt heute +20 Liter über gestern."* Er tippt auf die Benachrichtigung, die App öffnet sich auf dem **Warnungen-Screen** (Screen 4). Dort sieht er die Warnung im Detail: Sein heutiger Verbrauch übersteigt den gestrigen um 20 Liter, als mögliche Ursache wird eine lange Dusche genannt. Ramiz möchte den Kontext besser verstehen und navigiert zur **Startseite** (Screen 1). Dort zeigt der kreisförmige Fortschrittsanzeiger *„42 L von 50 L"* – er hat sein Tagesziel fast erreicht, obwohl es erst Mittag ist. Um den Trend der letzten Tage zu überprüfen, wechselt er zum **Statistik-Screen** (Screen 2). Das Liniendiagramm zeigt einen deutlichen Anstieg am heutigen Tag. Ramiz erkennt, dass sein Verbrauch in den letzten drei Tagen stetig gestiegen ist. Motiviert, gegenzusteuern, navigiert er zum **Spartipps-Screen** (Screen 5). Dort findet er den Tipp *„Dusche um 2 Minuten verkürzen – spart ca. 20 Liter"*. Da exakt 20 Liter sein Delta ausmachten, nimmt er sich vor, die Duschzeit am nächsten Morgen bewusst zu reduzieren. Der gesamte Interaktionsfluss – vom Push über die Warnung, die Analyse bis zum konkreten Tipp – dauert weniger als 30 Sekunden und erfordert lediglich vier Taps.

---

## 3. Heuristische Evaluation

Die im vorherigen Kapitel dargestellte Prototypvariante wurde im Rahmen einer heuristischen Evaluation untersucht, um frühzeitig Gebrauchstauglichkeitsprobleme zu identifizieren und Gestaltungshinweise für die weitere Entwicklung abzuleiten. Als Bewertungsrahmen dienten die zehn Usability-Heuristiken nach Nielsen (1994), da sie sich insbesondere bei frühen, papierbasierten Prototypen bewährt haben.

### 3.1 Vorgehen und Evaluierende

Die Evaluation wurde am **11.06.2026** durch den Evaluator **Malte** durchgeführt. Malte ist Studierender der Informatik mit Grundkenntnissen in Usability-Engineering und übernahm die Bewertung des Papierprototyps anhand der zehn Nielsen-Heuristiken. Die Dauer der Evaluation betrug **ca. 20 Minuten**, gefolgt von einer kurzen strukturierten Nachbesprechung. Das Vorgehen war explorativ: Malte navigierte selbstständig durch die sechs Screens, identifizierte potenzielle Usability-Probleme und ordnete diese den jeweiligen Heuristiken zu.

### 3.2 Zentrale Befunde der Evaluation

Im Rahmen der heuristischen Analyse wurden insbesondere folgende Probleme identifiziert:

**Heuristik 4 – Konsistenz und Standards**

Der Evaluator identifizierte eine **inkonsistente Verwendung von Warnsymbolen**: Auf einigen Screens wurde für den Zugriff auf Warnungen ein Glocken-Symbol verwendet, auf dem Warnungen-Screen selbst jedoch ein Ausrufezeichen. Diese Inkonsistenz widerspricht dem Prinzip, dass identische Funktionen stets durch identische visuelle Marker repräsentiert werden müssen. Zudem kritisierte Malte, dass auf dem Warnungen-Screen die eigentliche **Warnung und ihre vermutliche Ursache** (z. B. *„Lange Dusche"*) optisch durch Trennlinien und separate Boxen voneinander getrennt waren. Dies zerreißt den semantischen Zusammenhang zwischen Auslöser und Konsequenz und erschwert das unmittelbare Verständnis der Meldung.

**Heuristik 7 – Flexibilität und Effizienz der Nutzung**

Dieser Bereich wies die gravierendsten architektonischen Ineffizienzen auf. Malte dokumentierte mehrere Befunde:

1. **Redundante Texte:** Auf dem Warnungen-Screen wurde die Information *„als gestern"* in leicht variierter Formulierung mehrfach wiederholt (*„Heute höherer Verbrauch als gestern"* und *„+20 Liter mehr als gestern"*). Dies widerspricht dem Prinzip der Informationseffizienz.
2. **Redundante Buttons:** Der Button *„Tipps anzeigen"* wiederholte sich bei Vorliegen mehrerer Warnungen jeweils untereinander, was zu visueller Überfrachtung führte.
3. **Ineffiziente Tab-Aufteilung:** Die Trennung von **„Statistik"** und **„Vergleich"** in zwei separate Screens mit eigenen Tabs in der Hauptnavigation erzeugte **unnötige Klicks und Reibung**. Um von der eigenen Verbrauchskurve zum sozialen Vergleich zu wechseln, musste Ramiz einen vollständigen Tab-Wechsel durchführen – obwohl beide Informationen thematisch eng zusammengehören und den gleichen Kontext bedienen (die eigene Leistung einordnen).

**Heuristik 8 – Ästhetisches und minimalistisches Design**

Die unter Heuristik 7 genannten Redundanzen (wiederholte Texte, mehrfache „Tipps anzeigen"-Buttons) verletzten auch das Prinzip des minimalistischen Designs. Der Evaluator merkte jedoch an, dass diese Redundanzen die App nicht grundsätzlich unbenutzbar machten: *„Nun aber, es macht die App nicht weniger nutzbar."* Dennoch sollte das Interface aus ästhetischen Gründen gestrafft werden, um kognitives Rauschen zu minimieren.

### 3.3 Konsequenzen für das Re-Design (Belegarbeit 3)

Auf Basis der Rückmeldungen aus der heuristischen Evaluation werden für den digitalen High-Fidelity-Prototyp (Belegarbeit 3) mehrere gezielte Anpassungen vorgenommen:

1. **Reduktion der Navigation von 5 auf 4 Tabs:** Die wichtigste strukturelle Konsequenz ist die **Integration von „Vergleich" in den „Statistik"-Screen**. Statt zwei separater Screens wird der soziale Vergleich als zweiter Bereich innerhalb der Statistik-Seite dargestellt (z. B. als scrollbarer Bereich unterhalb des Liniendiagramms oder als umschaltbare Ansicht). Dies reduziert die Hauptnavigation auf vier Elemente – **[Home] | [Statistik] | [Spartipps] | [Profil]** – und eliminiert die von Malte kritisierten unnötigen Tab-Wechsel. Die Reduktion ist zugleich eine konsequente Anwendung des Hick'schen Gesetzes: Vier statt fünf Optionen senken die kognitive Entscheidungszeit bei jedem Navigationstap messbar.
2. **Optische Zusammenfassung der Warnungen:** Warnung und Ursache werden im digitalen Prototyp in einer einzigen, visuell geschlossenen UI-Card dargestellt. Die redundanten Texte werden zu einem einzigen Satz konsolidiert, in dem die Kernzahl (+20 Liter) typografisch hervorgehoben wird. Das Warnsymbol wird einheitlich als Ausrufezeichen standardisiert.
3. **Bereinigung redundanter Elemente:** Die sich wiederholenden *„Tipps anzeigen"*-Buttons werden durch einen einzigen, global platzierten Verweis auf die Spartipps ersetzt. Überflüssige Textdopplungen (*„als gestern"*) werden konsequent eliminiert.
4. **Integration der Warnungen in die Tab-Navigation:** Die Warnungen, die bisher nur über das Glocken-Symbol oben rechts erreichbar waren, werden als Bestandteil des Home-Screens oder als dedizierter Tab (anstelle des entfallenden „Vergleich"-Tabs) in die Hauptnavigation aufgenommen. Die finale Entscheidung hierüber wird im Rahmen der Belegarbeit 3 auf Basis von Nutzertests getroffen.

Diese Anpassungen führen insgesamt dazu, dass der digitale Prototyp konsistenter, schlanker und näher an realistisch umsetzbaren Interaktionsmustern orientiert sein wird.

---

## 4. Vergleich der Papierprototypen

Neben dem im vorherigen Kapitel beschriebenen Dashboard-Prototyp wurde ein zweiter Prototyp entwickelt und evaluiert, der einem **gamifizierten Paradigma** folgte. In diesem Alternativentwurf zeigte der Startbildschirm einen handgezeichneten *„virtuellen Garten"*: Pflanzen wuchsen bei niedrigem Wasserverbrauch und welkten bei hohem Verbrauch. Benachrichtigungen waren als *„Gärtner-Aufgaben"* formuliert, Spartipps als freischaltbare Belohnungen hinter Fortschrittszielen verborgen.

Die heuristische Evaluation dieses Alternativprototyps offenbarte ein fundamentales Problem hinsichtlich der **Sichtbarkeit des Systemstatus** (Nielsen, 1994, Heuristik 1): Die quantitativen Kerninformationen – der absolute Verbrauch in Litern, das prozentuale Verhältnis zum Tagesziel – wurden zugunsten der Pflanzen-Metapher verdeckt. Der Evaluator Malte formulierte dies prägnant: Die Pflanzen-Visualisierung macht das Interface visuell ansprechend, entzieht dem Nutzenden aber die Substanz, die er für eine informierte Verhaltensänderung benötigt. Diese Bewertung deckt sich mit der in Belegaufgabe 1 dokumentierten Erkenntnis, dass die Übersetzung von Verbrauchsdaten in abstrakte ökologische Metriken von Nutzenden als am wenigsten nutzbar bewertet wird.

Der gamifizierte Prototyp wurde daher verworfen. Die Entscheidung zugunsten des datengetriebenen Dashboard-Paradigmas bestätigte zugleich die Strategie, Gamification-Elemente (Challenges, Bonusprogramm) nicht als eigenständiges UI-Paradigma einzusetzen, sondern als optionale, sekundäre Funktionen innerhalb des Profil-Bereichs zu integrieren – eine Lösung, die den Unterhaltungswert für motivierte Nutzende erhält, ohne die informative Kernfunktion der App zu beeinträchtigen.

---

## Literaturverzeichnis

Bandura, A. (1977). Self-efficacy: Toward a unifying theory of behavioral change. *Psychological Review, 84*(2), 191–215.

Festinger, L. (1954). A theory of social comparison processes. *Human Relations, 7*(2), 117–140.

Froehlich, J., Findlater, L., & Landay, J. A. (2010). The design of eco-feedback technology. *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '10)*, 1999–2008.

Hick, W. E. (1952). On the rate of gain of information. *Quarterly Journal of Experimental Psychology, 4*(1), 11–26.

ISO. (2019). *ISO 9241-210:2019 – Ergonomics of human-system interaction – Part 210: Human-centred design for interactive systems*. International Organization for Standardization.

ISO. (2020). *ISO 9241-110:2020 – Ergonomics of human-system interaction – Part 110: Interaction principles*. International Organization for Standardization.

Lidwell, W., Holden, K., & Butler, J. (2010). *Universal Principles of Design* (Revised ed.). Rockport Publishers.

Nielsen, J. (1994). *Usability Engineering*. Academic Press.

Norman, D. A. (1988). *The Design of Everyday Things*. Basic Books.

Rettig, M. (1994). Prototyping for tiny fingers. *Communications of the ACM, 37*(4), 21–27.

Snyder, C. (2003). *Paper Prototyping: The Fast and Easy Way to Design and Refine User Interfaces*. Morgan Kaufmann.

Thaler, R. H., & Sunstein, C. R. (2008). *Nudge: Improving Decisions about Health, Wealth, and Happiness*. Yale University Press.

Ware, C. (2012). *Information Visualization: Perception for Design* (3rd ed.). Morgan Kaufmann.

Wertheimer, M. (1923). Untersuchungen zur Lehre von der Gestalt II. *Psychologische Forschung, 4*(1), 301–350.

Yun, R. J., Aziz, A., & Lasternas, B. (2015). Design implications for the presentation of eco-feedback data. *Archives of Design Research, 28*(3), 15–28.
