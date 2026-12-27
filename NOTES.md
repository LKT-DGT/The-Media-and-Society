# NOTES – Überarbeitung „The Media & Society“

Stand: 27.12.2026. Überarbeitet mit Perplexity Computer, danach geprüft und ergänzt mit Claude (siehe letzter Abschnitt).

## Geänderte Zahlen
| Stelle | Alt | Neu | Quelle |
|---|---|---|---|
| Statistik: Internetnutzer | 5.5bn (ITU, 2024) | 6.3bn, 76 % (ITU, 2026) | https://www.itu.int/itu-d/reports/statistics/2026/10/13/ff26-internet-use/ |
| Statistik: Nachrichten über soziale Medien | 29 % „use social media as main news source“ (Reuters, 2024). Die 29 % maßen, für wie viele soziale Medien der wichtigste Zugang zu Online-Nachrichten sind (Suche und Aggregatoren 33 %, direkter Zugriff 22 %). Die alte Beschriftung war also ungenau. Alter und neuer Wert messen Verschiedenes und sind nicht direkt vergleichbar. | 30 % nennen soziale Netzwerke und Videoplattformen als Hauptquelle, 48 Märkte (DNR 2026) | https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary |
| Statistik, Glossar, Drawer, Mindmap-Text, Quizfrage: Lokalzeitungen | „265+ … since 2005 (Press Gazette, 2024)“ und „Over 250 … 2005–2020“ | Nettoverlust von 265 Titeln, 2005 bis Aug. 2020 (Press Gazette, 2020) | https://pressgazette.co.uk/news/uk-local-newspaper-closures-at-least-265-local-newspaper-titles-gone-since-2005-but-pace-of-decline-has-slowed/ |
| RSF-Index (Glossar und Drawer) | Finland #1, Germany #10, USA #55, Russia #164 (2024). Das stimmte auch für 2024 nicht. | 2026: Norway #1, Germany #14, UK #18, USA #64, Russia #172 | https://rsf.org/en/index |
| Cambridge Analytica (Quiz, Wahr/Falsch, Glossar) | „harvested 87 million“ als Tatsache, Wirkung auf Wahlen impliziert | „up to 87 million (Facebook's estimate)“. Getrennt in „documented“ (Datenmissbrauch) und „disputed“ (Wirkung auf Wahlen; ICO 2020) | https://about.fb.com/news/2018/04/restricting-data-access/ , https://committees.parliament.uk/publications/2848/standard/pdf/ |
| Neu: Absatz auf der Startseite und Glossareintrag „Platformisation & AI Chatbots“ | – | soziale Netzwerke und Video 54 %, Nachrichtenseiten und -apps 51 %, Facebook 43 %, YouTube 34 %, Instagram 26 %, TikTok 20 %, KI-Chatbots 10 % (unter 35-Jährige 16 %), Vertrauen 37 %, Sorge um Fake News 62 % | DNR 2026, siehe oben |

Außerdem geändert: Microtargeting heißt nicht mehr „perfected by CA“, und das Brexit-Beispiel ist durch ein allgemeines Beispiel ersetzt. BBC: „politically independent“ wurde zu „required to be impartial and independent of government“. Full Fact wird als „registered charity“ beschrieben. Das Beispiel mit 2 Mio. YouTube-Abonnenten wurde entschärft, weil es keinen Beleg gab. Die deutsche Alert-Meldung beim Drucken ist jetzt auf Englisch.

## Geänderte Links
| Alt (Status) | Neu |
|---|---|
| bbc.co.uk/news/av/uk-44552425 (404) | https://www.bbc.co.uk/beyondfakenews/how-to-spot-fake-news-online |
| fullfact.org/about/fake-news/ (404) | https://fullfact.org/toolkit/ |
| theguardian.com/technology/2023/jan/13/the-rise-of-deepfakes… (404) | https://www.theguardian.com/technology/2020/jan/13/what-are-deepfakes-and-how-can-you-spot-them |
| theguardian.com/media/2019/aug/05/how-to-spot-fake-news-guide (404) | https://www.theguardian.com/science/2023/apr/24/fake-or-fact-how-to-recognise-a-conspiracy-theory |
| newslit.org/tips-tools/sift/ (Weiterleitung auf eine fremde Seite) | https://www.bbc.co.uk/future/article/20240509-the-sift-strategy-a-four-step-method-for-spotting-misinformation |
| ITU ff24 | ITU ff26 (siehe oben) |
| Reuters DNR 2024 (Karte und Statistik) | DNR 2026 (Übersicht und Executive Summary) |
| neu | Guardian 2020, ICO-Ergebnis zu CA: https://www.theguardian.com/uk-news/2020/oct/07/cambridge-analytica-did-not-misuse-data-in-eu-referendum-says-watchdog |

Korrigierte Kartentitel und Beschreibungen: Guardian 2016 (tatsächlicher Titel „What is fake news? How to spot it…“, nicht „Pizzagate explained“), Guardian 2017 (britische Unterhauswahl 2017, nicht Brexit oder US-Wahl 2016), Commons Library (Debate Pack vom Januar 2024 mit korrektem Titel), Gov.uk Deepfakes (Government Office for Science, Mai 2025, kein „Official Report 2024“), Cadwalladr (Verweis auf die ICO-Ergebnisse).
Funktionieren weiterhin: Reuters Fact Check, TinEye, Snopes, FactCheck.org, Google Images, BBC technology-43465968, NYT „Designed to Deceive“, beide TED-Talks (8:47 und 14:58), RSF, CC-Lizenz.

## Quiz – Verteilung der richtigen Antworten
- Video 1 (10): A D B C D A C B D A → A3 B2 C2 D3
- Video 2 (8): C A D B B D A C → je 2
- Hauptquiz MC (12, Reihenfolge der Fragen zufällig, Optionen fest): D A C B A D B C B C A D → je 3
- **Gesamt (30): A 8 · B 7 · C 7 · D 8**
- Die richtige Antwort ist in 8 von 30 Fragen die längste, ungefähr so oft wie bei zufälliger Verteilung (Video 1: 3, Video 2: 3, Hauptquiz: 2). In den Videoquizzen unterscheiden sich die Optionen höchstens um 28 % in der Länge.
- Videofrage 1 lautet jetzt „Traditional media is based on _______.“ mit passenden Nominalphrasen. Der Inhalt der Videofragen ist unverändert.

## Technik und Barrierefreiheit
Rollen und tabindex für alle klickbaren Elemente, Enter und Leertaste lösen sie aus. Nach einer Antwort springt der Fokus auf „Next“. Sichtbarer Fokus über :focus-visible. Auf dem Handy ist die Sidebar im geschlossenen Zustand inert und hat aria-expanded. Die Drawer sind im geschlossenen Zustand inert und verborgen, Escape schließt sie. Lightbox mit Zoom auf Originalgröße, Rückgabe des Fokus und Alt-Text. prefers-reduced-motion schaltet Animationen und Smooth Scrolling ab. 100vw-Breiten und die Drawer-Breite sind korrigiert, auf dem Handy überdeckt das Menüsymbol den Kopfbereich nicht mehr. Getestet mit Chromium (Playwright): alle 30 MC-Fragen, die Zuordnung (8/8) und Wahr/Falsch (10/10) per Tastatur, Auswertung 30/30, auf allen 7 Seiten bei 380 px kein Überlauf, keine JS-Fehler.

## Prüfung und Ergänzungen (Claude, 27.12.2026)

**Cambridge Analytica, nach Prüfung an den Originalen**
- Täuschung der App-Nutzer: US-Behörde FTC, 25.11.2019 (die Firma hat sich in dem Verfahren nicht verteidigt).
- „Up to 87 million“ ist Facebooks Höchstschätzung. Die an die Firma weitergegebenen Daten betrafen laut ICO rund 30 Millionen registrierte US-Wähler (Schreiben vom 02.10.2020, Anhang 2, Abs. 18).
- EU-Referendum: Das ICO-Schreiben ist die einzige Untersuchung dazu. Anhang 2, Abs. 19 nennt begrenzte Arbeit für Leave.EU mit UKIP-Mitgliederdaten (Angabe von Perplexity).
- Der FTC-Link führt zur Pressemitteilung. Die Seite sperrt automatische Abrufe, bitte einmal von Hand öffnen.
- Umstrittene Wirkung: Beleg ist jetzt Eitan Hersh, Aussage vor dem US-Senat, 16.05.2018.
- Das Zitat „may have been an exaggeration“ bezieht sich im ICO-Schreiben auf die „5,000 data points“ und wurde entfernt.
- Die Videofrage zu den 87 Millionen fragt jetzt nach Facebooks Schätzung. Antwort und Optionen sind gleich geblieben.

**Digital News Report 2026:** Bei 54 % und 51 % nennt die Seite keinen Zeitraum, „weekly“ ist dort gestrichen. Die 62 % beziehen sich auf Sorge über „fake news online“.

**Rückmeldung in den Videoquizzen:** Bei falschen Antworten erschien „✗ Not quite. ✓ Correct!“. Das ist behoben und getestet.

**Mindmaps:** neu erstellt, British English, ohne Markenlogos, je eine Fassung für Computer und Handy, dazu eine aufklappbare Textfassung. *Cancel culture* ist entfallen. In der Zwischenfassung waren die Bilder durch feste Höhenangaben verzerrt, das ist behoben.

**Bedienung und Darstellung:** Footer steht am Seitenende und verdeckt nichts mehr. Kontraste angehoben (`--muted` jetzt #6b645a wie im Design-System 1.4), Beispieltexte im Glossar größer, Formularfelder im Fact-Checking Lab mit ihren Beschriftungen verknüpft, „Key Terms“ liegt nicht mehr über der Mindmap.

**Abweichungen vom Design-System 1.4:** vier statt drei Absätze auf der Startseite (aktuelle Zahlen), 16 statt höchstens 15 Glossarbegriffe in Topic 1.

**Test in Chromium, 1280 und 380 px:** alle 30 Multiple-Choice-Fragen und die Wahr/Falsch-Aussagen per Tastatur, Auswertung 30/30 und 0/30, kein Überlauf, keine JavaScript-Fehler.

## Nicht geprüft oder offen
- Ob die Videofragen zum Inhalt der Videos passen.
- BBC- und Guardian-Links wurden nur von Perplexity geöffnet, nicht von Claude.
- Safari, Firefox und echte Screenreader.
