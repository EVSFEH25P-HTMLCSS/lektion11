---
author: Lektion 11
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 11

Hej och välkommen!

## Dagens agenda

1. Frågor och repetition
2. Fortsättning gruppövning
3. Introduktion till webbtillgänglighet
4. .gitignore
5. Eget arbete med handledning

---

# Fråga

Om vi ska söka information för den teoretiska uppgiften utöver kursmaterialet behöver vi referera till det på någon sätt?

# Svar

Nej, det är inte nödvändigt.

---

# Fråga

Om jag vill presentera min uppgift för att uppnå VG kraven behöver jag anmäla på något sätt att jag vill presentera?

# Svar

Ja! Jag kommer skicka ut ett meddelande inom kort där man kan anmäla sig. Man får ångra sig, anmälan är mest för att avgöra ungefär hur lång tid och i vilken ordning vi kör redovisningar.

---

# Projekthantering

**Innan:** "Det här verktyget är fantastiskt! Superbra gränssnitt."

**Efter:** "Min chef frågade om jag hade gått en ledarskapsutbildning. Nej, jag hade bara äntligen koll på alla projekt."

---

# Marknadsföringsverktyg

**Innan:** "Bästa marknadsföringsplattformen jag använt."

**Efter:** "Kunden sa 'Hur har ni råd med en hel marknadsbyrå?' Vi är fortfarande bara två personer."

---

# Online-kurs

**Innan:** "Riktigt bra kurs med mycket innehåll. Rekommenderas varmt!"

**Efter:** "Tredje kunden på rad frågade om jag kunde ta deras kompis också. Min väntelista är nu tre månader lång."

---

# Bokföringstjänst

**Innan:** "Smidig tjänst som sparar tid. Toppen!"

**Efter:** "Revisorn trodde jag hade anställt en ekonomiassistent. Jag bara log och bokade semester för första gången på två år."

---

# Vad är webbtillgänglighet?

Webbtillgänglighet handlar om att göra webbplatser användbara för alla människor, oavsett förmåga eller funktionsvariation.

- Syn- och hörselnedsättningar
- Motoriska funktionsnedsättningar
- Kognitiva funktionsnedsättningar
- Tillfälliga begränsningar (bruten arm, solljus)
- Situationella begränsningar (bullrig miljö, långsam uppkoppling)

---

# Varför är tillgänglighet viktigt?

**Lagkrav:**
- I Sverige: Lagen om tillgänglighet till digital offentlig service (DOS-lagen)
- EU: European Accessibility Act (EAA)
- Webb-direktivet

**Andra skäl:**
- Etiskt ansvar och inkludering
- Bredare målgrupp och fler användare
- Bättre SEO och sökbarhet
- Bättre användbarhet för alla

---

# WCAG - Web Content Accessibility Guidelines

Internationell standard för webbtillgänglighet med fyra grundprinciper:

1. **Perceivable** (Uppfattbar) - Information måste kunna uppfattas
2. **Operable** (Hanterbar) - Gränssnittet måste vara användbart
3. **Understandable** (Begriplig) - Information och funktioner måste vara förståeliga
4. **Robust** (Robust) - Innehåll måste fungera med olika tekniker

---

# WCAG Konformitetsnivåer

- **Nivå A** - Grundläggande tillgänglighet (minimikrav)
- **Nivå AA** - Acceptabel tillgänglighet (vanligast i lagkrav)
- **Nivå AAA** - Optimal tillgänglighet (högsta standard)

---

# Semantisk HTML

Använd rätt HTML-element för rätt ändamål:

```html
<!-- Dåligt -->
<div onclick="submitForm()">Skicka</div>

<!-- Bra -->
<button type="submit">Skicka</button>

<!-- Semantiska element -->
<header>, <nav>, <main>, <article>, <section>, <aside>, <footer>
<h1> till <h6> i rätt ordning
<button>, <a>, <input>, <label>
<strong>
```

---

# ARIA - Accessible Rich Internet Applications

ARIA-attribut hjälper skärmläsare förstå dynamiskt innehåll:

```html
<!-- Roller -->
<div role="navigation">...</div>

<!-- Tillstånd och egenskaper -->
<button aria-expanded="false" aria-controls="menu">
  Meny
</button>

<!-- Live-regioner -->
<div aria-live="polite" aria-atomic="true">
  Meddelande kommer här
</div>
```

**OBS:** Använd semantisk HTML först, ARIA endast när nödvändigt!

---

# Alt-text för bilder

Alla bilder ska ha alternativtext:

```html
<!-- Informativ bild -->
<img src="chart.png" alt="Försäljningsdiagram som visar 30% ökning 2024">

<!-- Dekorativ bild -->
<img src="decoration.png" alt="">

<!-- Funktionell bild (länk/knapp) -->
<a href="/home">
  <img src="logo.png" alt="Startsida">
</a>
```

---

# Färgkontrast

Text måste ha tillräcklig kontrast mot bakgrunden:

**WCAG AA-krav:**
- Normal text: minst 4.5:1
- Stor text (18pt+ eller 14pt+ bold): minst 3:1
- UI-komponenter och grafik: minst 3:1

**Verktyg:**
- WebAIM Contrast Checker
- Browser DevTools (Lighthouse)
- Contrast Ratio plugin

---

# Tangentbordsnavigering

All funktionalitet måste kunna användas med tangentbord:

**Viktiga krav:**
- Använd `<button>`, `<a>`, och `<input>` (får fokus automatiskt)
- Synlig fokusindikator (`:focus` och `:focus-visible`)
- Logisk tab-ordning (följ DOM-ordning eller använd `tabindex`)
- Undvik tangentbordsfällor

```css
button:focus-visible {
  outline: 2px solid #0ea5e9;
  outline-offset: 2px;
}
```

---

# Formulärtillgänglighet

Gör formulär användbara för alla:

```html
<!-- Koppla labels till inputs -->
<label for="email">E-postadress</label>
<input type="email" id="email" name="email" required>

<!-- Gruppera relaterade fält -->
<fieldset>
  <legend>Leveransadress</legend>
  <!-- fält här -->
</fieldset>

<!-- Tydliga felmeddelanden -->
<input type="text" id="name" aria-describedby="name-error">
<span id="name-error" role="alert">Namnet måste vara minst 2 tecken</span>
```

---

# Headings och struktur

Använd rubriker för att skapa en logisk struktur:

```html
<h1>Huvudrubrik (endast en per sida)</h1>
  <h2>Sektion 1</h2>
    <h3>Undersektion 1.1</h3>
    <h3>Undersektion 1.2</h3>
  <h2>Sektion 2</h2>
    <h3>Undersektion 2.1</h3>
```

**Viktigt:**
- Hoppa inte över nivåer (h1 → h3)
- Använd inte rubriker enbart för styling
- Tydliga hierarkier hjälper alla användare

---

# Länkar och knappar

Gör tydliga och beskrivande länkar:

```html
<!-- Dåligt -->
<a href="/article">Klicka här</a>
<a href="/more">Läs mer</a>

<!-- Bra -->
<a href="/article">Läs artikeln om webbtillgänglighet</a>
<a href="/more">Läs mer om WCAG-riktlinjer</a>

<!-- Öppnas i ny flik? Informera! -->
<a href="/external" target="_blank">
  Extern länk (öppnas i ny flik)
  <span aria-label="öppnas i ny flik"></span>
</a>
```

---

# Vanliga tillgänglighetsfel

1. **Saknad alt-text** på bilder
2. **Låg färgkontrast** mellan text och bakgrund
3. **Inte tangentbordsnavigering** (div som knapp)
4. **Saknade labels** på formulärfält
5. **Dålig rubrikhierarki** (hoppar nivåer)
6. **Saknad fokusindikator** eller synlig fokus
7. **Endast färg för information** (röd = fel)
8. **Automatisk mediaspelning** utan kontroll

---

# Testverktyg för tillgänglighet

**Automatiska verktyg:**
- Lighthouse (Chrome DevTools)
- WAVE (Web Accessibility Evaluation Tool)
- axe DevTools
- Pa11y

**Manuella tester:**
- Tangentbordsnavigering (använd endast Tab, Enter, Space)
- Skärmläsare (NVDA, JAWS, VoiceOver)
- Zoom till 200% (text ska fortfarande vara läsbar)
- Kontrastmätning

---

# Praktiska tips

- **Testa tidigt och ofta** - lättare att fixa direkt än i efterhand
- **Använd semantisk HTML** - ger mycket gratis tillgänglighet
- **Tänk på tangentbordet** - kan du använda sidan utan mus?
- **Testa med riktiga användare** - automatiska verktyg hittar inte allt
- **Dokumentera** - gör tillgänglighetsdeklaration
- **Lär dig mer** - tillgänglighet är en kontinuerlig process

---

# Resurser

**Dokumentation:**
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/)
- [MDN Web Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [WebAIM](https://webaim.org/)

**Svenska resurser:**
- [Digg - Webbriktlinjer](https://www.digg.se/webbriktlinjer)
- [Funka - Tillgänglighetsbloggen](https://www.funka.com/bloggar/)

**Verktyg:**
- [WAVE](https://wave.webaim.org/)
- [Contrast Checker](https://webaim.org/resources/contrastchecker/)
