# Notizen – geraete

## 2026-12-23 – Antworten von Denis eingebaut
- Webfilter aktiv seit Frühjahr 2026. Store-Sperre und Eltern-Konto: kein Termin („ohne Datum“).
- Nach der 4. Klasse, auch 5. bis 7. Klassen: Geräte werden nach Vorgabe des Ministeriums aus Intune entfernt.
  In Intune noch umzusetzen; vorher Eltern informieren, damit Dateien gesichert sind.
- Leihgeräte für einzelne Stunden im Konferenzzimmer (vergessen oder in Reparatur). Laden und aufbewahren: blaue Laptop-Spinde mit Steckdose.
- Schulkonto besteht, solange das Kind die Schule besucht.
- Bezahlung klargestellt: läuft zwischen Eltern und Bund, die Schule gibt nur den Brief des Ministeriums weiter. Neue Frage `#bezahlen`, ohne Betrag und IBAN.
- Damit erledigt aus der Liste unten: 2, 7, der Termin in 3, Leihgerät in 4, 9 ganz, Verwaltung in 8. Offen bleibt in 1, ab wann das Ausschalten wirkt.

## 2026-12-23 – Tiefenanalyse und Umbau
- **Erledigt:** Seite rechtlich, fachlich, sprachlich und technisch geprüft und umgebaut. Am Handy etwa 30 % kürzer: Details liegen in
  aufklappbaren Kästen (Links wie `#lenovo` öffnen sie, beim Drucken sind alle offen). Neue Reihenfolge, häufige Anliegen zuerst.
- **FAQ:** 42 Fragen (neu: langsam, regeln, verboten, verwaltung, weitergeben, neu-in-der-klasse, gericht). Suche versteht
  „Passwort“, „Huelle“, „geklaut“ und ganze Sätze.
- **Rechtlich genauer:** Eigentum (Kind), Verwaltung nicht entfernen, Orten nur auf Wunsch, Mahnung/Gericht, Hinweis in der Fußzeile.
- **Offen, Inhalt (Schule):**
  1. Webfilter: Ab wann wirkt das Ausschalten? Bis dahin auf Wunsch für einzelne Geräte möglich? Weg für Eltern ohne Portalzugang?
  2. Store-Sperre: ab wann, für welche Klassen?
  3. Eltern-Konto: Wann und wo gibt es die Zugangsdaten? Wer installiert bis dahin Programme und Drucker?
  4. Reparatur: Leihgerät? Wer richtet das Gerät danach ein? Welche Ersatzgeräte empfiehlt die Schule?
  5. Verlust: Kann die Schule orten und sperren?
  6. Kennwort in den Ferien vergessen: Wer hilft?
  7. Austritt: Wie lange besteht das Schulkonto?
  8. Oberstufe: Verwendet sie das Surface Go 2 noch im Unterricht, und verwaltet die Schule die Geräte der 5. bis 7. Klassen weiter (AVB 8.1: nein)?
  9. Schule: Wo laden und aufbewahren? Was gilt bei vergessenem Gerät oder Reparatur?
  10. Datenschutz: Speichert der Webfilter aufgerufene Seiten? Wer kann das und das OneDrive einsehen?
- **Nicht auf der Seite, noch zu prüfen:** Haben Schülerinnen und Schüler noch ein Administratorkonto (älterer Elternbrief)?
- **Schulseite herzjesugym.at (eigene Aufgabe):** Die Fußzeile verweist auf Impressum und Datenschutzerklärung dort. Impressum
  (Medieninhaber, Unternehmensgegenstand) und die veraltete Datenschutzerklärung vor der Freigabe prüfen.
- **Für Sommer 2028:** Zahlungsfrist 3 Wochen ab Datum des Briefs, Zustimmung auch auf Papier möglich.
- **Beim Umzug auf die eigene Adresse:** `og:image` in beiden Seiten anpassen.

## 2026-12-23 – Erste Fassung
- **Erledigt:** Informationsseite und eigene FAQ-Seite (Wunsch Denis) gebaut, Fakten belegt (`quellen.md`), Links und Handyansicht geprüft. GitHub Pages ohne eigene Adresse (Vorschau).
- **Design:** modern und eigenständig in den Schulfarben (Wunsch Denis), bewusst keine Kopie von herzjesugym.at.
- **Kosten herausgenommen (Denis):** bis Sommer 2028 kein Thema. Entfernt sind Preise, „Was kostet das Gerät?“ und der Ablauf „Neues Gerät“. Im Sommer 2028 wieder einbauen, der alte Text steht in Commit `314087e`. Die Befreiung bleibt, die Frist der 1. Klassen läuft bis 9. Juli 2027.
- **Stift/Tastatur entfernt, Hülle und zweites Ladegerät ergänzt (Denis).**
- **Adresse entschieden (Denis, 23.12.2026):** `geraete.herzjesugym.at`, wie `ametur` und `zeiterfassung`. Noch einzurichten, in dieser Reihenfolge:
  1. easyname: CNAME `geraete` → `dendak.github.io` (ersetzt für diesen Namen den Wildcard-Eintrag)
  2. bei `.at` zusätzlich im Schul-DNS derselbe CNAME, sonst lädt die Seite im Schulnetz nicht. Bei `.com` nicht nötig.
  3. Danach Datei `CNAME` mit der Adresse pushen und in GitHub Pages HTTPS erzwingen.
- **Offen, Inhalt:** siehe oben (Liste vom Ausbau).
- **Prüfen in Intune:** Geräte der 5. bis 8. Klassen müssten nach AVB 8.1 schon aus der Verwaltung genommen sein.
- **Kontakt (Denis):** nur `info@herzjesugym.at`, keine Telefonnummer der Schule, nicht `mdm@`.
- **Beobachten:** Die OneDrive-Sicherung wurde erst am 21.12.2026 zugewiesen, vor der Freigabe prüfen, ob sie auf den Geräten wirkt.
