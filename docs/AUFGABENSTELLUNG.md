# Übungsaufgabe: Drohnen-Fluoreszenz im Trockenstressversuch

> **Simulierter Datensatz zur Vorbereitung.** Alle Daten, Firmen- und Sortennamen sind künstlich erzeugt.
> Zeitbudget: **5–8 Stunden.** Den Lösungsschlüssel erst nach der Abgabe öffnen.

---

## Szenario

Du arbeitest als Feld- und Datenexperte in einem Start-up. Das Start-up misst mit einer Drohnenkamera die Chlorophyllfluoreszenz von Pflanzenbeständen.

Die **Saatzucht Leinetal** (fiktiv, bei Einbeck) prüft 12 Winterweizen-Genotypen (G01–G12) auf Trockentoleranz. Der Versuch ist eine **Split-Plot-Anlage** mit 4 Blöcken:

- **Hauptparzelle:** Wasservariante (`bewässert` / `Trockenstress`) als Streifen je Block. Die Trockenstress-Streifen stehen ab dem 28.04.2026 unter einem Rainout-Shelter.
- **Unterparzelle:** Genotyp, innerhalb jedes Streifens randomisiert.
- 96 Parzellen à 1,5 m × 6 m.

Euer Team hat an **fünf Terminen** (06.05.–03.06.2026) geflogen. Pro Flug gibt es ein Fluoreszenz-Orthomosaik (PhiPSII) und ein NDVI-Orthomosaik. Zusätzlich hat der Züchter Handmessungen, Erträge und Feldbuchnotizen geliefert.

**Die Fragen des Züchters:**

1. Erkennt eure Kamera Trockenstress früher als der NDVI?
2. Können wir damit trockentolerante Linien früher in der Saison auswählen?
3. Wie sollen wir die Messkampagne 2027 planen?

---

## Daten

| Datei | Inhalt |
|---|---|
| `raster/fluoreszenz_phipsii_<Datum>.tif` | Effektive Quantenausbeute PhiPSII (0–1), 10 cm, GeoTIFF |
| `raster/ndvi_<Datum>.tif` | NDVI aus Multispektralkamera, zeitgleich geflogen, 10 cm |
| `parzellen.geojson` | Parzellengrenzen (Polygone) |
| `versuchsplan.csv` | Parzelle → Block, Reihe, Spalte, Wasservariante, Genotyp |
| `flugprotokoll.csv` | Flugtermine, Uhrzeit, Lichtbedingungen (PAR), Temperatur, Anmerkungen |
| `pam_handmessungen.csv` | PAM-Fluorometer, 3 Fahnenblätter je Referenzparzelle und Flug |
| `ertrag_ernte2026.csv` | Kornertrag (dt/ha, 86 % TS) und Datum Ährenschieben je Parzelle |
| `feldbuch_notizen.txt` | Notizen des Züchters |

Die Daten enthalten, wie echte Felddaten, einige Unstimmigkeiten. Finde sie, entscheide begründet und dokumentiere deine Entscheidungen.

---

## Aufgaben

### 1. Datenaufbereitung und Qualitätskontrolle (ca. 2 h)

- Verschneide die Parzellen mit den Rastern.
- Berechne je Parzelle und Flug Kennwerte für den **Pflanzenbestand**, nicht für Boden oder Wege. Mindestens:
  - PhiPSII
  - NDVI
  - Bodenbedeckung
  - Anteil gültiger Pixel
- Begründe deine Methode: Randpuffer, Trennung Pflanze/Boden, Median oder Mittelwert.
- Führe ein kurzes **QC-Protokoll**: Was ist dir aufgefallen, und wie bist du damit umgegangen?

### 2. Validierung gegen Handmessungen (ca. 45 min)

- Vergleiche Drohnen-PhiPSII mit den PAM-Handmessungen.
- Gib passende Kennzahlen an und erkläre mögliche Abweichungen.

### 3. Versuchsauswertung (ca. 2 h)

- Stelle den Effekt der Wasservariante über die fünf Flüge dar, getrennt für PhiPSII und NDVI.
- Ab welchem Flug ist der Trockenstress **statistisch** nachweisbar? Wähle ein Modell, das zur Versuchsanlage passt.
- Berücksichtige die Messbedingungen der einzelnen Flüge.
- Gibt es eine Wechselwirkung Genotyp × Wasservariante?

### 4. Trockentoleranz und Ertrag (ca. 1 h)

- Leite je Genotyp einen Trockentoleranz-Index aus den Drohnendaten ab.
- Vergleiche ihn mit der Ertragsreaktion (Trockenstress vs. bewässert).
- Ab welchem Flug liefert der Index ein brauchbares Ranking? Wie schneidet der NDVI im Vergleich ab?
- Erkläre auffällige Genotypen.

### 5. Ergebnisse kommunizieren (ca. 1–1,5 h)

Erstelle **höchstens 10 Folien** für das Team und den Züchter:

- Kernaussage in einem Satz
- Die wichtigsten Abbildungen
- Grenzen der Methode
- Empfehlung für 2027. Rahmen: Das Start-up hat **nur eine Kamera** und mehrere Kunden in Niedersachsen. Wann, wie oft und unter welchen Bedingungen sollte geflogen werden? Welche Referenzmessungen braucht es?

---

## Abgabe

1. Code (Notebook oder Skripte), von Anfang bis Ende reproduzierbar
2. Tabelle der Parzellenkennwerte je Flug (CSV)
3. Folien (PDF)
4. Kurze README: Annahmen, QC-Entscheidungen, was du mit mehr Zeit tun würdest

---

## Worauf geachtet wird

- Sauberer Umgang mit Geodaten (Koordinatensystem, Pixel in Parzellen)
- Gefundene Datenprobleme und nachvollziehbare Entscheidungen
- Statistik passend zur Versuchsanlage, nicht nur ein t-Test
- Pflanzenbauliche Interpretation: Was bedeutet das für den Züchter?
- Klare Abbildungen und eine klare Botschaft
- Ehrlicher Umgang mit den Grenzen der Methode

---

## Technische Hinweise

- Python-Vorschlag: `rasterio`, `geopandas`, `rasterstats` oder `exactextract`, `numpy`, `pandas`, `statsmodels` (`mixedlm`), `matplotlib`/`seaborn`. R mit `terra`, `sf` und `lme4` ist genauso in Ordnung.
- Halte das Zeitbudget ein. Lieber eine saubere, gut begründete Teillösung als eine unfertige Komplettlösung. Notiere, was offen geblieben ist.
