## Präsentations-Must-Haves

* Welche Features soll unser Projekt am Ende haben?
    * Graph
    * Karte
    * Newsliste
    * Tagcloud
* Welche Zwischenziele sind nötig, um unsere Forschungsfrage zu beantworten?
    * Foschungsfrage:
        Wie verändert sich das Interesse der Bevölkerung?
    * Zwischenziele:
        * Daten gesammelt
        * Daten analysieren, bereinigen und einbetten
        * Steuerung der Timeline
        * Layout der Teilfeatures
        * Feinschliff :)
* Welche Art der Visualisierung möchten wir nutzen, um unsere Ideen passend umzusetzen?
    * Graph
    * Text
    * Zeitleiste
    * Heat Map -> Das von beiden anzeigen mit mehr Suchen; evtl. mit switch
    * Corona-"Bubbles"
    * Wordcloud of the most related Entry in our dataset
    * newspaper Stil der Visualisierung


* Welche Interaktionskomponenten möchten wir implementieren?
    * Zeitcontroller: Verschiebbarer Balken über dem Graph, mit dem der Zeitabschnitt gewählt wird.
    * Drop-Down Menü für Tags: Möglichkeit, mehrere Tags auszuwählen
    * Links: Aufrufen von Zeitungsartikeln
* Welche Elemente sind (a) essentiell, (b) nice-to-have und (c) nicht geplant?
    * Essentiell
        * Graph
        * Zeitcontroller
        * Drop-Down
        * Artikelansicht: Headline, Links
        * Map
    * Nice-to-have
        * Anklickbare Bundesländer mit Bundeslanddetailansicht mit konkreten Z
        * Graph und Zeitcontroller zusammen integrieren
        * Zeitungstheme ausbauen
        * mehr google Tags
        * nur 2020 bzw nur 2019 auswahl
    * Nicht geplant
        * Kleinansichten der Artikel


## Internen Milestones und Arbeitspakete sowie die vorgegebenen Milestones

**Gruppe Treffen Termin: Donnerstags um 18:30 Uhr**

* Daten Sammlung Frist: eine Woche bis 05.12 
* erste Implementierungen (grundgrüst layout, Karte und steuerung) + Daten bereinigen: 16.12
* Fertiges Visualisierungskonzept, erste Implementierung (3. präsi): 16.12.
* weitere Implementierungen (graph, karte erweiterungen (icon, farben etc), weitere must haves): 13.1.
* Steuerung 
* Minimal Viable Product. 13.1
* letzte Implementierungen: Feinschliff: 27.1.
* Release Candidate: 27.1.

**Arbeitsaufteilung:**
* Artikel, Data Mining: Sebastian
* Google Trends: Sophia, Laura
* Corona: Pauline, Yü
* Steuerung + Layout: Sebastian, 
* Map: Sophia(einfärbung) (pauline icon)
* Wordcloud: Yü
* Graph (Erste Implementierung: 11.12-13.12, danach ab 23.12): Laura



2. Welche Tags?

Top 10:
corona, 
klopapier,
bill gates,
zoom,
homeworkout,
bananenbrot,
querdenken,
alkohol,
maske,
drosten

Top 11-20:
baumarkt,
oktoberfest,
attila Hildmann,
netflix,
kneipentour,
söder,
desinfektionsmittel,
merkel,
onlinesemester,
BER


corona regeln,
merkel,
bundesliga,
wirecard,
grünes gewölbe,
spacex,
dax,
black lives matter,
institutioneller rassismus,
ber,
polizei,
demo,
querdenken,
attila hildmann,
wasserwerfer,
polizeigewalt,
amazon, 
bill gates, 
maske, 
desinfektionsmittel, 
alkohol, 
homeworkout
netflix, 
klopapier
therapie
baumarkt
urlaub, 
kneipentour 
zoom
oktoberfest
animal crossing
among us
tiger king

bananenbrot
garten
sport




3. Welcher Zeitraum?
2019 und 2020
4. Welche Datenstrukturen?
Artikel (Datum, Beliebtheit,Headline,Link, Tag) Google trends (für Deutschland gesamt + für jedes Bundesland einzeln), Corona Daten (Fallzahlen pro Bundesland pro Woche, sonst pro Monat)
5. Größe der Zeitabschnitte?
Woche 
6. Arbeitspakete verteilen
Siehe oben