# Repository Structuur - Overzicht

**AI-Simulatie D66-CDA Formatie 2025**

---

## 📂 Hoofdbestanden (Root)

| Bestand | Doel | Leestijd |
|---------|------|----------|
| **README.md** | Start hier - uitleg project, voor journalisten | 10 min |
| **SAMENVATTING_2_MINUTEN.md** | Quick read - 500 woorden kernboodschap | 2 min |
| **SIMULATIE_EINDANALYSE.md** | Volledige analyse - chronologisch overzicht | 45 min |
| **MEDIA_KIT.md** | Voor journalisten - quotes, cijfers, feitenchecks | 15 min |
| **REPOSITORY_STRUCTUUR.md** | Dit bestand - navigatie hulp | 5 min |

---

## 📁 Mappen & Inhoud

### `/agents/` - AI Persoonlijkheidsprofielen

**Doel:** Gedetailleerde profielen van 6 politici voor simulatie

| Bestand | Persoon | Belangrijkste Parameters |
|---------|---------|--------------------------|
| `personen/Rob_Jetten.md` | D66 partijleider | Flexibility 75, Cooperation 78, Klimaat 95 |
| `personen/Henri_Bontenbal.md` | CDA partijleider | Conscientiousness 90, Cooperation 85 (bemiddelaar) |
| `personen/Dilan_Yesilgoz.md` | VVD partijleider | **Flexibility 20** (zeer onbuigzaam!), Assertiveness 90 |
| `personen/Jesse_Klaver.md` | GL-PvdA fractievoorzitter | "Geduld als wapen", trauma Rutte II |
| `personen/Sybrand_Buma.md` | Informateur | Rule_of_law 100, procedureel streng |
| `personen/Joost_Eerdmans.md` | JA21 fractievoorzitter | Kingmaker, wil EVRM moderniseren |
| `PROFIELEN_OVERZICHT.md` | Synthese alle 6 | Quick reference alle parameters |
| `personen/TEMPLATE_persoon.md` | Template voor nieuwe profielen | - |

**Elke profiel bevat:**
- Big Five persoonlijkheidsparameters (Openness, Conscientiousness, etc.)
- Onderhandelingsparameters (Flexibility, Cooperation, Risk_aversion, etc.)
- Thema-prioriteiten (klimaat, migratie, economie - gewogen 0-100)
- Rode lijnen (niet-onderhandelbaar)
- Karakteristieke citaten (voor realistische dialoog)

---

### `/simulaties/` - De 3-Weken Simulatie

**Doel:** Volledige transcripten en analyses van gesimuleerde formatiegesprekken

#### Week 1 (12-18 november) - Gemeenschappelijke Grond
| Bestand | Thema | Uitkomst |
|---------|-------|----------|
| ~~`week1_meeting1_kickoff.md`~~ | Kick-off (zie week1_samenvatting) | 6 gemeenschappelijke punten |
| `week1_meeting2_woningbouw.md` | Woningbouw | 900K hybrid-model |
| `week1_meeting3_onderwijs.md` | Onderwijs | Basisbeurs volledig terug |
| `week1_samenvatting.md` | **Week 1 overzicht** | Zeer constructief |

#### Week 2 (19-25 november) - Lastige Punten + Uitbreiding
| Bestand | Thema | Uitkomst |
|---------|-------|----------|
| `week2_meeting1_stikstof.md` | Stikstof (moeilijkste thema) | 45% reductie (fragiel) |
| `week2_meeting3_gesprek_vvd.md` | VVD-gesprek (Yeşilgöz) | Minderheidskabinet-concept |
| `week2_meeting4_gesprek_groenlinks_pvda.md` | GL-PvdA-gesprek (Klaver) | Case-by-case steun (geen formele gedoog) |
| `week2_samenvatting.md` | **Week 2 overzicht** | Doorbraak maar fragiel |

#### Week 3 (26 nov - 9 dec) - Finaliseren
| Bestand | Thema | Uitkomst |
|---------|-------|----------|
| **`POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md`** | **EINDRAPPORT** | Minderheidskabinet D66-CDA-VVD |
| `presentatie_tweede_kamer_9_december.md` | TK-presentatie + debat | 89 stemmen voor, 51 tegen |
| `SIMULATION_FRAMEWORK.md` | Technische uitleg simulatie | Hoe het werkt |

---

### `/formatie/` - Formatie Context & Documentatie

**Doel:** Achtergrondinformatie Nederlandse formatie 2025

| Bestand | Inhoud |
|---------|--------|
| `coalitie_scenarios.md` | 11 scenario's (8 meerderheid + 3 minderheid) |
| `vvd_uitsluiting_groenlinks_pvda.md` | **Cruciale blokkade** - waarom 86-zetels coalitie onmogelijk |
| `verkenners/rapport_koolmees_samenvatting.md` | Koolmees-advies: D66-CDA "positieve agenda" |

---

### `/partijen/` - Verkiezingsprogramma's & Partij-info

**Doel:** Officiële verkiezingsprogramma's (PDFs) + overzichten

| Map | Inhoud |
|-----|--------|
| `D66/` | Verkiezingsprogramma 2025 (998KB) + Uitvoeringsprogramma (5.6MB) |
| `CDA/` | Verkiezingsprogramma 2025 "Bouwen op vertrouwen" (676KB) |
| `VVD/` | Verkiezingsprogramma 2025 (4.5MB) |
| `GroenLinks-PvdA/` | Verkiezingsprogramma 2025 (1.9MB) |
| `JA21/` | Verkiezingsprogramma 2025 (511KB) |
| `BBB/`, `CU/`, `SGP/`, etc. | Lege mappen (programma's nog te downloaden) |
| `verkiezingsprogrammas_overzicht.md` | Links naar alle programma's |

---

### `/staatsrecht/` - Nederlands Staatsrecht

**Doel:** Juridische context Nederlandse formaties

| Bestand | Inhoud |
|---------|--------|
| `formatieproces_nederland.md` | Volledige uitleg verkenner/informateur/formateur rollen, procedures, staatsrecht |

---

### `/verkiezingen/` - Verkiezingsuitslagen

**Doel:** Officiële uitslagen TK & EK 2025

| Bestand | Inhoud |
|---------|--------|
| `uitslagen/zetelverdeling_2025.md` | TK-zetels per partij (D66 26, PVV 26, VVD 22, etc.) |
| `uitslagen/eerste_kamer_samenstelling_2025.md` | EK-zetels per partij (GL-PvdA 14, BBB 13, etc.) |

---

### `/Gemini Deep Research/` - Bronmateriaal Profielen

**Doel:** PDFs met deep research op personen (basis voor agent-profielen)

**Bevat:** 6 PDFs met uitgebreide analyses van Jetten, Bontenbal, Yeşilgöz, Klaver, Buma, Eerdmans

*Deze map is niet essentieel voor begrijpen simulatie - alleen voor verificatie bronmateriaal*

---

## 🎯 Aanbevolen Leesroutes

### Route 1: Snelle Scan (15 minuten)
1. README.md (10 min)
2. SAMENVATTING_2_MINUTEN.md (2 min)
3. MEDIA_KIT.md - scan quotes sectie (3 min)

**Resultaat:** Je begrijpt wat dit is, wat de uitkomst is, en waarom het interessant is.

---

### Route 2: Journalistiek (1 uur)
1. README.md (10 min)
2. SIMULATIE_EINDANALYSE.md - sectie I t/m IV (25 min)
3. `simulaties/week2_meeting3_gesprek_vvd.md` (10 min) - Yeşilgöz onbuigzaam
4. `simulaties/week2_meeting4_gesprek_groenlinks_pvda.md` (10 min) - Klaver's geduld
5. MEDIA_KIT.md - volledige (10 min)

**Resultaat:** Je hebt genoeg voor artikel, begrijpt dynamiek, hebt quotes en cijfers.

---

### Route 3: Academisch (3 uur)
1. README.md (10 min)
2. Alle agent-profielen in `/agents/personen/` (45 min)
3. SIMULATIE_EINDANALYSE.md - volledig (45 min)
4. `simulaties/POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md` (30 min)
5. `simulaties/SIMULATION_FRAMEWORK.md` (20 min)
6. Selectie meetings (30 min)

**Resultaat:** Volledig begrip methodologie, persoonlijkheidsparameters, waarom deze uitkomst.

---

### Route 4: Volledige Simulatie (6 uur)
**Lees alles chronologisch:**

**Week 1:**
1. `simulaties/week1_samenvatting.md` (Meeting 1 staat hierin) (15 min)
2. `simulaties/week1_meeting2_woningbouw.md` (20 min)
3. `simulaties/week1_meeting3_onderwijs.md` (20 min)

**Week 2:**
4. `simulaties/week2_meeting1_stikstof.md` (25 min)
5. `simulaties/week2_meeting3_gesprek_vvd.md` (30 min)
6. `simulaties/week2_meeting4_gesprek_groenlinks_pvda.md` (35 min)
7. `simulaties/week2_samenvatting.md` (20 min)

**Week 3:**
8. `simulaties/POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md` (60 min)
9. `simulaties/presentatie_tweede_kamer_9_december.md` (40 min)

**Analyse:**
10. `SIMULATIE_EINDANALYSE.md` (60 min)

**Resultaat:** Je hebt het volledige "boek" gelezen - alle dialogen, compromissen, spanningen, analyses.

---

## 📊 Bestands-statistieken

**Markdown bestanden:** 29
**PDF bestanden:** 5 (verkiezingsprogramma's)
**Totaal woorden simulatie:** ~45.000 woorden
**Langste bestand:** POSITIEVE_AGENDA_D66_CDA_VVD_DEFINITIEF.md (16.531 bytes)

---

## 🔍 Quick Finder

**Zoek je...**

- **Quotes uit simulatie?** → MEDIA_KIT.md
- **Cijfers (zetels, percentages)?** → MEDIA_KIT.md of SAMENVATTING_2_MINUTEN.md
- **Waarom minderheidskabinet?** → SIMULATIE_EINDANALYSE.md sectie III
- **Persoonlijkheidsparameters?** → agents/PROFIELEN_OVERZICHT.md
- **Yeşilgöz onbuigzaamheid?** → agents/personen/Dilan_Yesilgoz.md (flexibility=20!)
- **VVD-blokkade GL-PvdA?** → formatie/vvd_uitsluiting_groenlinks_pvda.md
- **Verkiezingsuitslagen?** → verkiezingen/uitslagen/zetelverdeling_2025.md
- **Hoe simulatie werkt (technisch)?** → simulaties/SIMULATION_FRAMEWORK.md
- **Feitenchecks (9 december)?** → MEDIA_KIT.md sectie "Feitencheck Lijst"

---

## 🚀 Voor Ontwikkelaars

**Technische bestanden:**
- `simulaties/SIMULATION_FRAMEWORK.md` - Architectuur simulatie
- `agents/personen/TEMPLATE_persoon.md` - Template nieuwe profielen
- `.gitignore` - Git exclusions

**Data formats:**
- Agent-profielen: Markdown met embedded JSON parameters
- Simulatie-output: Markdown (dialoog + analyses)
- Verkiezingsprogramma's: PDF (officiële documenten)

---

## ✅ Opgeschoonde Items (Niet Meer In Repository)

**Verwijderd tijdens cleanup:**
- `.context/` map (was voor Claude Code sessie-management, niet meer nodig)
- `PROJECT_OVERZICHT.md` (vervangen door README.md)
- `UPDATE_14_NOV_2025.md` (verouderd tracking bestand)
- `formatie/huidige_fase_d66_cda.md` (verouderd)
- `formatie/nieuws_ontwikkelingen.md` (verouderd)
- `formatie/documenten/` (lege map)
- `formatie/informateurs/` (lege map)
- `partijen/VERKIEZINGSPROGRAMMAS_DOWNLOADS.md` (verouderd)
- Duplicate simulatie bestanden in `partijen/D66/` (verkeerd geplaatst)
- Verkeerd geneste `partijen/D66/partijen/` map

---

**Laatste update:** 15 november 2025
**Status:** Opgeschoond en klaar voor publicatie
**Totaal bestanden:** ~35 markdown + 5 PDFs

