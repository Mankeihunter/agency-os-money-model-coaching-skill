# Foundation Math: CAC, GP, PPD, CFA

Die drei Zahlen, die alles entscheiden. Wenn der User diese nicht versteht oder nicht messen kann, kann er kein Money Model bauen.

---

## CAC (Customer Acquisition Cost)

**Definition:** Alle Kosten, um einen neuen Kunden zu gewinnen, geteilt durch Anzahl neuer Kunden.

**Was rein gehört:**
- Werbe-Budget (Media-Spend)
- Lohn der Marketing-Leute (anteilig)
- Software-Kosten (CRM, Email, Ads-Tools)
- Sales-Provisionen
- Sales-Manager-Lohn (anteilig)

**Faustregel:** Wenn ich einen weiteren Kunden mehr verkaufe, welche Kosten steigen? Das ist CAC.

**Was NICHT rein gehört:**
- Miete
- Buchhaltung
- General Overhead

**Zwei Versionen:**
- **Media CAC:** Nur Werbe-Spend / neue Kunden (für Ad-Optimierung)
- **Fully Loaded CAC:** Alle Akquisitions-Kosten / neue Kunden (für Geschäfts-Entscheidungen)

**Beispiel-Rechnung Outreach-Modell:**
- $200 Software + $3.000 Cold-Email-Kraft + 8 Verkäufe × $100 Provision = $4.000
- 8 neue Kunden
- CAC = $500

**Beispiel-Rechnung Paid-Ads-Modell:**
- $4.000 Media-Buyer + $20.000 Ad-Spend + 10 × $1.000 Provision + $1.000 Software = $35.000
- 10 Kunden
- CAC = $3.500

---

## GP (Gross Profit)

**Definition:** Umsatz minus Cost of Goods Sold (COGS).

COGS = die variablen Kosten, die pro verkaufter Einheit anfallen. Wenn ich eine weitere Einheit verkaufe, was kostet diese eine Einheit zusätzlich?

**Service-Business Beispiel:**
- Kunde zahlt $3.000/Monat
- 1 Account-Manager kostet $6.000/Monat und betreut 10 Kunden
- Cost-per-Client = $600
- GP pro Kunde = $2.400
- Gross Margin = 80%

**Faustregel Hormozi:** Service-Business braucht mindestens 80% Gross Margin, sonst skaliert es nicht.

**Wichtig:** GP ist NICHT Net Profit. Aus GP zahlst du noch Miete, Admin, Marketing-Overhead. Bei 80% GP landest du oft bei 30% Net Margin.

**3 Hebel zum Erhöhen (without Preisanpassung):**
- **More:** Mehr Quantität oder Dauer (Bulk, Verlängerung)
- **Better:** Höhere Qualitätsstufe (Premium-Variante)
- **New:** Neues Produkt dazu (Cross-Sell)

---

## LTGP (Lifetime Gross Profit)

**Definition:** Lifetime Revenue × Gross Margin

**Mindest-Ratio:** LTGP / CAC > 3:1

Wenn das nicht erreicht wird, ist das Geschäft nicht tragfähig. Beispiel Hormozi-Meal-Business:
- $500 Lifetime Revenue × 20% Margin = $100 LTGP
- $100 CAC
- LTGP/CAC = 1:1 → Geschäft kollabierte, wurde geschlossen

Für Tragfähigkeit hätte LTGP $300+ sein müssen, also $1.500 Lifetime Revenue.

---

## PPD (Payback Period)

**Definition:** Wie viele Monate, bis kumulative GP > CAC.

**Berechnung:**
- Monat 1: GP - CAC = ?
- Monat 2: GP zusätzlich
- ...bis Summe > 0

**Wichtig:** Auf GP rechnen, nicht auf Revenue. Sonst Selbsttäuschung.

**Beispiel:**
- CAC = $160
- Monatszahlung = $100, COGS = $20, also GP/Monat = $80
- Monat 1: -$160 + $80 = -$80
- Monat 2: -$80 + $80 = $0 → Payback Period = 2 Monate

**Hebel zur Verkürzung:**
- Initiation Fee / Onboarding Fee / First-and-Last Payment auf Monat 1 verschieben
- Upsells in den ersten 30 Tagen
- Höhere Frontend-Preise

---

## CFA (Customer Financed Acquisition)

Das Ziel des ganzen Money Models. 3 Levels:

### Level 1: Profitable Business
- LTGP > 3× CAC
- Aber 30-Tage GP < CAC
- **Problem:** Cash-Flow-Constraint. User braucht Eigenkapital, Kredit oder Investoren, um zu wachsen.

### Level 2: Free Customers
- 30-Tage GP > CAC
- Akquisition zahlt sich selbst zurück innerhalb 30 Tage
- **Vorteil:** Kreditkarte 30 Tage zinsfrei nutzen, dann zurückzahlen, dann nochmal nutzen. Unbegrenzt skalierbar bis zu Operations-Kapazität.

### Level 3: Unlimited Scale
- 30-Tage GP > 2× CAC
- Jeder akquirierte Kunde finanziert seine eigene Akquisition + die eines weiteren Kunden
- **Effekt:** Mathematische Verdopplung pro Reinvestment-Zyklus. Bei 30-Tage-Zyklus = Verdopplung pro Monat.

**Beispielmath Level 3:**
- Monat 1: 1 Kunde × $1.000 GP = $1.000 (genug für 2 weitere CACs à $500)
- Monat 2: 2 Kunden = $2.000 (genug für 4)
- ... Monat 12: 4.096 Kunden

**Hormozis Anspruch:** Solange du Level 3 hältst, ist Operations und Markt-Größe das Limit, nicht Cash.

---

## Diagnose-Fragen für die Coaching-Session

Wenn der User echte Zahlen liefert:

1. **CAC ermitteln:**
   - "Wie viele neue Kunden hattest du letzten Monat?"
   - "Was hast du gesamt für Marketing + Sales-Provision + Tools ausgegeben?"
   - CAC = Ausgaben / Kunden

2. **30-Tage GP ermitteln:**
   - "Was zahlt ein neuer Kunde durchschnittlich in den ersten 30 Tagen?"
   - "Was hast du an Hardcost / Liefer-Aufwand für diese 30 Tage?"
   - 30d GP = Revenue - COGS

3. **Lifetime ermitteln:**
   - "Wie lange bleibt ein Kunde durchschnittlich?"
   - "Was zahlt er insgesamt?"
   - LTGP = Lifetime Revenue × Gross Margin

4. **CFA-Level klassifizieren:**
   - Wenn LTGP/CAC < 3 → Level 0 (Geschäft nicht tragfähig, Money Model löst das nicht)
   - Wenn LTGP/CAC > 3, aber 30d GP < CAC → Level 1 (Money Model nötig)
   - Wenn 30d GP zwischen 1×CAC und 2×CAC → Level 2
   - Wenn 30d GP > 2× CAC → Level 3 (Glückwunsch, Skill kann optimieren statt umbauen)

Wenn User keine Zahlen hat:
- Branchen-Benchmark einsetzen mit `[ANNAHME]`
- Niemals als "deine Zahlen" verkaufen
- Erste Action im Implementation-Plan = Tracking aufsetzen

---

## Häufige Mess-Fehler (vom User aufzudecken)

1. **Revenue statt GP rechnen:** "Mein Frontend macht $200 zurück, CAC ist $150" → Aber wenn COGS = $80, dann ist GP nur $120, also nicht profitabel.
2. **Lifetime statt 30-Tage:** Man kann ein Level-1-Geschäft haben mit 12-Monate-Payback und denken man sei sicher. Cash-Flow killt einen trotzdem.
3. **Marketing-Manager-Lohn nicht in CAC:** Zu niedrig gerechneter CAC führt zu zu optimistischen Skalierungs-Plänen.
4. **Bezahltes Trial nicht als COGS rechnen:** Wenn ein 7-Tage-Trial Liefer-Kosten hat aber kein Revenue, gehört das in COGS, nicht woanders hin.
