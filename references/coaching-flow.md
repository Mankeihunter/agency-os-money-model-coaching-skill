# Coaching-Flow: Q&A-Script

Konkrete Gesprächsführung für jede Phase. Diese Datei wird in Phase 0 gelesen und während der Session als Anker genutzt.

**Grundprinzipien:**
- Eine Frage pro Turn, nicht 5 auf einmal
- Wenn der User Zahlen nennt, sofort rechnen und zurückspielen
- Wenn der User unsicher ist, mit Branchen-Annahme weiterarbeiten und das markieren
- Disagree wenn das Modell nicht aufgeht. Nicht zustimmen, nur weil der User es so will.
- Workspace-Kontext nutzen: Wenn aus `owner-profile.md` oder `ica-output.md` Infos vorliegen, einbauen.

---

## Eröffnungs-Sequenz (Phase 0)

**1. Begrüßung + Workspace-Check**
> "Ich öffne dein aktives Workspace, lasse mich kurz schauen ... [tool: lese `brand/_active.md`, `owner-profile.md`].
>
> Okay, du baust gerade an **{Business-Name}**, {Branche aus context.md}, mit Ziel-Kunde {ICA aus ica-output.md}. Wir bauen jetzt ein Money Model dafür, das deine ersten 30 Tage Gross Profit über deinen CAC bringt. Bei richtigem Bauen über 2× CAC, dann skalierst du ohne Cash-Limit.
>
> Bevor wir starten, drei kurze Fragen:"

**2. Modus**
> "Wie tief gehen wir?
>
> 1. Express, 15 Minuten. Nur Attraction + Continuity, mit Annahmen. Gut wenn du nur den Frame willst.
> 2. Standard, 45 Minuten. Alle 4 Prongs mit deinen Zahlen oder Branchen-Benchmarks.
> 3. Deep, 90 Minuten. Volle Math-Validierung + 30/60/90-Implementation-Plan.
>
> Welcher Modus?"

**3. Daten-Check**
> "Hast du echte Zahlen für CAC, Erstkauf-Umsatz und Lifetime-Wert? Oder arbeiten wir mit Branchen-Benchmarks?"

→ Wenn echte Zahlen: weiter zu Phase 1
→ Wenn keine: Branchen-Annahmen anbieten, klar markieren, weiter zu Phase 1

---

## Phase 1: Diagnose

**Frage 1: CAC**
> "Wie viele neue Kunden hast du letzten Monat gewonnen, und was hast du gesamt für Marketing, Sales-Provisionen und Tools ausgegeben?"

**Frage 2: 30-Tage-Umsatz**
> "Was zahlt dir ein neuer Kunde durchschnittlich in den ersten 30 Tagen, einschließlich aller Upsells die heute schon laufen?"

**Frage 3: COGS**
> "Was kostet dich die Lieferung des ersten Monats? Variable Kosten, also pro zusätzlichem Kunden, nicht Miete oder Verwaltung."

**Frage 4: Lifetime**
> "Wie lange bleibt ein Kunde im Schnitt, und was zahlt er insgesamt?"

**Berechnung sofort:**
```
CAC: $___
30-Tage Revenue: $___
30-Tage COGS: $___
30-Tage GP: $___
30-Tage GP / CAC: ___:1

LTV: $___
Gross Margin: ___%
LTGP: $___
LTGP / CAC: ___:1

→ Aktueller CFA-Level: ___
→ Soll-Level: ___
→ Gap: ___
```

**Output speichern:** `money-model/00-diagnostic.md`

**Übergangs-Aussage:**
> "Du bist aktuell auf Level {X}. Um auf Level {X+1} zu kommen, brauchst du {konkreter Hebel: höheren Frontend-Preis / Upsell / Continuity}. Lass uns das jetzt durchgehen."

---

## Phase 2: Attraktions-Offer

**Lese:** `references/02-attraction-offers.md`

**Eröffnung:**
> "Wir starten mit dem Frontend, also dem ersten Berührungspunkt deines Kunden mit Cash. Es gibt 6 Mechanismen. Ich gehe sie schnell durch und sage dir, welche zu deiner Branche passen."

**Mechanismus-Pitch (jeweils 1-2 Sätze):**
1. Win Your Money Back: Pre-Pay mit Goal-Refund
2. Free Giveaway: Verlosung + Discount-Offer für alle anderen
3. Decoy Offer: Premium-Tier neben Core-Tier als Anker
4. Buy X Get Y Free: Quantity-Multiplier mit Pre-Pay-Cash
5. Pay Less Now or Pay More Later: Sofort-Bonus mit Verfallsdatum
6. Free with Consumption: Großzügiges Free-Material vor Premium-Pitch

**Empfehlung-Logik (aus Decision-Matrix):**
> "Für deine Branche {X} würde ich {1.} oder {2.} vorschlagen. Was fühlt sich richtiger an?"

**Wenn User wählt:**
> "Gut. Lass uns das konkretisieren. {Mechanismus-spezifische Folge-Fragen aus Reference-File}"

**Konkretisierungs-Sequenz (Beispiel Win Your Money Back):**
1. "Welche messbare Aktion oder welches Outcome qualifiziert für den Money-Back?"
2. "Was ist ein Pre-Pay-Betrag, den dein Avatar realistisch zahlen würde, ohne dass es ihn umbringt?"
3. "Wenn er das Goal nicht erreicht (Mehrheit), wie nutzt du den Cash? Operations? Reinvest in CAC?"

**Output speichern:** `money-model/01-attraction-offer.md`

---

## Phase 3: Upsell-Sequenz

**Lese:** `references/03-upsell-offers.md`

**Eröffnung:**
> "Jetzt der größte Cash-Hebel: Was bieten wir an, NACHDEM jemand gekauft hat? Hier liegt typischerweise der Sprung von Level 1 auf Level 2 oder 3."

**Schmerzpunkt-Frage:**
> "Direkt nach Erstkauf, was ist das nächste Problem deines Kunden, das jetzt offen ist? Nicht das alte. Das frische."

**Wenn User klares Problem nennt:** Classic Upsell anbieten
**Wenn User unsicher:** Onboarding-Sequenz prüfen
> "Hast du ein Onboarding 24-72h später? Da können wir das nächste Problem identifizieren und sofort upsellen."

**Mechanismus-Auswahl:**
> "Für deinen Fall passt am besten {Classic / Menu / Anchor / Rollover}. Hier sind die Trade-Offs..."

**Timing-Festlegung:**
> "In welchem Fenster setzen wir den Upsell?
> 1. Sofort nach Erstkauf
> 2. Next Step (24-72h)
> 3. First Big Win
> 4. Mittelpunkt
> 5. Last Chance"

**Output speichern:** `money-model/02-upsell-sequence.md`

---

## Phase 4: Downsell-Flow (kann übersprungen werden in Express-Modus)

**Lese:** `references/04-downsell-offers.md`

**Eröffnung:**
> "Wenn jemand Nein sagt zum Hauptangebot, was bieten wir als nächstes an, statt ihn ziehen zu lassen?"

**Tier-Check:**
> "Hast du heute schon 2-3 Tier-Stufen, oder nur eine Variante?"

→ Wenn nur eine: Mit User Stufen 2 und 3 designen
→ Wenn mehrere: Existierende prüfen und in Downsell-Flow einordnen

**Stufen-Logik (Feature Downsell):**
> "Stufe 2: Was lassen wir weg, das wertvoll erscheint, aber dich kaum kostet?"
> "Stufe 3: Was lassen wir weg, das viel Liefer-Aufwand spart und 50%+ Preis-Drop rechtfertigt?"

**Free-Trial-mit-Penalty (optional als letzte Stufe):**
> "Was wäre eine messbare Activation-Aktion, an die wir den Trial koppeln können?"

**Output speichern:** `money-model/03-downsell-flow.md`

---

## Phase 5: Continuity-Offer

**Lese:** `references/05-continuity-offers.md`

**Eröffnung:**
> "Letzter Prong: wiederkehrende Zahlungen. Hast du heute schon Continuity, oder läuft alles auf Einmal-Zahlungen?"

**Wenn keine Continuity existiert:**
> "Lass uns eine bauen. Welcher Service-Aspekt rechtfertigt monatliche Zahlung? Ongoing-Coaching, Community, Tools, Updates?"

**Wenn Continuity existiert:**
> "Welcher Mechanismus boostet das? Continuity Bonus für mehr Sign-Ups? Continuity Discount Variante B für mehr Stick? Waived Fee für längere Commitments?"

**Mechanismus-spezifische Folge-Fragen:**

Continuity Bonus:
> "Was ist ein Bonus-Item mit echtem Marktpreis, das du verschenken kannst, ohne dass es dich operativ frisst?"

Continuity Discount Variante B:
> "Wie lange bleibt dein durchschnittlicher Kunde? Wenn unter 12 Monate, lohnt sich diese Variante nicht."

Waived Fee:
> "Hast du echten Onboarding-Aufwand? Wenn ja, was kostet er dich, und welche Mindest-Laufzeit rechtfertigt das?"

**Output speichern:** `money-model/04-continuity-offer.md`

---

## Phase 6: Money-Model-Canvas zusammensetzen

**Lese:** `templates/money-model-canvas.md`

**Eröffnung:**
> "Lass mich das alles auf eine Seite bringen, dann checken wir die Math."

**Math-Validierung:**
```
Annahmen:
- Frontend Take-Rate: ___% (von 100 Leads kaufen ___ das Frontend)
- Avg Frontend-Cart: $___
- Upsell Take-Rate: ___% (von Frontend-Käufern nehmen ___ den Upsell)
- Avg Upsell-Cart: $___
- Continuity Sign-Up-Rate: ___% (Frontend-Käufer in Continuity)
- Avg Erste-30-Tage Continuity-Cash: $___

Pro 100 Leads:
- Frontend GP: ___ × ($___ - COGS) = $___
- Upsell GP: ___ × $___ = $___
- Continuity GP Monat 1: ___ × $___ = $___
Total 30-Tage GP / 100 Leads: $___

CAC pro Lead: $___
CAC pro Kunde: $___
30-Tage GP pro Kunde: $___
Neue CFA-Ratio: ___:1
```

**Wenn Ratio < 1:** Stop. Iterieren.
> "Die Math geht nicht auf. Wir haben drei Optionen: Frontend-Preis erhöhen, Upsell stärker machen, oder Continuity-Conversion treiben. Wo siehst du am meisten Spielraum?"

**Wenn Ratio 1-2:** Level 2 erreicht.
> "Du bist auf Level 2. CAC selbst-finanziert. Wenn du unbegrenzt skalieren willst, brauchen wir noch einen Mechanismus mehr. Soll ich dir zeigen, wo der Hebel ist?"

**Wenn Ratio > 2:** Level 3 erreicht.
> "Du bist auf Level 3. Bei Reinvestment verdoppelt sich deine Kundenzahl pro 30-Tage-Zyklus. Wir können jetzt auf Implementation."

**Output speichern:** `money-model/money-model-canvas.md`

---

## Phase 7: Implementation-Plan

**Lese:** `templates/implementation-plan.md`

**Eröffnung:**
> "Letzte Phase. Wir schreiben einen Rollout-Plan, der dein aktuelles Geschäft NICHT bricht. Regel: erst EIN Mechanismus live, dann der zweite, dann der dritte."

**Priorisierungs-Frage:**
> "Welcher der 4 Mechanismen ist am einfachsten zu launchen? Meistens Continuity oder ein einfacher Upsell. Was meinst du?"

**Tag 1-30 Plan:**
- Welcher Mechanismus
- Tech-Setup (GHL? Stripe? Webhook?)
- Copy-Bedarf (Sales-Page? Email-Sequenz? SMS?)
- Sales-Training (wenn Sales-Calls)
- Tracking-Setup (CAC, GP, Take-Rate messbar machen)
- Ziel-Metric an Tag 30

**Tag 31-60 Plan:**
- Zweiter Mechanismus
- Erste Optimierung des ersten

**Tag 61-90 Plan:**
- Dritter Mechanismus
- Optimierung der ersten beiden

**Output speichern:** `money-model/implementation-plan.md`

---

## Phase 8: Deliverables und Übergabe

**Sequenz:**

1. `money-model.docx` aus Canvas generieren (anthropic-skills:docx-Skill nutzen)
2. Wenn `agency-dashboard.html` existiert: Money-Model-Section ergänzen
3. Im Editor öffnen: `money-model-canvas.md`

**Frage:**
> "Soll ich das mit der critique-Skill auf Schwachstellen prüfen, bevor du es ausrollst?"

**Wenn Ja:** critique-Skill mit Fokus auf:
- Math-Logik (sind Take-Rates realistisch?)
- ICA-Lens (würde der Avatar diese Sequenz wirklich durchlaufen?)
- Operations-Realismus (kann der Owner das überhaupt liefern?)

**Abschluss:**
> "Money Model fertig. Du startest mit {Mechanismus 1} an Tag 1, dann {Mechanismus 2} ab Tag 31. In 90 Tagen hast du das volle Modell live. Falls du beim Launch ins Stocken kommst, gib mir die echten Zahlen, dann iterieren wir."

---

## Edge Cases

### User hat keine echten Zahlen
- Branchen-Benchmark einsetzen, klar mit `[ANNAHME]` markieren
- Erste Action im Implementation-Plan = Tracking aufsetzen
- Niemals als "deine Zahlen" verkaufen

### User will alle 4 Mechanismen gleichzeitig launchen
- Hart widersprechen: "Das bricht dein Business. Wir launchen einen, dann den zweiten, dann den dritten."
- Wenn der User insistiert: einmal warnen mit konkretem Risk (operationale Last, Tracking-Komplexität, Customer-Confusion). Wenn er trotzdem will, sein Business, sein Risiko.

### User ist auf Level 0 (LTGP < 3× CAC)
- Stoppen. Money Model löst das nicht.
- Verweisen auf: Offer-Architect Skill (Build 3) oder ICA-Skill (Build 2)
- "Bevor wir das Money Model bauen, müssen wir den Offer-Wert pro Kunde fundamental hochziehen. Das machen wir besser über den offer-architect."

### User will Mechanismen aus dem Buch, die nicht hier sind (z.B. Freemium)
- Anerkennen, dass es weitere gibt
- Erklären, dass dieser Skill auf 16 zentrale Mechanismen fokussiert
- Falls User das spezifisch braucht: Mit Eigen-Wissen oder Web-Recherche ergänzen

### User hat Workspace ohne `_active.md`
- Stoppen
- Verweisen auf: agency-os:setup oder agency-os:brand-dna für Workspace-Aufbau
- Coaching kann ohne Workspace-Kontext laufen, aber Output landet dann in einem Standalone-Ordner statt im Workspace
