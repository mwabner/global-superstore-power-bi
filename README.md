# Global Superstore mit Power BI

> **English summary:** Team project (4 people) from my Power BI training: sales and profitability analysis of the Global Superstore dataset (2011–2014, 51,290 order lines) with Power Query, a star schema, DAX measures and three report pages. Key finding: order lines with more than 30 % discount account for 87.8 % of all losses. Data quality issues and limits are documented openly. Report, presentation and documentation are included.


Analyse der Geschäftsentwicklung und Profitabilität historischer Handelsdaten von 2011 bis 2014. Das Abschlussprojekt entstand als Gruppenarbeit im Rahmen einer Fortbildung.

## Auf einen Blick

| | |
|---|---|
| **Kontext** | Abschlussprojekt der Power-BI-Module meiner Weiterbildung „Microsoft Power BI & KI-Integrationsmanagement (IHK)“, Abgabestand 28.10.2026 |
| **Team** | vier Personen, alle Schritte gemeinsam erarbeitet |
| **Werkzeuge** | Microsoft Excel, Power Query, Power BI Desktop, DAX |
| **Daten** | Global Superstore (Kaggle), 51.290 Bestellpositionen, 2011–2014 |
| **Ergebnis** | drei Berichtsseiten, Präsentation, Projektdokumentation |

## Fragestellung

Wie entwickeln sich Umsatz und Gewinn? Welche Produktbereiche und Rabattklassen fallen durch geringe Profitabilität auf? Ziel ist, konkrete Prüfaufträge für eine Geschäftsleitung abzuleiten.

## Umsetzung

Das Projekt umfasst Datenaufbereitung mit Excel und Power Query, ein Sternschema mit zentraler Faktentabelle und Dimensionstabellen, eine DAX-Datumstabelle sowie Measures für Umsatz, Gewinn, Marge, Vorjahresvergleich und Verlustpositionen.

Drei Power-BI-Berichtsseiten behandeln Geschäftsentwicklung, Produktanalyse sowie Rabatte und Handlungsfelder. Eine Präsentation erläutert die Ergebnisse und ihre Grenzen.

## Ergebnisse

| Kennzahl | Ergebnis |
|---|---:|
| Verkaufspositionen | 51.290 |
| Umsatz | 12.642.501,91 USD |
| Gewinn laut Datensatz | 1.467.457,29 USD |
| Gewinnmarge | 11,61 % |
| Positionen mit negativem Gewinn | 12.544 beziehungsweise 24,46 % |
| Summe negativer Gewinne als positiver Verlustbetrag | 920.646,16 USD |

Positionen mit mehr als 30 % Rabatt bündeln 87,78 % des Verlustbetrags. Dies ist ein beobachteter Zusammenhang und kein Kausalnachweis. Der Verlustbetrag ist bereits im Gesamtgewinn verrechnet und stellt kein garantiert realisierbares Einsparpotenzial dar.

Die Unterkategorie Tables erzielt in der Excel-Quelle einen Gewinn von −64.083,39 USD bei einer Marge von −8,46 %. Preise, Einkaufskosten und Rabattgestaltung sind deshalb sinnvolle Gegenstände weiterer Prüfungen.

## Datenqualität und Grenzen

Die zentrale Summenprüfung gegen die bereitgestellte Excel-Datei bestätigt die oben genannten Werte. Sie ersetzt keine Prüfung sämtlicher Beziehungen und Filter im Power-BI-Modell.

Nach Angaben des Projektteams wurden die Zuordnungsabweichungen im weiteren Projektverlauf auf 60 verbleibende Verkaufspositionen reduziert. Diese Fälle beruhen auf Fehlern in den Ausgangsdaten und wurden bewusst beibehalten. Bei der Interpretation betroffener Detailauswertungen ist diese Datenbegrenzung zu berücksichtigen.

Das Projektteam hat die bereitgestellten Dateien als endgültigen Abgabestand bestätigt. Die Angabe von 60 verbleibenden Positionen stammt vom Projektteam. Der direkte technische Vergleich der bereitgestellten PBIX mit Excel ergab höhere Abweichungszahlen; die unterschiedlichen Zählweisen sind hier nicht abschließend abgeglichen.

Auch die Quelle enthält mehrdeutige Schlüssel. Product ID zusammen mit Market ergibt nicht durchgehend einen eindeutigen Produktnamen. Order ID zusammen mit Market ergibt nicht durchgehend einen eindeutigen Kunden und ein eindeutiges Bestelldatum. Vor Beziehungen und Duplikatbereinigung muss die fachliche Bedeutung dieser Fälle geklärt werden. Unterschiedliche Bestellpositionen dürfen nicht pauschal entfernt werden.

Die Retourentabelle enthält Kennzeichnungen, aber keine Beträge. Sie erlaubt keine unmittelbare Verrechnung separater Stornobuchungen. Ein belastbares Retourenkonzept bleibt zu dokumentieren.

## Was ich dabei gelernt habe

Global Superstore war mein erstes vollständiges Power-BI-Projekt. Die größte Erkenntnis: Die meiste Arbeit steckt nicht im Bericht, sondern in den Daten davor.

- **Daten erst verstehen, dann bereinigen.** Stornobuchungen standen als positive Beträge im Datensatz, und die Retourentabelle enthielt keine Beträge. Eine einfache Duplikatbereinigung hätte echte Bestellpositionen entfernen können. Solche Entscheidungen müssen begründet und dokumentiert werden.
- **Schlüssel sind nicht automatisch eindeutig.** Produkt- und Bestellnummern waren nur zusammen mit dem Markt halbwegs eindeutig. Ein sauberes Sternschema setzt voraus, diese Fälle vorher zu klären.
- **Zahlen gegen die Quelle prüfen.** Wir haben die Ergebnisse im Bericht mit der Excel-Quelle abgeglichen. Verbleibende Abweichungen haben wir offen benannt, statt sie zu verstecken.
- **Zusammenhang ist nicht Ursache.** Dass hohe Rabatte fast 88 % der Verluste bündeln, ist ein Hinweis für weitere Prüfungen, kein Beweis.

Beim nächsten Projekt würde ich die Datenqualität noch vor dem Modell vollständig in Power Query prüfen und dokumentieren.

## Zusammenarbeit und persönlicher Beitrag

Das Projekt entstand in einem vierköpfigen Team. Wir haben sämtliche Projektschritte gemeinsam umgesetzt. Ich war an der Datenaufbereitung, der Modellierung des Sternschemas, der Erstellung der DAX-Kennzahlen, der Gestaltung der Power-BI-Berichte sowie der Analyse, Dokumentation und Präsentation beteiligt. Die Ergebnisse sind gemeinsame Teamleistungen.

## Datenquelle

Global Superstore, bereitgestellt von shekpaul auf Kaggle:
https://www.kaggle.com/datasets/shekpaul/global-superstore

Die Excel-Rohdaten liegen nicht in diesem Repository; sie sind über den Link bei Kaggle abrufbar. Auf der Kaggle-Seite ist keine Lizenz angegeben – der Datensatz ist ein weit verbreiteter Übungsdatensatz. Der Power-BI-Bericht enthält die für die Auswertung importierten Daten.

## Einblicke in den Bericht

Die folgenden Originalabbildungen stammen aus der Projektdokumentation. Sie zeigen den dokumentierten Projektstand mit den bekannten Modellgrenzen des bereitgestellten Dateistands.

### Geschäftsentwicklung

![Geschäftsentwicklung](images/geschaeftsentwicklung.png)

### Produktanalyse

![Produktanalyse](images/produktanalyse.png)

Bei der Interpretation des Produktnamen-Rankings sind die dokumentierten Zuordnungsabweichungen zu berücksichtigen.

### Rabatte und Handlungsfelder

![Rabatte](images/rabatte.png)

### Datenmodell

![Datenmodell](images/datenmodell.png)

## Bericht öffnen

Die `.pbix`-Datei lässt sich mit dem kostenlosen **Power BI Desktop** (Windows, Microsoft Store) öffnen. Auf dem Mac geht das nur über eine Windows-Umgebung; einen Eindruck geben die Abbildungen oben und die Präsentation.

## Projektdateien zum Herunterladen

- [Power-BI-Bericht (.pbix)](powerbi/Global-Superstore-final.pbix)
- [Abschlusspräsentation (.pptx)](praesentation/Global-Superstore-final.pptx)
- [Projektdokumentation (.docx)](dokumentation/Dokumentation.docx)

Die Dateien wurden vom Projektteam als endgültiger Abgabestand bestätigt und unverändert übernommen.

## Nutzung

Dieses Repository zeigt eine Lern- und Teamarbeit. Die Rechte an Bericht, Präsentation und Dokumentation liegen beim Projektteam; die Inhalte dürfen zum Ansehen und Lernen genutzt werden. Die Daten unterliegen den Bedingungen der Kaggle-Quelle.
