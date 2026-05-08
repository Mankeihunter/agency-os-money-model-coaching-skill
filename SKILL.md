---
name: money-model-coaching
description: >
  Coaching-Skill, der den User Step-by-Step durch das Bauen eines profitablen Money Models führt
  (Attraktions-Offer + Upsell + Downsell + Continuity), basierend auf der $100M Money Models
  Methodik (Hormozi). Ziel: Customer Financed Acquisition (CFA) erreichen, sodass die ersten 30
  Tage Gross Profit > 2x CAC sind und Cash kein Wachstumslimit mehr ist. Funktioniert für jede
  Branche (Coaching, Service, Produkt, Software, Local Business).
  Triggert auf: money model, geld modell, money models, hormozi money model, cfa, customer financed
  acquisition, cac senken, lifetime value erhöhen, payback period, offer stack, attraction offer,
  upsell sequence, downsell flow, continuity offer, mehr cash flow, frontend offer, gewinn pro
  kunde maximieren, 30 tage gewinn, kostenlos kunden gewinnen, profitabel skalieren, advertising
  budget knacken, funnel monetarisieren.
compatibility: Claude Code
---

# Money Model Coaching

Walks the user through designing a complete Money Model: a deliberately sequenced stack of offers (Attraction + Upsell + Downsell + Continuity) that maximizes 30-day Gross Profit per customer. Goal: 30-day GP > 2× CAC so customer acquisition no longer requires the user's own capital.

The skill is conversational, German-speaking (per user preference), step-by-step, and produces real deliverables in the active Agency OS workspace.

---

## Wann triggert dieser Skill

Wenn der User sagt:

- "Bau mir ein Money Model"
- "Wie kriege ich meine Kunden kostenlos?"
- "Mein CAC ist zu hoch"
- "Ich will profitabel skalieren"
- "Hormozi Money Model"
- "Frontend Offer designen"
- "Upsell-Sequenz bauen"
- "Continuity Offer"
- "Wie verdiene ich mehr pro Kunde in den ersten 30 Tagen?"
- Wenn ein Workspace bereits eine Funnel/Offer-Struktur hat und der Owner Cash-Flow optimieren will

Wenn unklar: "Wollen wir gemeinsam ein Money Model für [Workspace-Business] bauen, das deine ersten 30 Tage Gewinn auf >2x CAC bringt?"

---

## Was der Skill produziert

Im aktiven Agency OS Workspace (`brand/_active.md` lesen):

```
{workspace}/
└── money-model/
    ├── 00-diagnostic.md           # Aktuelle Zahlen (CAC, GP, PPD, CFA-Level)
    ├── 01-attraction-offer.md      # Frontend-Offer mit Mechanismus + Pricing
    ├── 02-upsell-sequence.md       # Upsell-Stack mit Timing
    ├── 03-downsell-flow.md         # Fallback-Offers
    ├── 04-continuity-offer.md      # Recurring-Modell
    ├── money-model-canvas.md       # Komplettes Modell auf einer Seite
    ├── implementation-plan.md      # 30/60/90-Tage-Rollout
    └── money-model.docx            # Client-Deliverable
```

Wenn `agency-dashboard.html` existiert: Money-Model-Section ergänzen mit Canvas + Math-Snapshot.

---

## Sprach- und Output-Regeln

- **Sprache mit User:** Deutsch (per Memory-Preference)
- **Keine Em-Dashes:** Statt `—` Komma, Punkt oder Doppelpunkt verwenden
- **Keine Emojis** außer User fragt explizit
- **Keine Sycophancy:** Wenn die User-Zahlen nicht reichen, sag das direkt
- **Keine erfundenen Zahlen:** Wenn User keine echten CAC/GP-Werte hat, erst Annahmen markieren mit `[ANNAHME]`
- **Brand-Naming:** Deliverables nutzen den Business-Namen aus dem aktiven Workspace, nicht "AI Lead Builder"

---

## Workflow (8 Phasen)

Jede Phase hat ein klares Ziel, eine User-Frage und einen Output. Der User kann jederzeit pausieren oder eine Phase überspringen, wenn er das Material schon hat.

### Phase 0: Setup

1. Lies `brand/_active.md`, lade `owner-profile.md`, `context.md` (falls Client-Workspace)
2. Lies `references/coaching-flow.md` für die exakte Gesprächsführung
3. Bestätige mit User:
   - "Ich baue jetzt mit dir ein Money Model für **{Business-Name}**. Das dauert in voller Tiefe ca. 60-90 Minuten und liefert dir am Ende eine komplette Offer-Architektur. Bereit?"
4. Frage nach Coaching-Modus:
   - **Express (15 Min):** Nur Attraction + Continuity, mit Annahmen statt echter Zahlen
   - **Standard (45 Min):** Alle 4 Prongs, mit User-Zahlen oder Branchen-Benchmarks
   - **Deep (90 Min):** Alle 4 Prongs + Math-Validierung + Implementation-Plan
5. Lege Output-Ordner `money-model/` im Workspace an

### Phase 1: Diagnose (Math-Foundation)

**Ziel:** Aktuellen CFA-Level bestimmen.

Lies `references/01-foundation-math.md` für Definitionen und Formeln. Frage den User:

1. "Was kostet dich aktuell ein neuer Kunde? (Werbung + Sales + Software + Lohn / Anzahl Kunden = CAC)"
2. "Was zahlt dir ein Kunde im ersten Monat? (Erstkauf + alle Upsells in 30 Tagen)"
3. "Was sind deine Cost of Goods Sold (COGS) auf diesen Umsatz? (Liefer-Hardcosts, nicht Miete/Verwaltung)"
4. "Was ist der Lifetime-Umsatz pro Kunde? (Avg. Vertragsdauer x Monatszahlung + alle Käufe)"

Berechne:
- **CAC** = Akquisitions-Kosten total / Anzahl Kunden
- **30-Tage GP** = Erste-30-Tage-Umsatz minus 30-Tage-COGS
- **PPD (Payback Period)** = wann GP > CAC
- **LTGP** = Lifetime Revenue × Gross Margin
- **30-Tage GP / CAC Ratio** → bestimmt CFA-Level

**CFA-Level-Klassifikation:**
| Level | Ratio | Bedeutung |
|---|---|---|
| 0 | LTGP < 3× CAC | Kein tragbares Geschäft |
| 1 | LTGP > 3× CAC, 30d GP < CAC | Profitabel, aber Cash-Flow-Problem |
| 2 | 30d GP > CAC | Free Customers (CAC selbst-finanziert) |
| 3 | 30d GP > 2× CAC | Unlimited Scale (Verdopplung pro Reinvestment-Zyklus) |

Speichere `00-diagnostic.md` mit Ist-Zahlen und Soll-Level.

Wenn der User keine echten Zahlen hat: Mit `[ANNAHME]` markieren und Branchen-Benchmark einsetzen. Niemals als "deine Zahlen" verkaufen.

### Phase 2: Attraktions-Offer designen

**Ziel:** CAC liquidieren. Frontend-Offer auswählen, der mehr Leads zu niedrigeren Kosten bringt.

Lies `references/02-attraction-offers.md`. Stelle die 6 Mechanismen vor (jeweils 1-2 Sätze) und frage den User, welcher zu seinem Business passt:

1. **Win Your Money Back:** Kunde zahlt vorab, kann Geld zurückverdienen wenn er ein Ziel erreicht
2. **Free Giveaway:** Verlosung des großen Preises, alle anderen kriegen Discount-Offer
3. **Decoy Offer:** Billiges Frontend-Angebot, sichtbares Premium daneben das mehr Leute kaufen
4. **Buy X Get Y Free:** Kauf Quantität, kriege gratis dazu (ideal für Vorab-Cash)
5. **Pay Less Now or Pay More Later:** Sofort-Discount mit Verfallsdatum
6. **Free with Consumption:** Großzügiges Gratis-Material, das auf teures Backend hinführt

**Decision-Logik:**
- B2C Local Service mit Termin-Show-Ups → Win Your Money Back oder Free Trial mit Penalty
- E-Commerce/Produkt → Buy X Get Y Free oder Decoy
- Coaching/Education mit Community → Free Giveaway oder Free with Consumption
- High-Ticket B2B → Decoy oder Pay Less Now

Mit User: Mechanismus wählen, dann konkret ausgestalten:
- Was genau ist die Action / der Bonus?
- Welcher Preis-Anker (50%+ Discount oder Free)?
- Welche Friction-Filter (Qualifizierung) nach Lead-Capture?
- Wie wird der Cash-Mechanismus konkret gemacht?

Output: `01-attraction-offer.md`

### Phase 3: Upsell-Sequenz designen

**Ziel:** Gross Profit pro Kunde maximieren in den ersten 30 Tagen.

Lies `references/03-upsell-offers.md`. Stelle die 4 Mechanismen vor:

1. **Classic Upsell:** Lösung des nächsten natürlichen Problems direkt nach Erstkauf
2. **Menu Upsell:** Mehrere Optionen, du sagst Kunde was er NICHT braucht (Vertrauen)
3. **Anchor Upsell:** Premium zuerst zeigen, Core-Offer wirkt als Schnäppchen
4. **Rollover Upsell:** Erstkauf-Betrag als Credit auf Folge-Offer anrechnen

**Timing ist kritisch.** Frage den User: Wann ist der nächste natürliche Schmerzpunkt?

5 Upsell-Fenster (in Reihenfolge der Effektivität):
1. **Sofort nach Erstkauf** wenn ein neues Problem entsteht (nicht wenn das gerade gelöste Problem nochmal angesprochen wird)
2. **Next Step (24-72h)** zum nächsten logischen Schritt
3. **First Big Win** wenn Kunde Ergebnis sieht
4. **Mittelpunkt** der Programm-Laufzeit
5. **Last Chance** vor Programm-Ende (schwächstes Fenster, wenn alles andere verpasst)

Mit User: 1-2 Mechanismen wählen, Upsell-Item definieren, Timing festlegen.

Output: `02-upsell-sequence.md`

### Phase 4: Downsell-Flow designen

**Ziel:** Conversions maximieren. Wenn jemand Nein sagt, was bieten wir als nächstes an?

Lies `references/04-downsell-offers.md`. Die 3 Mechanismen:

1. **Payment Plan Downsell:** Gleiches Produkt, gleicher Preis, aufgeteilt auf Raten
2. **Free Trial mit Penalty:** "Wenn du X tust, war es gratis. Wenn nicht, kostet es Y"
3. **Feature Downsell:** Etwas Wertvolles weglassen für kleine Preisreduktion (steuert Käuferbias)

**Reihenfolge des Downsell-Flows:**
1. Erst Payment Plan anbieten (Vollpreis bleibt)
2. Wenn nein, Free Trial mit Penalty
3. Wenn nein, Feature Downsell auf nächste Stufe

Mit User: Welche Stufen? Welches Feature wird weggelassen pro Stufe? Wie viel Preis je Stufe?

Output: `03-downsell-flow.md`

### Phase 5: Continuity-Offer designen

**Ziel:** Cash Flow stabilisieren und letzten Verkaufsmoment nutzen.

Lies `references/05-continuity-offers.md`. Die 3 Mechanismen:

1. **Continuity Bonus:** Sign-up heute = wertvoller Bonus gratis dazu
2. **Continuity Discount:** Free-Months am Ende oder als First-Month-Free wenn sie X Monate bleiben
3. **Waived Fee:** Hohe Onboarding-Fee wird erlassen wenn Kunde Mindest-Laufzeit committed

Mit User: Existiert schon ein Continuity-Modell oder bauen wir neu? Welcher Mechanismus passt zur Service-Logik?

Output: `04-continuity-offer.md`

### Phase 6: Money-Model-Canvas zusammensetzen

**Ziel:** Alle 4 Prongs auf einer Seite, mit Math-Validierung.

Lies `templates/money-model-canvas.md`. Fülle aus:
- Attraction (Mechanismus, Offer, Preis, Bonus)
- Upsell (Mechanismus, Offer, Timing, Preis)
- Downsell (Stufen 1-3 mit Preisen)
- Continuity (Mechanismus, Monatsrate, Mindest-Term)
- Math-Snapshot:
  - Take-Rate Frontend × Avg-Cart × COGS = neue 30-Tage GP
  - 30-Tage GP / CAC = neue CFA-Ratio
  - Rote Flagge wenn < 1, gelbe Flagge wenn 1-2, grün wenn >2

Wenn Math nicht aufgeht: Iteriere mit User. Optionen:
- Höherer Frontend-Preis
- Mehr Take-Rate auf Upsell
- Stärkere Continuity-Conversion
- Anderen Attraction-Mechanismus

Output: `money-model-canvas.md`

### Phase 7: Implementation-Plan

**Ziel:** Realistischer Rollout, der das aktuelle Business nicht bricht.

**Kernregel (Hormozi):** Nur ONE Mechanismus auf einmal launchen. Je mehr Komplexität, desto mehr Bruchstellen.

Lies `templates/implementation-plan.md`. Erstelle 30/60/90:
- **Tag 1-30:** EIN Mechanismus live (meist Continuity oder einfachster Upsell)
- **Tag 31-60:** Zweiter Mechanismus dazu, plus Tracking
- **Tag 61-90:** Dritter dazu, plus Optimierung der ersten beiden

Pro Phase: Was muss gebaut werden (Tech, Copy, Sales-Training, GHL-Setup falls Plattform), Owner-Action, Erfolgs-Metric.

Output: `implementation-plan.md`

### Phase 8: Deliverables und Dashboard

1. Generiere `money-model.docx` aus `money-model-canvas.md` für Client-Übergabe (siehe `references/docx-generation.md` aus Agency OS root falls vorhanden)
2. Wenn `agency-dashboard.html` existiert: Money-Model-Section ergänzen mit Canvas-Inhalt (nicht nur Summary-Card)
3. Auto-Open `money-model-canvas.md` im Editor
4. Footer aller Deliverables: "Built with Agency OS . AI Lead Builder"
5. Frage: "Soll ich das mit der critique-Skill auf Schwachstellen prüfen?"
6. Wenn ja: Critique-Pass über Canvas mit Fokus auf Math-Logik und Marktrealismus

---

## Zentrale Prinzipien (für alle Phasen)

Aus `references/06-design-rules.md`:

1. **Simple scales, fancy fails.** Weniger Offer-Komponenten = weniger Bruchstellen. Maximiere Cash mit Minimum-Komplexität.
2. **Sell at the point of greatest deprivation.** Nicht direkt nach Sättigung upsellen.
3. **Free oder discount nur als Verhaltens-Trigger.** Kein 10-20% Discount, der ändert kein Verhalten. 50%+ oder gratis.
4. **Free splittert die Offer.** Nie das Core-Produkt verschenken, sondern ein Teil davon (Onboarding, Trial-Phase, einzelnes Modul).
5. **Affiliate-Produkte können Lücken füllen.** Wenn eigener Upsell fehlt, Buy X Get Y Free mit fremdem Produkt anbieten.
6. **Card on file ist Gold.** Selbst $1 Discount-Offer rechtfertigt Karten-Capture für späteren One-Click-Upsell.
7. **Friction NACH der Flow-Generation.** Erst Strom rein, dann Filter setzen, nicht andersrum.
8. **Attraction-Mechanismen können auch Upsells sein.** Buy X Get Y Free funktioniert beim Erstkauf UND beim Verlängern.

---

## Cross-Skill-Integration

- **Wenn `offer-architect`-Skill aktiv ist (Build 3 Output existiert):** Lese `offer/offer-output.md` und nimm das als Basis. Money Model ergänzt den Offer um Sequenz-Logik, ersetzt ihn nicht.
- **Wenn `funnel-architect`-Skill aktiv ist (Build 4 Output existiert):** Money-Model-Mechanismen sind Input für die Funnel-Page-Hierarchie. Nach Money-Model-Bau: User fragen, ob Funnel angepasst werden soll.
- **Critique-Skill am Ende:** Pressure-Test mit ICA-Lens (würde der Avatar diese Sequenz wirklich durchlaufen?) und Math-Lens (sind Take-Rates realistisch?).

---

## Wenn der User schon Material aus dem Hormozi-Buch hat

Wenn der User bereits Notizen, einen ausgefüllten Canvas oder ein bestehendes Modell mitbringt: Nicht von vorn anfangen. Lese das mitgegebene Material, identifiziere die Lücken (welcher der 4 Prongs fehlt, wo ist das Math noch nicht durchgerechnet), und fokussiere die Coaching-Session auf diese Lücken.
