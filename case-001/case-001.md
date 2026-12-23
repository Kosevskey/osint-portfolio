# CASE-001 – British Library Cyber Incident

## 1. Ermittlungsauftrag
Die Untersuchung behandelt den schwerwiegenden Cyberangriff auf die British Library im Oktober 2023. Das Ziel ist es, den Vorfall basierend auf öffentlich zugänglichen Informationen nachvollziehbar zu rekonstruieren, sodass die zeitliche Reihenfolge der Ereignisse dargelegt wird, und strukturiert im folgenden Bericht zusammenzufassen.

## 2. Untersuchungsumfang
Die Untersuchung beinhaltet die chronologische Reihenfolge des Ablaufs, wie genau der Angriff die British Library schädigte und wie die Täter vorgegangen sind. Nicht Gegenstand der Untersuchung sind Spekulationen auf das Motiv der Täter.
Zur Recherche dürfen rechtmäßig öffentlich zugängliche Quellen aus dem Internet oder andere öffentliche Quellen, wie z.B. Zeitungsartikel verwendet werden. Nicht dazu gehören aktive Scans, kompromittierte Daten (Leaks) und Befragung von Privatpersonen.

## 3. Ermittlungsfragen

1. Welche Gruppe oder welcher Akteur führte die Attacke durch?
2. Was machte den Angriff überhaupt möglich?
3. Wurden sensible Daten kompromittiert?
4. Welche Folgen hat der Angriff bis heute (07.12.2026) auf die British Library?
5. Wie sah der zeitliche Ablauf des Angriffs aus?

## 4. Hypothesen

### H1 - Möglicher Angriffsweg
**Hypothese:** Die Angreifer verschafften sich durch kompromittierte Zugangsdaten eines Mitarbeiters unbefugten Zugriff zur IT-Infrastruktur der British Library.
**Begründung:** Gestohlene oder anderweitig kompromittierte Zugangsdaten sind ein bekannter möglicher Eintrittsweg bei Cyberangriffen. Das macht diese Erklärung plausibel, bestätigt sie aber nicht für diesen Fall.
**Wie könnte ich sie überprüfen?**
Ich suche nach offiziellen Untersuchungsberichten der British Library oder glaubwürdigen Sicherheitsanalysen, die Aussagen über den ursprünglichen Zugangsweg enthalten.
**Was könnte sie widerlegen?**
Ein belastbarer Untersuchungsbericht, der einen anderen initialen Zugangsweg nachweist und die Verwendung kompromittierter Mitarbeiterzugänge als Eintrittsweg ausschließt
**Status:** Ungeprüft

### H2 - Ransomware
**Hypothese:** Die Angreifer installierten Ransomware im System, welche den laufenden Betrieb unterbrach.
**Begründung:** Ransomware-Deployment ist eine bekannte Angriffsart und kann schwerwiegende Folgen mit sich bringen, dadurch wäre die Erklärung für den Fall plausibel.
**Wie könnte ich sie überprüfen?** 
Suchen nach Untersuchungsberichten oder offiziellen Statements, die über die Art des Cyberangriffs berichten.
**Wie könnte ich sie widerlegen?**
Ein belastbarer Bericht, der eine andere Angriffsart nachweist und den Einsatz von Ransomware belegbar ausschließt.

### H3 - Unentdeckte Aktivitäten
**Hypothese:** Die Angreifer befanden sich schon mindestens 14 Tage im System bevor es erkannt wurde.
**Begründung:** Oft verhalten sich Angreifer zunächst unauffällig und werden dadurch zu spät entdeckt.
**Wie könnte ich sie überprüfen?** 
Incident-Reports mit beweisbaren Datumsangaben und belastbare Berichte, zu welchem Datum bspw. Zugangsdaten kompromittiert wurden. Logs untersuchen, diese beweisen alleine nichts aber können Hinweise enthalten wo genauer hingeschaut werden sollte.
**Wie könnte ich sie widerlegen?**
Berichte die nachweisen, dass zwischen einem nachgewiesenen Systemeintritt und wann dieser entdeckt wurde, nur einige Tage oder Stunden liegen.

## 5. Quellenregister

### S01 – [British Library cyber incident review]

- Herausgeber: British Library
- Veröffentlichungsdatum: 8. März 2024
- URL: https://cdn.sanity.io/files/v5dwkion/production/99206a2d1e9f07b35712b78f7d75fbb09560c08d.pdf
- Quellentyp: Primär
- Welche Ermittlungsfragen behandelt die Quelle?
1-5
- Welche Informationen stammen aus erster Hand?
**Herausgeber:** British Library
**Ursprünglicher Informationsauszug:** Technische Analysen stammen von der IT-Abteilung der Library sowie des National Cyber Security Centre (NCSC)
**Informationszugang:** Die Informationen stammen aus technischen Analysen und Beobachtungen
- Welche Einschränkungen hat die Quelle?
Es wurden oft über Logs und forensische Analysen berichtet, jedoch enthält das Dokument keine offiziellen einzelnen Berichte zu bestimmten Analysen als Nachweis.

### S02 – [British Library: Employee data leaked in cyber attack]

- Herausgeber:BBC
- Veröffentlichungsdatum: 21. November 2023
- URL: https://www.bbc.com/news/entertainment-arts-67484639
- Quellentyp: Sekundär
- Welche Ermittlungsfragen behandelt die Quelle?
1, 3
- Welche Informationen stammen aus erster Hand?
Zitat eines Posts auf X vom offiziellen Account der British Library; NCSC Zitat; Screenshot eines Timers von der Hackergruppe und der Preis; 
- Welche Einschränkungen hat die Quelle?
Die Analyse stammt von Joe Tidy, einem Cyber-Experten von BBC, der vermutlich nicht in den Ermittlungen direkt beteiligt war sondern seine Expertenmeinung abgibt.

### S03 – [Deconstructing the British Library Cyber Attack]

- Herausgeber: Databarracks
- Veröffentlichungsdatum: 13. Mai 2026
- URL: https://149358996.fs1.hubspotusercontent-eu1.net/hubfs/149358996/databarracks-homepage-poc/files/2026-05-Databarracks-Anatomy-of-a-Crisis-Deconstructing-the-British-Library-Cyber-Attack.pdf
- Quellentyp: Tertiär
- Welche Ermittlungsfragen behandelt die Quelle?
Es wird auf jede Frage eingegangen, der Fokus der Analyse liegt aber auf der zeitlichen Abfolge der Ereignisse, und den Folgen der Attacke
- Welche Informationen stammen aus erster Hand?
Die Quelle enthält keine direkten Statements der BL, die Analyse sowie der report stammen von Databarracks. Zitate von NCSC (Ciaran Martin, CEO) sind enthalten.
- Welche Einschränkungen hat die Quelle?


## 6. Erkenntnisprotokoll

## 7. Offene Fragen

## 8. Abschlussbewertung