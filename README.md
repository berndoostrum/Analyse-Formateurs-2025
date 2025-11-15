# AI-Simulatie: Waarmee Komt D66-CDA Na 3 Weken Formatie?

**Een experiment: kan AI voorspellen waar formatiegesprekken toe leiden?**

---

## 🎯 Wat Is Dit?

Dit is een **AI-simulatie van de D66-CDA informatiefase** (12 november - 9 december 2025).

Ik heb AI-agents gemaakt van Rob Jetten, Henri Bontenbal, Sybrand Buma, Dilan Yeşilgöz en Jesse Klaver - gebaseerd op hun persoonlijkheidsprofielen, verkiezingsprogramma's en onderhandelingsstijlen. Vervolgens heb ik de AI 3 weken formatiegesprekken laten simuleren.

**De vraag:** Waarmee komen D66 en CDA na 3 weken vergaderen? Welke "positieve agenda" presenteren ze aan de Tweede Kamer?

---

## 📊 Het Antwoord (TL;DR)

**De AI voorspelt: Een minderheidskabinet D66-CDA-VVD (66 zetels) met wisselende meerderheden.**

**Waarom?**
- VVD sluit GL-PvdA hard uit (Yeşilgöz is onbuigzaam)
- D66 sluit JA21 uit voor kabinet (EVRM-hervorming is rode lijn)
- Logische meerderheidscoalitie (86 zetels) onmogelijk
- Oplossing: minderheidskabinet met per thema andere partners (JA21/BBB op migratie, GL-PvdA op klimaat)

**Belangrijkste compromissen:**
- **Klimaat:** 57,5% minder CO2-uitstoot in 2030 (compromis tussen D66's 60% en VVD's 55%)
- **Stikstof:** 45% minder stikstofuitstoot in 2030 via innovatie + vrijwillige opkoop boeren
- **Basisbeurs:** volledig terug + OV-kaart gratis voor studenten
- **Woningbouw:** 900.000 woningen in 10 jaar via hybrid-model
- **Financiering:** +18,7 mld uitgaven, +14,2 mld inkomsten, -4,5 mld tekort (via tijdelijke schuld)

**Grootste risico:** Eerste Kamer heeft kabinet slechts 20 zetels (18 te kort!) - zeer fragiel.

**Voorspelde levensduur kabinet:** 12-24 maanden

---

## 🔍 Hoe Werkt Dit?

### Stap 1: Persoonlijkheidsprofielen Maken

Ik heb uren onderzoek gedaan naar 6 politici:
- **Rob Jetten (D66):** Flexibility 75/100, Cooperation 78/100, Klimaat prioriteit 95/100
- **Henri Bontenbal (CDA):** Conscientiousness 90/100, Cooperation 85/100, Bescheiden
- **Dilan Yeşilgöz (VVD):** Flexibility 20/100 (zeer onbuigzaam!), Assertiveness 90/100
- **Jesse Klaver (GL-PvdA):** "Geduld als wapen"-strategie, trauma Rutte II
- **Sybrand Buma (Informateur):** Rule of law 100/100, procedureel extreem streng
- **Joost Eerdmans (JA21):** Kingmaker, wil EVRM "moderniseren"

Elk profiel heeft:
- Big Five persoonlijkheidsparameters
- Onderhandelingsparameters (flexibility, cooperation, risk_aversion)
- Thema-prioriteiten (klimaat, migratie, economie, etc.)
- Rode lijnen (niet-onderhandelbaar)
- Karakteristieke citaten (voor realistische dialoog)

📁 **Zie:** `agents/personen/` voor volledige profielen

### Stap 2: Verkiezingsprogramma's Downloaden

Ik heb de échte verkiezingsprogramma's gedownload:
- D66: "Het kan wél" (10 nieuwe steden, 60% klimaat)
- CDA: "Bouwen op vertrouwen" (eco-conservatisme)
- VVD: GL-PvdA uitsluiting, streng migratie
- GL-PvdA: Zeer ambitieus klimaat, vermogensbelasting

📁 **Zie:** `partijen/*/verkiezingsprogramma_2025.pdf`

### Stap 3: Formatie-Context Verzamelen

- Koolmees-rapport (adviseerde D66-CDA "positieve agenda")
- VVD-blokkade GL-PvdA (Yeşilgöz heeft dit expliciet gezegd)
- Wijers-incident ("feeks"-uitspraak)
- Eerste Kamer-samenstelling (GL-PvdA 14, BBB 13)

📁 **Zie:** `formatie/`

### Stap 4: AI-Simulatie Draaien (3 Weken)

**Week 1 (12-18 november):** Verkenning gemeenschappelijke grond
- Meeting 1: Kick-off (6 gemeenschappelijke punten)
- Meeting 2: Woningbouw (hybrid-model 900K woningen)
- Meeting 3: Onderwijs (basisbeurs volledig terug)

**Week 2 (19-25 november):** Lastige punten + uitbreiding
- Meeting 1: Stikstof (moeilijkste thema, compromis 45%)
- Meeting 3: VVD-gesprek (Yeşilgöz sluit GL-PvdA uit, minderheidskabinet-concept)
- Meeting 4: GL-PvdA-gesprek (Klaver weigert formele gedoogsteun)

**Week 3 (26 nov - 9 dec):** Finaliseren & presenteren
- Schrijven "Positieve Agenda" (8 thema's)
- Presentatie Tweede Kamer (9 december, 89 stemmen voor)

📁 **Zie:** `simulaties/` voor volledige transcripten

---

## 📁 Repository Structuur

```
/
├── README.md                       ← Je bent hier
├── SAMENVATTING_2_MINUTEN.md       ← Quick read (500 woorden)
├── SIMULATIE_EINDANALYSE.md        ← **START HIER** (volledige analyse)
├── MEDIA_KIT.md                    ← Voor journalisten (quotes, cijfers)
│
├── agents/                         ← AI-persoonlijkheidsprofielen
│   ├── personen/
│   │   ├── Rob_Jetten.md           ← D66, flexibility 75/100
│   │   ├── Henri_Bontenbal.md      ← CDA, cooperation 85/100
│   │   ├── Dilan_Yesilgoz.md       ← VVD, flexibility 20/100 (!)
│   │   ├── Jesse_Klaver.md         ← GL-PvdA, geduld-strategie
│   │   └── Sybrand_Buma.md         ← Informateur, rule_of_law 100/100
│   └── PROFIELEN_OVERZICHT.md      ← Synthese alle 6 personen
│
├── partijen/                       ← Verkiezingsprogramma's (PDFs)
│   ├── D66/verkiezingsprogramma_2025.pdf
│   ├── CDA/verkiezingsprogramma_2025.pdf
│   ├── VVD/verkiezingsprogramma_2025.pdf
│   └── GroenLinks-PvdA/verkiezingsprogramma_2025.pdf
│
├── simulaties/                     ← **DE SIMULATIE (Hoofdstukken)**
│   ├── week1_meeting1_kickoff.md           ← Eerste gesprek D66-CDA-Buma
│   ├── week1_meeting2_woningbouw.md        ← 900K woningen compromis
│   ├── week1_meeting3_onderwijs.md         ← Basisbeurs volledig terug
│   ├── week1_samenvatting.md               ← Week 1 overzicht
│   │
│   ├── week2_meeting1_stikstof.md          ← Moeilijkste thema (45%)
│   ├── week2_meeting3_gesprek_vvd.md       ← Yeşilgöz: "Geen GL-PvdA"
│   ├── week2_meeting4_gesprek_groenlinks_pvda.md ← Klaver: "Geduld"
│   ├── week2_samenvatting.md               ← Week 2 overzicht
│   │
│   ├── POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md ← **HET EINDRAPPORT**
│   ├── presentatie_tweede_kamer_9_december.md     ← Buma presenteert
│   └── SIMULATION_FRAMEWORK.md             ← Hoe simulatie werkt (technisch)
│
├── formatie/                       ← Formatie-context
│   ├── coalitie_scenarios.md       ← 11 scenario's (minderheidskabinet!)
│   ├── vvd_uitsluiting_groenlinks_pvda.md ← Cruciale blokkade
│   └── verkenners/rapport_koolmees_samenvatting.md
│
└── verkiezingen/                   ← Verkiezingsuitslagen
    └── uitslagen/zetelverdeling_2025.md
```

---

## 🎬 Voor Journalisten: Waar Te Beginnen?

### Optie 1: Quick Read (15 minuten)

1. **Lees dit README** (je bent hier)
2. **Lees:** `SAMENVATTING_2_MINUTEN.md` - 500 woorden, alle kernpunten
3. **Bekijk:** `MEDIA_KIT.md` - kant-en-klare quotes en cijfers

→ Je hebt nu het verhaal: "AI voorspelt minderheidskabinet D66-CDA-VVD met wisselende meerderheden"

### Optie 2: Deep Dive (1-2 uur)

1. **Lees:** `SIMULATIE_EINDANALYSE.md` (volledig) - 18.000 woorden analyse
2. **Kies 2-3 meetings uit:** `simulaties/week2_meeting3_gesprek_vvd.md` (Yeşilgöz onbuigzaam), `simulaties/week2_meeting4_gesprek_groenlinks_pvda.md` (Klaver's geduld)
3. **Lees eindrapport:** `simulaties/POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md`
4. **Bekijk profielen:** `agents/personen/Dilan_Yesilgoz.md` (flexibility=20!), `agents/personen/Henri_Bontenbal.md` (bemiddelaar)

→ Je hebt nu diepgaand begrip van hoe de simulatie werkt en waarom deze uitkomst

### Optie 3: Volledige Simulatie Lezen (4-6 uur)

Lees alle meetings chronologisch:
1. Week 1: `simulaties/week1_*.md` (6 bestanden)
2. Week 2: `simulaties/week2_*.md` (4 bestanden)
3. Eindrapport + presentatie (2 bestanden)
4. Eindanalyse

→ Je hebt het volledige "boek" gelezen - alle dialogen, compromissen, spanningen

---

## 💡 Waarom Is Dit Interessant?

### 1. **Voorspellende Waarde**

Deze simulatie is gemaakt TIJDENS de échte D66-CDA gesprekken (half november 2025).

**Wanneer de échte "Positieve Agenda" komt (9 december):**
- Komt er een minderheidskabinet? (AI voorspelt: ja)
- Klimaat 57,5%? (AI voorspelt: compromis tussen 55-60%)
- VVD erbij, GL-PvdA eruit? (AI voorspelt: ja)

**Dit kunnen we achteraf checken!**

### 2. **Persoonlijkheidsparameters Werken**

De simulatie laat zien dat Yeşilgöz's flexibility=20 (zeer laag) de hele formatie bepaalt:
- Zij blokkeert GL-PvdA → logische coalitie onmogelijk
- Dwingt tot minderheidskabinet

**Vraag:** Klopt dit in de werkelijkheid?

### 3. **Bontenbal Als Onverwachte Held**

De simulatie voorspelt dat Henri Bontenbal (CDA) de **cruciale bemiddelaar** is:
- Hij bedacht klimaat-compromis 57,5%
- Hij is de brug tussen D66 (links) en VVD (rechts)
- Zonder Bontenbal: D66-VVD kunnen niet direct onderhandelen

**Vraag:** Wordt dit in de media ook zo gezien?

### 4. **Klaver's "Geduld Als Wapen"**

De simulatie voorspelt dat Jesse Klaver **geen formele gedoogsteun** geeft (trauma Rutte II), maar wel case-by-case steunt.

**Zijn strategie:** Wacht tot kabinet vastloopt over 6-12 maanden, dan betere onderhandelingspositie.

**Vraag:** Klopt dit met zijn échte gedrag?

### 5. **Eerste Kamer-Catastrofe**

De simulatie benadrukt constant: **20 zetels EK is te weinig** (18 te kort voor meerderheid).

BBB (13 zetels) en GL-PvdA (14 zetels) bepalen of wetten worden aangenomen.

**Voorspelling:** Kabinet valt in februari 2028 tijdens een stikstof-crisis (gedwongen opkoop boeren).

---

## 🤔 Beperkingen & Disclaimer

**Dit is een EXPERIMENT, geen voorspelling met zekerheid.**

### Wat Kan Kloppen:
✅ VVD-blokkade GL-PvdA (Yeşilgöz heeft dit expliciet gezegd)
✅ D66-CDA constructieve start (beiden pragmatisch, anti-populistisch)
✅ Minderheidskabinet als oplossing (fragmentatie 17 partijen maakt meerderheid moeilijk)
✅ Klimaat-compromis tussen 55-60% (logisch compromis D66-VVD)
✅ GL-PvdA weigert formele gedoogsteun (Klaver's trauma Rutte II)

### Wat Minder Zeker Is:
⚠️ Exacte cijfers (57,5% klimaat, 45% stikstof, 900.000 woningen)
⚠️ Persoonlijke klik tussen Jetten en Bontenbal (plausibel maar niet gegarandeerd)
⚠️ Kabinet-levensduur van 12-24 maanden (kan langer of korter)

### Wat Ontbreekt:
❌ Externe schokken (economische crisis, internationale gebeurtenissen)
❌ Persoonlijke incidenten (schandalen, ziektes)
❌ Media-dynamiek (hoe berichtgeving de publieke opinie beïnvloedt)
❌ Fractie-rebellie (D66-linkervleugel, CDA-boerenvleugel, VVD-rechtervleugel kan afwijken van de leiders)

---

## 📰 Voor Journalisten: Story Angles

### Angle 1: "AI Voorspelt Minderheidskabinet - Klopt Het?"
**Focus:** Vergelijk de AI-voorspelling met de echte uitkomst (9 december)
**Quotes uit simulatie:** Buma: "Mijn eerlijke inschatting: 1 tot 2 jaar levensduur"

### Angle 2: "Bontenbal De Onverwachte Held"
**Focus:** CDA-leider als cruciale bemiddelaar tussen D66-VVD
**Quotes:** "Ik ben geen politiek diva, ik ben een probleemoplosser"

### Angle 3: "Klaver's Geduld-Strategie: Wachten Tot Kabinet Vastloopt"
**Focus:** GL-PvdA weigert formele gedoogsteun, verwacht val over 6-12 maanden
**Quotes:** "Mijn strategie is: wachten tot jullie vastlopen"

### Angle 4: "Yeşilgöz's Onbuigzaamheid Bepaalt Formatie"
**Focus:** VVD-blokkade GL-PvdA maakt logische coalitie onmogelijk
**Simulatie parameter:** Flexibility 20/100 (extreem laag)

### Angle 5: "Eerste Kamer-Nachtmerrie: 20 Zetels Is Te Weinig"
**Focus:** BBB (13) en GL-PvdA (14) bepalen welke wetten worden aangenomen
**Voorspelling:** Kabinet valt in februari 2028 tijdens een stikstof-crisis

### Angle 6: "Hoe Werkt AI-Simulatie Formatiegesprekken?"
**Focus:** Technische uitleg persoonlijkheidsprofielen, onderhandelingsparameters
**Interessant voor:** Techredacties, AI-geïnteresseerde lezers

---

## 📧 Contact & Media Outreach

**Aanbevolen media:**
1. **GeenStijl.nl** - Politiek geïnteresseerde lezers, experimenteel
2. **Maurice de Hond** - Peilingen & voorspellingen, data-gedreven
3. **NOS/NRC/Volkskrant** - Mainstream, formatieverslaggeving
4. **Trouw** - Diepgaande analyses
5. **Het Financieele Dagblad** - Kabinet-stabiliteit, economische impact
6. **Techredacties (Tweakers, etc.)** - AI-experiment angle

**Pitch-template:**

> Onderwerp: AI-simulatie D66-CDA formatie - voorspelt minderheidskabinet
>
> Beste [naam],
>
> Ik heb een AI-experiment gedaan: kan AI voorspellen waar de D66-CDA formatiegesprekken toe leiden?
>
> Ik maakte persoonlijkheidsprofielen van Jetten, Bontenbal, Yeşilgöz, Klaver en Buma (met parameters zoals flexibility, cooperation, priorities). Vervolgens liet ik AI 3 weken formatiegesprekken simuleren.
>
> **Uitkomst:** Minderheidskabinet D66-CDA-VVD (66 zetels) met wisselende meerderheden. Klimaat 57,5%, stikstof 45%, basisbeurs volledig terug. Zeer fragiel door Eerste Kamer (20 zetels, 18 te kort).
>
> **Interessant:** Dit kan achteraf worden gecheckt (de echte "Positieve Agenda" komt 9 december).
>
> Volledige simulatie (transcripten, analyses, profielen): [GitHub link]
>
> Interesse in artikel/item?
>
> Groet,
> [jouw naam]

---

## 🎓 Academische Waarde

**Voor politicologen/bestuurskundigen:**

**Te testen hypothesen:**
1. Persoonlijkheidsparameters (Big Five) voorspellen onderhandelingsgedrag
2. Minderheidskabinetten zijn levensvatbaar in een gefragmenteerd landschap (17 partijen)
3. De Eerste Kamer-samenstelling bepaalt de kabinet-stabiliteit meer dan de Tweede Kamer
4. De "geduld als wapen"-strategie is effectief voor kleine oppositiepartijen

**Data beschikbaar:**
- 6 gedetailleerde persoonlijkheidsprofielen (JSON parameters)
- 12 meeting-transcripten (realistisch dialoog)
- Eindrapport "Positieve Agenda" (125 pagina's concept)
- Meta-analyse simulatie-uitkomst

📁 **Zie:** `SIMULATIE_EINDANALYSE.md` sectie VIII "Meta-Analyse"

---

## 🚀 Volgende Stappen

**9 december 2025:** De echte "Positieve Agenda" van D66-CDA wordt gepresenteerd

**Daarna:** Vergelijking van AI-voorspelling met werkelijkheid
- Kwam er minderheidskabinet? ✅/❌
- VVD erbij, GL-PvdA eruit? ✅/❌
- Klimaat tussen 55-60%? ✅/❌
- Bontenbal cruciale bemiddelaar? ✅/❌
- Klaver weigert formele gedoogsteun? ✅/❌

**Mogelijke vervolg-experimenten:**
1. Simuleer de volledige kabinet-formatie (ministers werven, kabinet-akkoord schrijven)
2. Simuleer de eerste 6 maanden van het kabinet (wetten, crises, EK-blokkades)
3. Voorspel wanneer het kabinet valt (stikstof 2028?)

---

## 📜 Licentie & Gebruik

**Dit project is open source en gratis te gebruiken voor:**
- Journalistiek (artikelen, items, analyses)
- Academisch onderzoek (politicologie, AI, bestuurskunde)
- Educatieve doeleinden (onderwijs, debatclubs, simulaties)

**Voorwaarde:** Vermeld de bron bij gebruik.

**Alle politieke standpunten zijn gebaseerd op publiek beschikbare bronnen:**
- Verkiezingsprogramma's (officiële PDFs)
- Nieuwsartikelen (NOS, NRC, Volkskrant, etc.)
- Kamerdebatten (Tweede Kamer website)
- Diepte-interviews (Gemini Deep Research)

---

## 🔥 Het Kernverhaal in 3 Zinnen

**Een AI-experiment simuleerde 3 weken D66-CDA formatiegesprekken met persoonlijkheidsprofielen van Jetten, Bontenbal, Yeşilgöz en Klaver.**

**Uitkomst: een fragiel minderheidskabinet D66-CDA-VVD (66 zetels) met wisselende meerderheden, klimaat 57,5%, en slechts 20 zetels in de Eerste Kamer.**

**Op 9 december weten we of de AI het bij het juiste eind had.**

---

**Laatste update:** 15 november 2025
**GitHub:** [Deze repository]
**Status:** Simulatie compleet, wachten op échte uitkomst (9 dec)

**Start met lezen:** → `SIMULATIE_EINDANALYSE.md`

