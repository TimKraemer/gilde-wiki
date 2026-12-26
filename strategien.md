# Strategien

[Wiki](README.md)

Diese Seite enthält Empfehlungen, keine Spielregeln. Sie folgen aus den Regeln und Preisen der anderen Seiten. Ausprobiert in langen Partien ist nur, was als gemessen gekennzeichnet ist.

## Was herstellen

Gewinn je Arbeitsstunde eines Lehrlings zum Grundpreis, Zutaten zugekauft, ohne Lohn. Alle Waren stehen in der [Tabelle](tabellen/waren.md).

| Beruf | Stufe 1 | Stufe 2 | Stufe 3 |
| --- | --- | --- | --- |
| Schmied | Rapier 42 | Großschwert 60 | Goldkette 58 |
| Tischler | Schutzkreuz 49 | Kamm 63 | Armbrust 56 |
| Steinmetz | Steinkreisel 39 | Schiefertafel 68 | Diamant 60 |
| Prediger | Gedicht 59 | Brief aus Rom 52 | Über Talente II 62 |
| Parfümeur | Gift-Dolch 46 | Moschusduft 57 | Schattendolch 57 |
| Alchimist | Bombe 45 | Topf-Granate 59 | Unkendung 48 |
| Wirt | Dünnbier 48 | Starkbier 44 | Schädelbrand 80 |
| Totengräber | Schädelkerze 36 | Pulver des dunklen Verfalls 49 | Nekromantenrobe 60 |
| Gaukler | Weidenrute 34 | Hypnosependel 44 | Voodoopuppe 53 |
| Schneider | Wollumhang 33 | Waffenrock 41 | Zauberhut 68 |

Die Zahl gilt für die ersten Stücke am Tag. Wie viel die Stadt abnimmt, begrenzt teure Waren stärker als billige. Halbzeug wie Beschlag oder Leder fehlt hier, weil es nur Handwerker kaufen.

## Richtig verkaufen

**Lieber eine volle Fuhre als viele kleine.** Der Preis ändert sich nicht, während ein Karren ablädt, alle Stücke gehen zum selben Preis weg. Liegt die Ware danach im Markt, fällt der Preis für die nächste Fuhre desselben Tages.

Gemessen am Markt des Regelkerns, 400 Einwohner, 40 Märkte zu je 100 Tagen, ohne Konkurrenz. Erlös je Stück in Prozent des Grundpreises, der Abschlag von 10 % ist schon abgezogen:

| Stück am Tag | Silberring, eine Fuhre | vier Fuhren | Großschwert, eine Fuhre | vier Fuhren |
| ---: | ---: | ---: | ---: | ---: |
| 2 | 116 % | 114 % | 110 % | 109 % |
| 4 | 115 % | 111 % | 110 % | 106 % |
| 8 | 110 % | 89 % | 107 % | 79 % |
| 16 | 94 % | 70 % | 74 % | 38 % |

Bis etwa acht Stück je Ware und Tag kostet eine einzelne Fuhre also kaum etwas. Darüber lohnt eine zweite Ware mehr als noch mehr von der ersten. In größeren Städten liegen die Grenzen höher, denn der Bedarf wächst mit den Einwohnern. Nachrechnen lässt es sich mit `kern/examples/absatz.rs`.

**Leere Märkte beliefern.** Fehlt eine Ware ganz, steigt ihre Nachfrage jede Stunde, bis auf das Dreifache.

**Rohstoffe auf Vorrat kaufen, wenn sie billig sind.** Einmal je Runde kann eine Ware auf den halben Preis fallen. Die Chance dafür ist 25 %.

## Die ersten Runden

1. Zum Start gibt es einen Lehrling und Zutaten für 500 Taler, beim Tischler für 750. Erst die herstellen und verkaufen, dann weitere Leute einstellen. Ein Lehrling kostet beim Einstellen 168 und danach 56 je Runde.
2. Beide Arbeitsplätze besetzen. Bei 40 Talern Gewinn je Stunde hat ein Lehrling seinen Lohn nach anderthalb Stunden verdient.
3. Günstige Einrichtung mit Produktivitätsbonus kaufen, beim Schmied etwa den Wasserbottich für 150.
4. Früh heiraten, siehe unten.
5. Bei 10.000 Vermögen das Bürgerrecht für 500 kaufen und sich um ein unteres Amt bewerben. Der Sold beginnt bei 500 im Jahr.
6. Nach vier Jahren Lehrlinge befördern. Gesellen kosten doppelt so viel Lohn und schaffen 30 % mehr.

Für den Ausbau auf Stufe 2 braucht ihr den dritten Meistergrad. Jeder Grad kostet 4 Aktionspunkte und kommt nach vier Jahren im alten. Wer die Grade sofort annimmt, kann früher ausbauen.

## Gesellen lohnen sich nicht immer

Ein Geselle kostet 56 Taler mehr und bringt 30 % mehr Ware. Das trägt sich, sobald ein Lehrling an dem Platz mehr als 187 Taler am Tag erwirtschaftet, denn 30 % davon sind 56. Bei zwölf Stunden Arbeit sind das knapp 16 Taler je Stunde. Fast alle Waren liegen darüber, solange die Stadt sie abnimmt.

## Gunst heben

Angezeigt werden 0 bis 100 %. Zehn Punkte sind rund 4 %.

| Weg | Wirkung | Kosten |
| --- | --- | --- |
| Stammtisch | +3 Punkte bei jedem am Tisch, jeden Abend | rund 538 Taler, keine Aktionspunkte |
| Bestechen | nach Betrag und Vermögen, sofort | Geld, strafbar je nach Gesetz |
| Schmuck tragen | +7 bis +15 % bei Ämtern bestimmter Stufen, meist drei Runden | ein Gegenstand |
| Gedicht | +25 Punkte beim anderen Geschlecht | ein Gegenstand |
| Knochenarmreif | +25 Punkte beim gleichen Geschlecht | ein Gegenstand |
| Moschusduft | +20 Punkte bei drei Personen des anderen Geschlechts, eine davon mit Amt | ein Gegenstand, strafbar bei Parfumverbot |
| Spende an die Kirche | Pfarrer, dazu ein Fünftel bei allen Gleichgläubigen | mindestens 1 % beider Vermögen |
| Ehrerbietung | +5 Punkte je Aktionspunkt | nur Gaukler mit Ältestenwagen |

Gedicht und Knochenarmreif kosten auf dem Markt zusammen meist weniger als ein Abend am Stammtisch und wirken bei einer bestimmten Person achtmal so stark. Der Stammtisch lohnt sich, wenn alle Gäste zählen.

Schmuck wirkt nur bei den passenden Amtsstufen, siehe [Gegenstände](gegenstaende.md#ansehen). Vor einer Wahl zählt die Kammer, die abstimmt. Wen ihr überzeugen müsst, steht unter [Wahl](politik.md#bewerbung-und-wahl).

## Die Familie sichern

Die meisten Figuren sterben zwischen 39 und 55, und ein Erbe muss zwölf sein. Ein Kind, das nach eurem 27. Lebensjahr kommt, ist also vielleicht noch zu jung, wenn ihr mit 39 sterbt. Weil eine Werbung 2 bis 15 Jahre dauert, solltet ihr sie in den ersten Runden beginnen. Geschenke verkürzen sie um bis zu drei Jahre je Runde.

Mehrere Kinder sind die beste Versicherung. Frauen bekommen bis 38 Kinder, ein jüngerer Mann hilft einer älteren Frau also nicht.

## Aktionspunkte einteilen

Vier Punkte kommen je Runde, höchstens 50 lassen sich ansparen. Die ersten Sterne eines Talents sind billig, ein bis zwei Punkte je Übung, der sechste kostet zwölf. Früh breit üben bringt deshalb je Punkt am meisten. Für Handwerkskunst und Verhandeln braucht ihr keinen Raum, für die anderen drei Talente einen für 1.500 Taler.

- Handwerker: Handwerkskunst (schneller) und Verhandeln (mehr Erlös).
- Politiker: Rhetorik, sie zählt bei Absetzung und vor Gericht.
- Diebe, Gaukler, Räuber: Bei Nacht und Nebel, der Ertrag steigt stark damit.

## Straßenberufe

Dieb: Der Taschendiebstahl hat kein Risiko, niemand wird dabei gefasst. Sein Ertrag wächst mit dem Talent der Leute von 4 bis 6 auf 28 bis 138 Taler je Griff. Einbrüche ohne vorheriges Ausspähen gelingen praktisch nie.

Räuber: Ein Raubüberfall auf ein Gebäude gelingt sicher, wenn keine Streife in der Nähe ist und kein Schutzgeld läuft. Er lohnt sich bei reichen Opfern, denn die Beute ist ein Anteil am Vermögen.

Gardist: Der Sold einer Streife deckt mit ungeübten Leuten die Löhne nicht. In Testpartien machten Wache und Räuber am Computer Verlust. Übt Nacht und Nebel, bevor ihr viele Söldner einstellt.
