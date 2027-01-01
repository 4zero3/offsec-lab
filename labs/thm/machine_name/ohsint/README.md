# Investigation Writeup – TryHackMe: OhSINT

**Kontext:** TryHackMe – OhSINT (Passive OSINT / Informationskorrelation)  
**Ausgangsmaterial:** Eine einzelne Bilddatei  
**Datum:** 01.01.2027  
**Status:** Abgeschlossen (7/7 Fragen gelöst)

> Öffentliche Portfolio-Fassung. Personenbezogene Angaben, Kennungen, Zugangsdaten, konkrete Recherchepfade und Rohbelege sind nicht enthalten. Die ungekürzte Lab-Dokumentation bleibt privat.

## 1. Überlegung & Vorgehen

Die Challenge demonstrierte das Risiko, dass mehrere für sich genommen unauffällige Informationen gemeinsam ein wesentlich detaillierteres Bild ergeben.

- Lokale Bild- und Metadatenanalyse.
- Bewertung der öffentlich bereitgestellten digitalen Spuren im Lab.
- Abgleich von Befunden aus verschiedenen Quellen und Trennung von Standortannahmen und belegten Angaben.
- Prüfung auf unbeabsichtigte Offenlegung sensibler Informationen.

## 2. Probleme, Hürden & Workarounds

- **X/Twitter Login-Wall:** Direkter Zugriff auf Teile der Plattform war ohne Anmeldung eingeschränkt. Die Quellenverfügbarkeit wurde berücksichtigt; alternative, im Challenge-Kontext verfügbare Evidenz diente zur Gegenprüfung.
- **WLAN-Daten:** Ein isolierter Netzwerkfund ist kein alleiniger Nachweis für Wohnort oder Aufenthaltsort.
- **Unbeabsichtigte Offenlegung im Blog:** Visuelle Unauffälligkeit ist keine Zugriffskontrolle.
- **TryHackMe Rate-Limit:** Schnelle aufeinanderfolgende Antwortabgaben lösten eine temporäre Begrenzung aus.

## 3. Findings (Wo, Was, Warum)

| Prüfbereich | Beobachtung im Lab | Sicherheitsrelevanz |
| :--- | :--- | :--- |
| Bildmetadaten | Identitäts- und Standortmerkmale vorhanden | Unbeabsichtigte Verknüpfbarkeit |
| Profilinformationen | Avatar war identifizierbar | Digitale Identität und Wiedererkennung |
| Standortdaten | Unterschiedliche Quellen lieferten Ortsinformationen | Standortannahmen bedürfen der Gegenprüfung |
| WLAN-Information | Netzwerkkennung ließ sich im Lab zuordnen | Risiko der unnötigen Veröffentlichung von Netzwerkinformationen |
| Kontaktdaten | Öffentliche Quelle enthielt eine E-Mail-Adresse | Datenschutz und mögliche Folgeexposition |
| Reiseinformation | Ein Beitrag enthielt Angaben zum Aufenthalt | Ungewollte Offenlegung zeitlicher Ortsdaten |
| Geheimnis | Ein Lab-Passwort war unbeabsichtigt offengelegt worden | Clientseitige Darstellung schützt keine Geheimnisse |

## 4. Challenge-Abschluss

| Fragestellung | Ergebnis |
| :--- | :--- |
| Avatar | Katze |
| Stadt | Bestätigt |
| WLAN-SSID | Bestätigt |
| Persönliche E-Mail-Adresse | Bestätigt |
| Website / Quelle | GitHub |
| Urlaubsort | Bestätigt |
| Passwort | Bestätigt |

**TryHackMe: 7/7 gelöst (laut ursprünglicher Lab-Dokumentation).**

## 5. Lessons Learned

- **Informationsgewinn:** Die Kombination einzeln unauffälliger Metadaten und öffentlicher Inhalte kann ein erhebliches Datenschutzrisiko erzeugen.
- **Aussagekraft von Metadaten:** GPS-Informationen in einem Bild entsprechen nicht automatisch dem Wohnort. Quellen müssen unabhängig bewertet werden.
- **Verlässlichkeit:** Plattformänderungen, Zugriffsbeschränkungen und veraltete Inhalte beeinflussen die Beweiskraft.
- **Schutzmaßnahmen:** Unnötige Metadaten vor der Veröffentlichung entfernen, unnötige Verknüpfbarkeit persönlicher Profile reduzieren, Netzwerk- und Echtzeit-Standortinformationen nicht unbedacht veröffentlichen und Geheimnisse niemals im clientseitig ausgelieferten Inhalt hinterlegen. Offenlegung gemeldeter Geheimnisse im realen Umfeld nach vereinbartem Verfahren behandeln.

## 6. Dokumentation

[Pre-Pentest Briefing](pre_pentest_briefing_ohsint.md)  
Die ursprünglichen Screenshots und die ungekürzte Grafik bleiben im privaten Evidenzbestand. Dieser Bericht ist eine öffentliche Zusammenfassung und kein Ersatz für die Originalevidenz.
