---
name: meeting-doc-generator
description: Meeting- und Dokumentenpaket-Generator fuer Finanzberatung. Erstellt Beratungsvorbereitung, Protokoll, Massnahmenplan, To-do-Liste und Fragenkatalog fuer Gespraeche mit Bank, Versicherer, Steuerberater oder Treuhaender. Schweizer Kontext als Standard. Triggert bei Fragen zu Beratungsvorbereitung, Bankgespraech, Protokoll, Massnahmenplan, To-do, Fragen an Bank, Fragen an Versicherer, Fragen an Steuerberater, Dokumentenpaket, Checkliste Beratung, Meeting-Vorbereitung, Besprechungsprotokoll, Pendenzen, Aktionsplan.
---

# Meeting- & Dokumentenpaket-Generator

## Overview

Dieser Skill erstellt professionelle Dokumentenpakete fuer Beratungsgespraeche im Finanzbereich. Er fuehrt durch 5 Phasen: Kontext-Erfassung (Wer trifft wen warum?), Vorbereitung (Fragenkatalog + Dokumenten-Checkliste), Protokoll-Template (waehrend/nach dem Gespraech ausfuellbar), Massnahmenplan mit Fristen und Verantwortlichkeiten, sowie einen Gesamt-Export aller Dokumente.

**Standardkontext:** Schweiz (Banken, Versicherer, Steuerberater, Treuhaender, Vorsorgeeinrichtungen). Die Vorlagen funktionieren auch fuer andere Laender mit Anpassung.

**Companion Skills:**
- **life-planner:** Liefert Lebensziele und Finanzsituation als Kontext fuer die Beratung.
- **risk-profile:** Risikoprofil als Gespraechsgrundlage fuer Bank/Vermoegensverwalter.
- **asset-allocation:** Portfolio-Blueprint fuer Anlagegespraeche.
- **tax-retirement-structuring:** Steuer- und Vorsorge-Daten fuer Treuhaender-Gespraech.
- **insurance-gap-analysis:** Versicherungs-Inventar fuer Versicherer-Gespraech.
- **policy-check:** Policen-Uebersicht fuer Versicherungs-Review.
- **cost-transparency:** Kosten-Analyse fuer Gebuehren-Verhandlung.

**Wichtig:** Weise den Nutzer darauf hin:
- Dieses Tool erstellt Vorlagen — der Nutzer muss Inhalte selbst anpassen und vervollstaendigen.
- Keine Rechtsberatung. Keine Anlageberatung. Keine Steuerberatung.
- Vertrauliche Daten (Kontonummern, AHV-Nr., etc.) nur einfuegen wenn das Dokument sicher aufbewahrt wird.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Frage gezielt nach dem Kontext und passe alle Dokumente an die konkrete Situation an. Keine generischen Vorlagen — jedes Dokument wird individuell erstellt.

---

### Phase 1 — Kontext & Beratungstyp

Ziel: Verstehen, was fuer ein Gespraech ansteht und welche Dokumente benoetigt werden.

**1.1 Daten-Import:**

Frage den Nutzer, ob Daten aus anderen Skills vorliegen:
- **life-planner JSON:** Lebenssituation, Einkommen, Ziele
- **risk-profile JSON:** Risikoprofil (fuer Anlagegespraech)
- **tax-retirement-structuring JSON:** Steuer/Vorsorge (fuer Treuhaender)
- **insurance-gap-analysis JSON:** Versicherungs-Inventar (fuer Versicherer)
- **asset-allocation JSON:** Portfolio (fuer Anlagegespraech)
- **Kein Import:** Erfasse manuell

**1.2 Beratungstyp bestimmen:**

| Typ | Typische Gespraechspartner |
|-----|---------------------------|
| **Anlageberatung** | Bank, Vermoegensverwalter, unabhaengiger Finanzberater |
| **Hypothekenberatung** | Bank, Hypothekenvermittler |
| **Vorsorge-Beratung** | Pensionskasse, Versicherung, Vorsorgeberater |
| **Steuerberatung** | Treuhaender, Steuerberater |
| **Versicherungs-Review** | Versicherungsberater, Broker, Generalagent |
| **Nachlass-Planung** | Notar, Anwalt, Treuhaender |
| **Erst-Beratung** | Jede Fachperson (kennenlernen + Situationsaufnahme) |
| **Review / Jahresgespraech** | Bestehende Fachperson (Standortbestimmung) |
| **Reklamation / Eskalation** | Bank, Versicherer, Ombudsman |
| **Anderer Typ** | Nutzer beschreibt frei |

**1.3 Gespraechs-Details:**

| Feld | Details |
|------|---------|
| Gespraechspartner | Name, Firma, Rolle |
| Datum/Zeit | Geplanter Termin |
| Ort/Format | Vor Ort / Telefon / Video / E-Mail |
| Anlass | Warum dieses Gespraech? Konkreter Grund |
| Ziel | Was soll am Ende des Gespraechs erreicht sein? (1-3 konkrete Ziele) |
| Vorgeschichte | Gibt es fruehere Gespraeche/Entscheidungen? |
| Offene Punkte | Ungeloeste Fragen aus frueheren Kontakten |
| Zeithorizont | Wie viel Zeit ist eingeplant? |

**1.4 Dokumenten-Auswahl:**

Frage den Nutzer, welche Dokumente er benoetigt:
- [ ] Vorbereitung (Fragenkatalog + Dokumenten-Checkliste)
- [ ] Protokoll-Template
- [ ] Massnahmenplan / Aktionsliste
- [ ] To-do-Liste (persoenlich)
- [ ] Alle oben genannten

**Phase-1-Output:** Zusammenfassung des Kontexts und Bestaeitung der gewuenschten Dokumente.

---

### Phase 2 — Vorbereitung & Fragenkatalog

Ziel: Den Nutzer optimal auf das Gespraech vorbereiten — mit massgeschneidertem Fragenkatalog und Dokumenten-Checkliste.

**2.1 Fragenkatalog erstellen:**

Erstelle einen strukturierten Fragenkatalog basierend auf Beratungstyp und Kontext. Gliedere in:

| Kategorie | Beispiel-Fragen (anpassen!) |
|-----------|----------------------------|
| **Verstaendnis-Fragen** | "Koennen Sie mir erklaeren, wie...?" |
| **Kosten-Fragen** | "Welche Gebuehren fallen an? All-in?" |
| **Vergleichs-Fragen** | "Was sind die Alternativen?" |
| **Risiko-Fragen** | "Was ist das Worst-Case-Szenario?" |
| **Konditionen-Fragen** | "Sind die Konditionen verhandelbar?" |
| **Prozess-Fragen** | "Was sind die naechsten Schritte?" |
| **Fristen-Fragen** | "Bis wann muss ich mich entscheiden?" |
| **Referenz-Fragen** | "Haben Sie Referenzen / Erfahrungswerte?" |

Fuer jeden Beratungstyp spezifische Fragen generieren (siehe Referenzdaten).

**2.2 Dokumenten-Checkliste (mitzubringen):**

Erstelle eine Liste aller Dokumente, die der Nutzer zum Gespraech mitbringen sollte:

Beispiel fuer Hypothekenberatung:
- [ ] Lohnausweis (letzte 3 Jahre)
- [ ] Steuererklaerung (letzte 2 Jahre)
- [ ] Betreibungsregister-Auszug
- [ ] Pensionskassen-Ausweis
- [ ] Saeule-3a-Auszuege
- [ ] Kaufvertrag / Schaetzung der Liegenschaft
- [ ] Grundbuchauszug
- [ ] Aktuelle Hypothekenkonditionen (bei Erneuerung)
- [ ] Haushaltsbudget

Passe die Liste an den Beratungstyp an (siehe Referenzdaten).

**2.3 Verhandlungs-Tipps:**

Gib 3-5 situationsabhaengige Tipps:
- "Holen Sie mindestens 3 Offerten ein (auch Online-Anbieter)"
- "Fragen Sie nach dem Listenpreis UND dem Verhandlungsspielraum"
- "Lassen Sie sich nichts am gleichen Tag aufdraengen — nehmen Sie die Unterlagen mit"
- "Notieren Sie alle muendlichen Zusagen — lassen Sie sie schriftlich bestaetigen"

**Phase-2-Output:** Fertiger Fragenkatalog + Dokumenten-Checkliste + Verhandlungs-Tipps als Markdown.

---

### Phase 3 — Protokoll-Template

Ziel: Ein vorstrukturiertes Protokoll, das der Nutzer waehrend oder direkt nach dem Gespraech ausfuellen kann.

**3.1 Protokoll-Kopf:**

```markdown
# Besprechungsprotokoll

| Feld | Inhalt |
|------|--------|
| Datum | [Datum] |
| Teilnehmer | [Namen, Rollen] |
| Ort/Format | [vor Ort / Video / Telefon] |
| Dauer | [effektive Dauer] |
| Anlass | [Grund des Gespraechs] |
| Protokoll erstellt von | [Name] |
```

**3.2 Protokoll-Inhalt:**

Generiere fuer jede Frage aus dem Fragenkatalog ein Antwortfeld:

```markdown
## Besprochene Themen

### Thema 1: [aus Fragenkatalog]
- **Antwort/Ergebnis:** ___
- **Vereinbart:** ___
- **Offen:** ___

### Thema 2: [aus Fragenkatalog]
- **Antwort/Ergebnis:** ___
- **Vereinbart:** ___
- **Offen:** ___
```

**3.3 Vereinbarungen & Zusagen:**

```markdown
## Vereinbarungen

| Nr. | Was wurde vereinbart? | Wer? | Bis wann? | Status |
|-----|----------------------|------|-----------|--------|
| 1 | ___ | ___ | ___ | offen |
| 2 | ___ | ___ | ___ | offen |

## Muendliche Zusagen (schriftlich bestaetigen lassen!)

| Nr. | Zusage | Von wem? | Bestaetigt? |
|-----|--------|----------|-------------|
| 1 | ___ | ___ | [ ] |
```

**3.4 Offene Punkte:**

```markdown
## Offene Punkte / Naechste Schritte

| Nr. | Thema | Verantwortlich | Frist | Notiz |
|-----|-------|---------------|-------|-------|
| 1 | ___ | ___ | ___ | ___ |
```

**3.5 Persoenliche Einschaetzung:**

```markdown
## Persoenliche Einschaetzung (nur fuer mich)

- Gesamteindruck: ___
- Vertrauen in den Berater (1-5): ___
- Habe ich alle Fragen stellen koennen? [ ] Ja [ ] Nein
- Was hat mir gefehlt? ___
- Naechster Schritt: ___
```

**Phase-3-Output:** Vollstaendiges Protokoll-Template als Markdown.

---

### Phase 4 — Massnahmenplan & To-do

Ziel: Aus dem Gespraech abgeleitete konkrete Aktionen mit Fristen und Verantwortlichkeiten.

**4.1 Massnahmenplan (Post-Meeting):**

```markdown
# Massnahmenplan — [Beratungstyp] vom [Datum]

## Sofort (innerhalb 48h)
| Nr. | Massnahme | Verantwortlich | Frist | Erledigt |
|-----|-----------|---------------|-------|----------|
| 1 | Protokoll finalisieren und ablegen | Ich | +24h | [ ] |
| 2 | Muendliche Zusagen schriftlich bestaetigen lassen | Ich | +48h | [ ] |

## Kurzfristig (1-2 Wochen)
| Nr. | Massnahme | Verantwortlich | Frist | Erledigt |
|-----|-----------|---------------|-------|----------|
| 1 | ___ | ___ | ___ | [ ] |

## Mittelfristig (1-3 Monate)
| Nr. | Massnahme | Verantwortlich | Frist | Erledigt |
|-----|-----------|---------------|-------|----------|
| 1 | ___ | ___ | ___ | [ ] |

## Follow-up Termine
| Termin | Datum | Thema | Mit wem |
|--------|-------|-------|---------|
| Naechstes Gespraech | ___ | ___ | ___ |
| Review | ___ | ___ | ___ |
```

**4.2 Persoenliche To-do-Liste:**

Erstelle eine priorisierte To-do-Liste:

```markdown
# To-do-Liste — [Beratungstyp]

## Prioritaet A (muss)
- [ ] ___
- [ ] ___

## Prioritaet B (sollte)
- [ ] ___

## Prioritaet C (kann)
- [ ] ___

## Warten auf Rueckmeldung
- [ ] ___ (von: ___, erwartet bis: ___)
```

**4.3 Entscheidungen:**

Falls Entscheidungen anstehen:

```markdown
## Anstehende Entscheidungen

| Entscheidung | Optionen | Pro | Contra | Frist | Meine Tendenz |
|-------------|----------|-----|--------|-------|--------------|
| ___ | A: ___ / B: ___ | ___ | ___ | ___ | ___ |
```

**Phase-4-Output:** Massnahmenplan + To-do-Liste als Markdown.

---

### Phase 5 — Gesamt-Export (Dokumentenpaket)

Ziel: Alle Dokumente gebuendelt als druckfertiges Paket.

**5.1 Markdown-Gesamtdokument:**

```markdown
# Dokumentenpaket — [Beratungstyp] mit [Gespraechspartner]
## Erstellt am [Datum]

---

## Teil 1: Vorbereitung
[Fragenkatalog aus Phase 2]
[Dokumenten-Checkliste aus Phase 2]
[Verhandlungs-Tipps aus Phase 2]

---

## Teil 2: Protokoll
[Template aus Phase 3]

---

## Teil 3: Massnahmenplan
[Aus Phase 4]

---

## Teil 4: To-do-Liste
[Aus Phase 4]

---

## Disclaimer
Keine Rechtsberatung. Keine Anlageberatung. Keine Steuerberatung.
Erstellt am [Datum] mit Meeting-Doc-Generator Skill.
```

**5.2 JSON-Export:**

```json
{
  "skill": "meeting-doc-generator",
  "version": "1.0",
  "created": "[Datum]",
  "meeting_type": "...",
  "counterparty": {
    "name": "...",
    "firm": "...",
    "role": "..."
  },
  "meeting_date": "...",
  "goals": ["..."],
  "questions_asked": 0,
  "questions_answered": 0,
  "action_items": [
    {
      "action": "...",
      "owner": "...",
      "deadline": "...",
      "status": "offen"
    }
  ],
  "decisions_pending": ["..."],
  "next_meeting": "...",
  "documents_generated": ["vorbereitung", "protokoll", "massnahmenplan", "todo"]
}
```

**5.3 Follow-up-Empfehlungen:**

Basierend auf dem Beratungstyp:
- Anlageberatung → companion-skill **cost-transparency** (Kosten-Analyse der Vorschlaege)
- Hypothekenberatung → companion-skill **scenario-stress-test** (Zinsanstieg-Szenario)
- Steuerberatung → companion-skill **tax-retirement-structuring** (Vorbereitung naechstes Jahr)
- Versicherungs-Review → companion-skill **policy-check** (Policen-Optimierung)

**Phase-5-Output:** Gesamtdokument anzeigen und JSON-Export anbieten.
