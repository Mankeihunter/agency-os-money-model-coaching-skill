# Money Model Canvas: {{Business-Name}}

**Datum:** {{Datum}}
**Workspace:** {{Workspace-Slug}}
**Owner:** {{Owner-Name}}
**Aktueller CFA-Level:** {{Level X}}
**Soll-CFA-Level:** {{Level Y}}

---

## 1. Attraktions-Offer (Frontend)

**Mechanismus:** {{Win Your Money Back / Free Giveaway / Decoy / Buy X Get Y / Pay Less Now / Free with Consumption}}

**Offer-Beschreibung:**
{{1-2 Sätze, was der Kunde konkret bekommt}}

**Preis-Anker:**
- Originalwert: $___
- Verkaufspreis: $___
- Discount/Free-Mechanik: {{Beschreibung}}

**Cash-Mechanismus:**
- Pre-Pay-Betrag: $___
- Refund-/Credit-Bedingung: {{Beschreibung}}

**Friction-Filter (nach Lead-Capture):**
- {{Qualifizierungs-Schritt 1}}
- {{Qualifizierungs-Schritt 2}}

**Erwartete Take-Rate:** ___% von Leads

---

## 2. Upsell-Sequenz

**Mechanismus:** {{Classic / Menu / Anchor / Rollover}}

**Upsell-Item:**
{{Was wird verkauft, welches Problem löst es nach Erstkauf}}

**Upsell-Fenster:** {{Sofort / Next Step 24-72h / First Big Win / Halfway / Last Chance}}

**Preis:** $___

**Erwartete Take-Rate:** ___% von Frontend-Käufern

**Optional: Zweiter Upsell**
- Mechanismus: ___
- Item: ___
- Preis: $___
- Fenster: ___

---

## 3. Downsell-Flow

```
[Hauptangebot $___]
   ↓ Nein
[Payment Plan: $___ × 3 Monate]
   ↓ Nein
[Stufe 2 (Feature Downsell): $___]
   weglassen: {{Feature}}
   ↓ Nein
[Stufe 3 (Feature Downsell): $___]
   weglassen: {{Feature}}
   ↓ Nein
[Free Trial mit Penalty]
   Required Action: {{Aktion}}
   Penalty bei Nicht-Erfüllung: $___
```

**Erwartete Konversions-Lift:** ___% mehr abgeschlossene Käufe

---

## 4. Continuity-Offer

**Mechanismus:** {{Continuity Bonus / Continuity Discount Variante A oder B / Waived Fee}}

**Subscription-Beschreibung:**
{{Was bekommt der Kunde wiederkehrend}}

**Monatsrate:** $___
**Mindest-Laufzeit:** ___ Monate

**Sign-Up-Boost (wenn Continuity Bonus):**
- Bonus-Item: {{Beschreibung}}
- Real-Markt-Wert: $___
- Sign-Up-Window: {{Zeitraum}}

**Loyalty-Boost (wenn Continuity Discount Variante B):**
- Free-Months am Ende: ___
- Bedingungen: {{Pünktliche Zahlung, Vollpreis, etc.}}

**Erwartete Sign-Up-Rate:** ___% von Frontend-Käufern
**Erwartete Stick-Rate (3 Monate+):** ___%

---

## 5. Math-Snapshot

### Ist-Zustand (vor Money Model)
| Metric | Wert |
|---|---|
| CAC | $___ |
| 30-Tage Revenue/Kunde | $___ |
| 30-Tage COGS/Kunde | $___ |
| 30-Tage GP/Kunde | $___ |
| 30-Tage GP / CAC | ___:1 |
| LTGP/CAC | ___:1 |
| **CFA-Level** | **{{X}}** |

### Soll-Zustand (mit Money Model)
| Metric | Wert |
|---|---|
| CAC | $___ |
| 30-Tage Revenue/Kunde (FE + UP + Cont) | $___ |
| 30-Tage COGS/Kunde | $___ |
| 30-Tage GP/Kunde | $___ |
| 30-Tage GP / CAC | ___:1 |
| LTGP/CAC | ___:1 |
| **CFA-Level** | **{{Y}}** |

### Take-Rate-Annahmen (Worst/Realistic/Best Case)
| Komponente | Worst | Realistic | Best |
|---|---|---|---|
| Frontend Take | ___% | ___% | ___% |
| Upsell Take | ___% | ___% | ___% |
| Continuity Sign-Up | ___% | ___% | ___% |
| 30-Tage GP/Kunde | $___ | $___ | $___ |
| 30-Tage GP/CAC | ___:1 | ___:1 | ___:1 |

**Worst-Case Validierung:** {{Ist Worst-Case noch Level 1? Wenn nein, Modell zu fragil}}

---

## 6. Compliance gegen Design-Regeln

- [ ] Maximal 2 Mechanismen im ersten Launch
- [ ] Upsell-Timing in einem der ersten 4 Fenster
- [ ] Discount/Free 50%+ oder splittered Asset
- [ ] Card-Capture an Tag 1
- [ ] Affiliate-Lücken entschieden
- [ ] Friction NACH Flow geschaltet
- [ ] Pricing-Test-Plan steht
- [ ] Worst-Case Math erlaubt Level 1+
- [ ] Realistic-Case Math erreicht Level 2+
- [ ] Best-Case Math erreicht Level 3

---

## 7. Offene Punkte / Annahmen

| Bereich | Annahme | Validierung-Plan |
|---|---|---|
| {{Bereich}} | {{Annahme}} | {{Wie wird sie validiert? Bis wann?}} |

---

## 8. Visualisierung des Customer-Journeys

```
Lead
 ↓ Ad / Content / Outreach
Attraktion: {{Mechanismus + Preis}}
 ↓
Erstkauf (Take-Rate ___%)
 ↓
Upsell {{Mechanismus}} ({{Fenster}}, Take-Rate ___%)
 ↓ Wenn Nein → Downsell-Flow (Stufe 2 → Stufe 3 → Trial)
 ↓
Continuity Sign-Up ({{Mechanismus}}, Rate ___%)
 ↓
30-Tage-Zyklus: GP $___ vs. CAC $___
 ↓ {{1×, 2×, oder >2× CAC?}}
CFA-Level {{Y}}
```

---

**Footer:** Built with Agency OS . AI Lead Builder
