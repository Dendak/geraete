# geraete

## Zweck
Informationsseite für **Eltern** zur Geräteinitiative „Digitales Lernen“ am Privatgymnasium der Herz-Jesu-Missionare Salzburg:
Gerät, Eigenanteil, Kinderschutz, Eltern-Konto, Garantie, Reparatur, Verlust, OneDrive, Schulwechsel.
**Vorerst versteckt:** `noindex`, nirgends verlinkt, keine Sitemap. Verlinken oder an Eltern schicken erst, wenn Denis es ausdrücklich sagt.

## Stack und Struktur
Reines HTML/CSS, kein Build, keine externen Schriften oder Dienste. JavaScript nur klein am Seitenende: Suche in `faq.html`, Kästen per Link und beim Drucken öffnen.
- `index.html` – ausführliche Informationen; `faq.html` – häufige Fragen nach Themen, mit Suche; `style.css` – für beide.
  Angaben stehen teils auf beiden Seiten: immer beide ändern (`grep`). Kopf, Navigation und Fußzeile sind doppelt.
- Nebensachen in `index.html` stehen in `<details id="…"><summary><h3>…` (hält die Seite am Handy kurz). Status, Fristen und Warnungen bleiben sichtbar.
- Neue Suchwörter: Liste `gleich` im Skript von `faq.html`.
- Offene Punkte: `<p class="offen"><b>Noch zu klären:</b> …`
- `logo.png`, `favicon.png`, `apple-touch-icon.png` – aus dem Repo `neu-herzjesugym`
- `docs/quellen.md` – Quelle zu jeder Angabe; `docs/POZNAMKY.md` – Stand und offene Punkte

## Deployment
GitHub Pages aus `main` (Root), Repo `Dendak/geraete` (**öffentlich**). **Jeder Push auf `main` ist sofort live.**
Adresse und DNS: siehe `docs/POZNAMKY.md`. Die Datei `CNAME` erst anlegen, wenn der DNS-Eintrag da ist, sonst leitet die Vorschau ins Leere.

## Regeln für den Inhalt
- Zielgruppe Eltern: einfaches Deutsch, Sie-Form, kurze Sätze, zuerst am Handy prüfen (375 px).
- Beträge, Fristen, Garantie und Zuständigkeiten nur mit Quelle (in `docs/quellen.md` eintragen). Was nur die Schule weiß, als „Noch zu klären“ markieren.
- Beim Kinderschutz nichts versprechen, was auf den Schülergeräten noch nicht aktiv ist. Den Stand kennt das (private) Repo `intune-verteilung`.
- Nie hinein: Kennwörter und Zugangsdaten (auch nicht das Startkennwort oder der Kontoname des Eltern-Kontos), Namen oder Daten von
  Schülerinnen und Schülern, interne Technikdetails. Versteckt ist nicht geheim, Repo und Verlauf sind öffentlich.
- Datum „Stand“ in der Fußzeile bei jeder inhaltlichen Änderung anpassen.
- Jedes Jahr zu Schulbeginn: Klassen, Geräte, Eigenanteile und Befreiungsfrist aktualisieren.

## Freigeben (nur auf Denis' Wunsch)
`<meta name="robots" …>` und den gelben Entwurf-Balken auf beiden Seiten entfernen, dann auf der Schulseite verlinken.

## Gestaltung
Vorbild ist das MSC-Logo: Rot, Weiß, dicke schwarze Linien, die Felder teilen, große fette Überschriften. Bewusst nicht generisch (Wunsch Denis):
keine Kärtchen mit Schatten, keine runden Ecken, keine Pillen, keine Symbole in farbigen Kästchen, keine Verläufe.
