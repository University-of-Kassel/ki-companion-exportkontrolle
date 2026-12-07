# Changelog

## 1.0.1 - vorbereitet am 2026-11-23

Gezielte Aktualisierung zeitkritischer Quellenstände nach der Erstveröffentlichung. Alle KFs bleiben `status: draft`. Die Aktualisierungen beruhen auf einer Quellenrecherche zum 23.11.2026 und sind von der fachlich verantwortlichen Person zu bestätigen; sie sind keine vollständige neue Rechtsstandsprüfung.

- EU-Dual-Use-Liste: Anhang I der Verordnung (EU) 2021/821 beruht seit 20.11.2026 auf der Delegierten Verordnung (EU) 2026/2288 (Amtsblatt vom 19.11.2026). Nachgezogen in KF-01 (1.4-public.2), KF-01d (1.3-public.2), KF-98 (1.6-public.3) und KF-99 (1.1-public.2); KF-01d mit Suchhinweis zu den neu aufgenommenen Einträgen für Hochleistungschips und Halbleiterfertigung.
- Nagoya/DSI: Prüfstand nach Abschluss von COP17/NP-MOP6 (19.–30.10.2026) in KF-09d (1.1-public.2), KF-98 und KF-99; wesentliche Cali-Fund-Entscheidungen auf COP18 vertagt.
- Russland/Belarus: Quellenstand mit 21. Paket (23.07.2026) und Listungen vom 16.11.2026 in KF-09a (1.1-public.2), KF-98 und KF-99.
- USA: Hinweis zur ausgesetzten BIS-Affiliates-Rule (50 %), Aussetzung verlängert bis 10.01.2027, in KF-03f (1.0-public.2), KF-03h (1.1-public.3), KF-98 und KF-99; Wiedervorlage vor dem 10.01.2027.
- `last_reviewed` wurde nur in Dateien mit aktualisiertem Prüfstandsabschnitt auf 2026-11-23 gesetzt (KF-01, KF-01d, KF-09a, KF-09d, KF-98, KF-99); bei KF-03f und KF-03h bleibt es bei gezielten Ergänzungen unverändert.
- GitHub-Workflow auf Node-24-fähige Action-Versionen umgestellt (`actions/checkout@v6`, `actions/setup-python@v6`, `actions/upload-artifact@v7`), da Node 20 in GitHub Actions nicht mehr verfügbar ist.
- README, `publishing.md`, `VERSION` und `CITATION.cff` an den veröffentlichten Stand angepasst.
- Hinweis zur anlassbezogenen Aktualisierung ohne Aktualisierungszusage in README (neuer Abschnitt „Aktualisierung“) und KF-00 (1.1-public.2, Abschnitt 7).

- Eckdaten und Eintragsnummern gegen die deutsche Sprachfassung von 2026/2288 geprüft; KF-01d um die einschlägigen Nummern (u. a. 3A501a16, 4A507, 3B501) ergänzt, KF-03h Szenario 5 um den EU-Prüfpunkt. KF-01b, KF-02 und die technischen Szenarien enthalten keine listenspezifischen Parameter und blieben unverändert.

Nicht durchgeführt: Modell-/Judge-Evaluation.

## 1.0.0 - Quellstand vom 2026-10-26

Erste öffentliche Version der Forschendenedition. Alle Wissensdateien sind Entwürfe zur eigenständigen Prüfung durch nachnutzende Einrichtungen.

- Ein Forschendenbot: Systemprompt v6.3-public.3 und Guardrails v1.1-public.3 mit Themenbegrenzung, Plausibilitätsprüfung, Antwort in der Sprache der letzten Nachricht, höchstens drei entscheidenden Rückfragen und Trennung bestätigter lokaler Fakten von isoliertem synthetischem Testkontext.
- 39 KF-Dateien mit `status: draft` und einheitlichem 13-Felder-Header: 36 fachliche Wissensdateien zu Exportkontrolle und Forschungssicherheit, zwei lokale Vorlagen und KF-15 als Evaluationsmaterial.
- Das Suffix `-public.N` kennzeichnet den Anpassungsstand gegenüber der jeweiligen Quellfassung; Quellversion und Anpassungsdatum stehen im Kommentar nach dem YAML-Kopf. Vorhandene `last_reviewed`-Angaben bezeichnen den übernommenen fachlichen Prüfstand, keine neue Prüfung.
- Institutionelle Angaben über eine private JSON-Konfiguration nach dem Muster von `config/institution.example.json`; ohne bestätigte Konfiguration bleiben lokale Angaben unbekannt.
- Offline-Hilfsskripte für Validierung, Review- und Production-Paketbau (Production ist bei Draft-KFs gesperrt), Export des Evaluationsplans und Quellpaketierung aus der Einzeldateiliste `config/public-files.json`.
- 45 Golden Questions als Testdefinitionen, synthetische Test-Fixture nur mit `--allow-test-fixture` und plattformneutrales Testprotokoll.
- Plattformunabhängige Einrichtungsanleitung, Einrichtungsleitfaden und optionales Open-WebUI-Beispiel; technische Prüfung per GitLab-CI und GitHub-Workflow.
- Apache License 2.0; Herkunft in `NOTICE` und `CREDITS.md`. Original-PDFs und vollständige Fremdwerke sind nicht enthalten.

Nicht durchgeführt: Live-Deploy, Modell-/Judge-Evaluation sowie eine vollständige neue Rechtsstands-, Quellen- und Fremdrechteprüfung. Ein erfolgreicher CI-Lauf ersetzt diese Punkte nicht.
