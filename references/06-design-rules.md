# Money Model Design-Regeln

Übergeordnete Prinzipien, die in JEDER Phase gelten und am Ende vor Implementation nochmal gegen das Modell gehalten werden.

---

## 1. Simple Scales, Fancy Fails

Je weniger Komponenten dein Money Model hat, desto weniger kann brechen. Die meisten User wollen sofort 4-6 Mechanismen, das ist ein Fehler.

**Praxis-Regel:** Starte mit 1-2 Mechanismen. Erst wenn die laufen, layer mehr drauf.

---

## 2. Sell at the Point of Greatest Deprivation

Verkaufe nicht direkt nach Sättigung. Wenn der Kunde gerade sein Problem gelöst hat, ist er nicht offen für mehr vom Gleichen.

**Anwendung:**
- Direkt nach Erstkauf: Nur upsellen, wenn der Erstkauf ein NEUES Problem öffnet
- Nach First-Big-Win: Sofort upsellen, weil neue Probleme entstehen
- Halfway-Point: Stark, weil Kunde Schwung nicht verlieren will

---

## 3. Free oder Heavy Discount, nichts dazwischen

10-20% Discount ändert kein Verhalten. Es zerstört nur Marge. Ziel ist Verhaltens-Änderung: Leute, die sonst Nein gesagt hätten, sagen Ja.

**Schwellwerte:**
- 50%+ Discount auf bekanntes Item
- 100% Free auf splittered Asset
- Bonus-Stack mit klar nachweisbarem Marktwert

---

## 4. Splittere die Offer, verschenke nie das Core-Produkt

Free funktioniert auf Teil-Komponenten, nicht auf dem Hauptangebot. Wenn du das Hauptangebot verschenkst, hast du nichts mehr zu verkaufen.

**Beispiele:**
- Onboarding gratis (Teil), Programm bezahlt (Core)
- Modul 1 gratis (Teil), Module 2-12 bezahlt (Core)
- Audit gratis (Teil), Implementation bezahlt (Core)

---

## 5. Affiliate-Produkte können Lücken füllen

Wenn dein eigener Stack noch nicht den passenden Mechanismus hat (z.B. Buy X Get Y Free, aber dir fehlt das Y): Nutze fremdes Produkt mit Affiliate-Marge.

**Use Cases:**
- Du hast Coaching, aber kein Tool zum dranhängen → Affiliate auf passendes SaaS
- Du hast Service, aber kein Buch / keinen Course → Affiliate auf passendes Standard-Asset
- Du hast Membership, aber keine physischen Produkte → Affiliate-Bundle als Bonus

Vorteil: Null Operations-Last, sofort verfügbar.

---

## 6. Card on File ist Gold

Jeder Mechanismus, der Kreditkarte einsammelt, multipliziert spätere Conversion-Rates auf Upsells.

**Implementation:**
- Selbst bei $1-Discount-Offer: Karte hinterlegen lassen
- One-Click-Upsell-Pages nutzen
- Bei Free-Trial-mit-Penalty: Karte ist Pflicht
- Sales-Calls: "Kann ich Karte hinterlegen, falls wir Termin machen?" als Standard-Skript

---

## 7. Friction NACH Flow generieren, nicht vorher

Reihenfolge im Funnel-Aufbau:
1. **Flow:** Big-Magnet, niedrige Hürde, viele Leads
2. **Monetize:** Sales-Mechanismus monetarisiert was reinkommt
3. **Friction:** Filter (Targeting, Qualifizierung, Steps) erst NACHDEM die ersten beiden funktionieren

Klassischer Fehler: Man baut zu viele Filter vorher, der Funnel hat keinen Flow, man kann nichts mehr optimieren.

---

## 8. Mechanismen sind nicht in Schubladen, sondern austauschbar

Ein Attraction-Mechanismus kann auch als Upsell dienen. Ein Continuity-Mechanismus kann am Frontend eingesetzt werden. Es gibt keine Regel, was wo hingehört.

**Beispiele:**
- Buy X Get Y Free als Renewal-Trigger im 11. Monat einer Subscription = Upsell
- Continuity Bonus als Sign-Up-Trigger am Frontend = Attraction
- Free Giveaway nach Erstkauf für Bestandskunden = Upsell-Trigger

---

## 9. Start mit niedrigen Preisen, dann hochstufen

Wenn der User noch nie einen bestimmten Mechanismus betrieben hat: Erst mit niedrigerem Preis testen. Wenn Conversions kommen, schrittweise hoch.

**Risiko-Logik:**
- Pre-Pay-Discount-Differenz vs. Plan-Sum = Markt-Test, was zahlbar ist
- Stufen-Anhebung: alle 30-60 Tage 10-20% hochsetzen, bis Conversion-Rate sinkt
- Letzter haltbarer Preis = aktuelles Markt-Maximum

---

## 10. Innovate The Model, Don't Just Compete

Hormozi-Beobachtung: CACs sind in einer Branche oft sehr ähnlich. Was unterscheidet, ist 30-Tage-GP pro Kunde. Je besser dein Money Model im Vergleich zur Branche, desto weniger Wettbewerb spürbar.

**Praxis:**
- Beobachte Branchen-Standard, mach das Gegenteil oder das Ungewöhnliche
- Übertrage Mechanismen aus FREMDEN Branchen (Hormozis Tipp: "Nimm Mechanismen von Rental-Cars und nutze sie in Insurance")
- Erste in deinem Markt, der den Mechanismus etabliert, rakelt 80% des Profits ab, bevor andere kopieren

---

## Pre-Implementation Checklist

Vor dem Launch eines Money Models, gegen jede Regel checken:

- [ ] Maximal 2 Mechanismen im ersten Launch (Simple Scales)
- [ ] Upsell-Timing nutzt mindestens eines der ersten 4 Fenster (nicht nur Last-Chance)
- [ ] Discount/Free ist 50%+ oder splittered Asset (nicht Mid-Range-Discount)
- [ ] Card-Capture-Mechanismus an Tag 1 ist eingebaut
- [ ] Affiliate-Lücken identifiziert und entschieden (eigene oder fremde)
- [ ] Friction-Filter sind NACH Flow geschaltet, nicht davor
- [ ] Pricing-Test-Plan steht (alle 30-60 Tage anheben oder testen)
- [ ] Math-Validierung: 30-Tage GP > 2× CAC im Best-Case-Szenario
- [ ] Math-Validierung: 30-Tage GP > 1× CAC im Worst-Case-Szenario
- [ ] Implementation startet mit EINEM Mechanismus, nicht allen gleichzeitig
