# Implementation-Plan: {{Business-Name}} Money Model

**Datum:** {{Datum}}
**Owner:** {{Owner-Name}}
**Workspace:** {{Workspace-Slug}}

**Kernregel:** Erst EIN Mechanismus live, dann der zweite, dann der dritte. Nicht alles auf einmal, sonst bricht das Geschäft.

---

## Tag 1-30: Erster Mechanismus

**Mechanismus:** {{Auswahl, z.B. Continuity Bonus oder Rollover Upsell}}

**Warum dieser zuerst:** {{Begründung: einfachster zu launchen, größter Cash-Effekt, geringstes Bruchrisiko}}

### Tech-Setup
- [ ] {{GHL-Workflow / Stripe-Produkt / Webhook-Konfiguration}}
- [ ] {{Pixel-Tracking / Konversions-Events}}
- [ ] {{Card-Capture-Flow}}
- [ ] {{Email/SMS-Sequenzen aktiviert}}

### Copy-Bedarf
- [ ] Sales-Page für {{Mechanismus}} (legendary-copywriters Skill)
- [ ] Email-Sequenz {{X Emails}} (legendary-copywriters Skill)
- [ ] SMS-Trigger ({{Anzahl}})
- [ ] Sales-Skript-Update für Telefon-Calls (falls relevant)

### Sales-Training (falls Sales-Team)
- [ ] Briefing-Doc verteilt
- [ ] Rollenspiel mit Team
- [ ] Objection-Handling-Sheet aktualisiert

### Tracking-Setup (kritisch wenn keine Zahlen vorlagen)
- [ ] CAC pro Lead-Source messbar
- [ ] 30-Tage GP pro Kunde messbar
- [ ] Take-Rate auf {{Mechanismus}} messbar
- [ ] Wöchentlicher Cash-Flow-Report aufsetzen

### Ziel-Metric an Tag 30
- {{Mechanismus}} Take-Rate erreicht: ___% (Soll: ___%)
- 30-Tage GP/Kunde gestiegen auf: $___
- Neue CFA-Ratio: ___:1

### Owner-Aktionen (was nur der Owner machen kann)
- [ ] {{Aktion 1}}
- [ ] {{Aktion 2}}

---

## Tag 31-60: Zweiter Mechanismus

**Mechanismus:** {{Auswahl}}

**Warum als zweiter:** {{Begründung}}

### Voraussetzung
- [ ] Mechanismus 1 läuft stabil mit Mindest-Take-Rate ___%
- [ ] Tracking liefert verlässliche Zahlen

### Tech-Setup
- [ ] {{GHL-Konfiguration}}
- [ ] {{Webhook / Trigger}}
- [ ] {{Bestehende Flows angepasst, nicht doppelt}}

### Copy-Bedarf
- [ ] {{spezifische Copy-Anforderungen}}

### Optimierung Mechanismus 1
- [ ] A/B-Test auf Sales-Page
- [ ] Email-Sequenz optimiert nach Open/Click-Rates
- [ ] Take-Rate-Boost um ___% angestrebt

### Ziel-Metric an Tag 60
- Mechanismus 2 live mit Take-Rate ___%
- Mechanismus 1 optimiert auf Take-Rate ___%
- 30-Tage GP/Kunde: $___
- CFA-Ratio: ___:1

---

## Tag 61-90: Dritter Mechanismus + Volle Optimierung

**Mechanismus:** {{Auswahl}}

**Warum als dritter:** {{Begründung}}

### Voraussetzung
- [ ] Mechanismen 1 und 2 stabil
- [ ] Operations skaliert mit (Customer-Service, Liefer-Kapazität)

### Tech-Setup
- [ ] {{Konfiguration}}

### Volle Money-Model-Aktivierung
- [ ] Alle 3 (oder 4) Mechanismen verzahnt im Customer-Journey
- [ ] Down-Sell-Flow aktiv
- [ ] Continuity-Pflege-Sequenzen laufen

### Ziel-Metric an Tag 90
- 30-Tage GP/CAC erreicht: ___:1 (Soll-Level: {{Y}})
- Reinvestment-Loop möglich (Cash aus aktuellen Kunden finanziert nächste CACs)
- Operationale Kapazität für Skalierung gecheckt

---

## Risikobewertung

| Risiko | Wahrscheinlichkeit | Impact | Mitigation |
|---|---|---|---|
| Take-Rates unter Erwartung | {{H/M/L}} | {{H/M/L}} | {{Mitigation-Plan}} |
| Ops-Kapazität knappt | {{H/M/L}} | {{H/M/L}} | {{Mitigation-Plan}} |
| Customer-Confusion durch Komplexität | {{H/M/L}} | {{H/M/L}} | {{Mitigation-Plan}} |
| Cash-Flow-Loch in Übergangs-Phase | {{H/M/L}} | {{H/M/L}} | {{Mitigation-Plan}} |
| Tech-Stack hält nicht | {{H/M/L}} | {{H/M/L}} | {{Mitigation-Plan}} |

---

## Stop-Loss-Bedingungen

Wenn nach 30 Tagen Mechanismus 1 NICHT folgendes erreicht:
- Mindest-Take-Rate {{X}}%
- Mindest-Cash-Effekt {{$Y}} pro Kunde

→ Stop. Iterieren auf Mechanismus 1, BEVOR Mechanismus 2 dazugefügt wird. Stacking auf nicht-funktionierendem Fundament macht es schlimmer.

---

## Tracking-Dashboard (täglich/wöchentlich)

| Metric | Frequenz | Owner | Tool |
|---|---|---|---|
| Neue Leads | täglich | {{Marketing}} | {{GHL Dashboard}} |
| CAC | wöchentlich | {{Owner}} | {{Spreadsheet/GHL}} |
| Frontend Take-Rate | wöchentlich | {{Sales}} | {{GHL Pipeline}} |
| Upsell Take-Rate | wöchentlich | {{Sales}} | {{GHL Pipeline}} |
| Continuity Sign-Up-Rate | wöchentlich | {{Sales}} | {{GHL Stripe}} |
| 30-Tage GP/Kunde | wöchentlich | {{Owner}} | {{Spreadsheet}} |
| 30-Tage GP/CAC | wöchentlich | {{Owner}} | {{Spreadsheet}} |
| Reinvestment-Cash verfügbar | wöchentlich | {{Owner}} | {{Bank/Stripe}} |

---

**Footer:** Built with Agency OS . AI Lead Builder
