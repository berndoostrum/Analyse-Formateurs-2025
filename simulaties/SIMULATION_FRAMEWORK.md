# Simulation Framework - D66-CDA Informatiefase 2025

**Doel:** Simuleer 3 weken formatiegesprekken tussen D66 en CDA (12 nov - 9 dec 2025)
**Output:** Voorspel welke "positieve agenda" zij opstellen voor vervolg formatie
**Methode:** Multi-agent conversatie met geprofileerde persoonlijkheden

---

## Architectuur Overzicht

```
┌─────────────────────────────────────────────────────────┐
│                 Simulation Orchestrator                  │
│  - Manages timeline (3 weeks)                           │
│  - Schedules meetings                                    │
│  - Tracks decisions & progress                           │
│  - Generates final "Positieve Agenda"                    │
└─────────────────────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
    ┌───▼────┐       ┌─────▼──────┐     ┌────▼─────┐
    │ Jetten │       │ Bontenbal  │     │   Buma   │
    │ Agent  │       │   Agent    │     │  Agent   │
    │ (D66)  │       │   (CDA)    │     │ (Facil.) │
    └────────┘       └────────────┘     └──────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌──────▼───────┐
                    │   Meeting    │
                    │  Environment │
                    │  - Agenda    │
                    │  - Minutes   │
                    │  - Decisions │
                    └──────────────┘
```

---

## Component 1: Agent System

### Agent Structure

Elke agent heeft:

```python
class PoliticalAgent:
    def __init__(self, profile_path):
        self.profile = load_profile(profile_path)
        self.personality = self.profile.personality_parameters
        self.negotiation_style = self.profile.negotiation_parameters
        self.priorities = self.profile.priority_weights
        self.red_lines = self.profile.red_lines
        self.positions = {}  # Current positions on issues
        self.memory = []  # Previous statements & agreements

    def evaluate_proposal(self, proposal):
        """Evaluate proposal based on priorities & red lines"""
        score = 0
        for theme, value in proposal.items():
            weight = self.priorities.get(theme, 50)
            alignment = self.calculate_alignment(value, self.positions.get(theme))
            score += weight * alignment

        # Check red lines
        if self.violates_red_line(proposal):
            return -1000  # Automatic reject

        return score

    def generate_response(self, context, previous_statements):
        """Generate response based on personality & strategy"""
        # Load decision tree from profile
        decision = self.decision_tree(context)

        # Adjust for personality
        if self.personality['openness'] > 70:
            decision = add_innovative_element(decision)
        if self.negotiation_style['assertiveness'] > 70:
            decision = make_more_direct(decision)
        if self.negotiation_style['cooperation'] > 70:
            decision = emphasize_common_ground(decision)

        return decision

    def update_position(self, issue, new_position, reason):
        """Track position changes"""
        self.positions[issue] = new_position
        self.memory.append({
            'issue': issue,
            'position': new_position,
            'reason': reason,
            'timestamp': current_time()
        })
```

### Agent Roles

**Rob Jetten (D66):**
- Role: Partijleider grootste partij, moet leiden
- Strategy: Vind gemeenschappelijke grond met CDA, navigeer VVD-GL/PvdA blokkade
- Priority: Klimaat, Europa, basisbeur
- Red lines: Anti-democratische maatregelen, EVRM ondermijnen

**Henri Bontenbal (CDA):**
- Role: Partijleider winnaar, brugfunctie
- Strategy: Bemiddelen tussen D66 en potentiële rechtse partners (VVD/JA21)
- Priority: Bestaanszekerheid, bestuur, klimaat (pragmatisch)
- Red lines: PVV in coalitie, fundamenteel anti-klimaatbeleid

**Sybrand Buma (Facilitator):**
- Role: Informateur, proces bewaken
- Strategy: Consensus faciliteren, vertrouwen herstellen na Wijers
- Priority: Procedures, stabiliteit, parlementair draagvlak
- Red lines: Ondemocratische procedures, grondwet schenden

---

## Component 2: Meeting System

### Meeting Types

#### 1. Plenaire Vergadering (Alle drie)
- **Frequentie:** 2x per week (ma/do)
- **Duur:** 2-3 uur
- **Agenda:** Hoofdthema's, strategische beslissingen
- **Output:** Besluiten, actiepunten

#### 2. Bilateraal Jetten-Bontenbal
- **Frequentie:** 3x per week
- **Duur:** 1-2 uur
- **Agenda:** Details uitwerken, vertrouwelijk
- **Output:** Conceptteksten, compromissen

#### 3. Individueel met Buma
- **Frequentie:** Op verzoek
- **Duur:** 30-60 min
- **Agenda:** Problemen, impasses, advies
- **Output:** Strategisch advies

### Meeting Environment

```python
class Meeting:
    def __init__(self, participants, agenda, type='plenair'):
        self.participants = participants
        self.agenda = agenda
        self.type = type
        self.statements = []
        self.decisions = []
        self.impasses = []

    def run(self):
        """Execute meeting simulation"""
        # Opening
        if 'Buma' in self.participants:
            opening = Buma.facilitate_opening(self.agenda)
            self.statements.append(opening)

        # Agenda items
        for item in self.agenda:
            self.discuss_item(item)

        # Closing
        summary = self.generate_summary()
        next_steps = self.define_next_steps()

        return {
            'summary': summary,
            'decisions': self.decisions,
            'impasses': self.impasses,
            'next_steps': next_steps
        }

    def discuss_item(self, item):
        """Simulate discussion on single agenda item"""
        # Each participant gives opening position
        positions = {}
        for agent in self.participants:
            position = agent.state_position(item)
            positions[agent.name] = position
            self.statements.append(position)

        # Iterative negotiation (max 5 rounds)
        for round in range(5):
            # Check for agreement
            if self.check_consensus(positions):
                decision = self.formalize_decision(item, positions)
                self.decisions.append(decision)
                break

            # Check for impasse
            if self.check_impasse(positions):
                impasse = self.record_impasse(item, positions)
                self.impasses.append(impasse)
                break

            # Continue negotiation
            for agent in self.participants:
                # Agent evaluates others' positions
                evaluation = agent.evaluate_proposals(positions)

                # Agent adjusts position if flexible enough
                if agent.negotiation_style['flexibility'] > threshold:
                    new_position = agent.adjust_position(item, positions)
                    positions[agent.name] = new_position
                    self.statements.append(new_position)
```

---

## Component 3: Timeline & Scheduling

### 3-Week Structure

#### Week 1 (12-18 nov): Verkenning Gemeenschappelijke Grond
**Doel:** Low-hanging fruit, vertrouwen opbouwen

**Maandag 12 nov - Kick-off:**
- Opening Buma: Proces uitleg, spelregels
- Jetten: D66 ambities presenteren
- Bontenbal: CDA visie presenteren
- Gezamenlijk: Agenda 3 weken vaststellen

**Dinsdag 13 nov - Woningbouw:**
- Thema waar beide partijen het over eens zijn
- Doel: Snelle win voor momentum
- Output: Concrete voorstellen (10 nieuwe steden D66 + CDA dorpen)

**Woensdag 14 nov - Onderwijs:**
- Basisbeur (beide voor)
- Kwaliteit hoger onderwijs
- Output: Basisbeur commitment + investeringsplan

**Donderdag 15 nov - Europa & Veiligheid:**
- Pro-Europa (beide)
- Defensie 3,5% (beide akkoord)
- Output: EU-visie + defensie-akkoord

**Vrijdag 16 nov - Reflectie:**
- Buma: Evaluatie week 1
- Tussenbalans: Wat ging goed?
- Preview week 2: Lastige punten

**Weekend 17-18 nov:**
- Geen officiële meetings
- Informeel: Jetten en Bontenbal kunnen bellen indien nodig

#### Week 2 (19-25 nov): Lastige Punten
**Doel:** Compromissen vinden op moeilijke dossiers

**Maandag 19 nov - Klimaat (Deel 1):**
- D66: Ambitieus (Parijs-akkoord versnellen)
- CDA: Pragmatisch (betaalbaar, boeren ontzien)
- Discussie: Tempo, kosten, verdeling lasten

**Dinsdag 20 nov - Klimaat (Deel 2):**
- Compromis zoeken
- Mogelijke trade-off: D66 krijgt ambitie, CDA krijgt tempo-controle

**Woensdag 21 nov - Migratie (Deel 1):**
- D66: Humaan, Vluchtelingenverdrag respecteren
- CDA: Streng maar rechtvaardig, grenzen
- **Moeilijkste punt:** VVD wil veel strenger, GL-PvdA veel soepeler

**Donderdag 22 nov - Migratie (Deel 2):**
- Compromis: Humane uitvoering + grenzen aan instroom
- Maar: Hoe verkopen aan VVD (te soft) en GL-PvdA (te hard)?

**Vrijdag 23 nov - Economie & Belastingen:**
- D66: Vermogensbelasting verhogen, shift naar vermogen
- CDA: Behoudend, ondernemers ontzien
- Compromis: Gematigde verhoging + investeringsstimuli

**Weekend 24-25 nov:**
- Impasses identificeren
- Bilateraal Jetten-Bontenbal: Creatieve oplossingen

#### Week 3 (26 nov - 2 dec): "Positieve Agenda" Opstellen
**Doel:** Concreet document met uitbreidingsmogelijkheden

**Maandag 26 nov - Synthesedocument:**
- Buma presenteert concepttekst gebaseerd op week 1+2
- Jetten & Bontenbal: Feedback, aanvullingen

**Dinsdag 27 nov - Uitbreidingsscenario's:**
- Welke partijen kunnen aansluiten?
- **Scenario A:** + VVD (centrum-rechts, maar GL-PvdA probleem)
- **Scenario B:** + GL-PvdA (centrum-links, maar VVD probleem)
- **Scenario C:** Minderheidskabinet D66-CDA-VVD + gedoog

**Woensdag 28 nov - Eerste Kamer Uitdaging:**
- D66-CDA-VVD = 20 zetels EK (18 te kort!)
- Moet 5e partij bij: ChristenUnie? SGP? JA21?
- Of gedoogconstructie in EK ook?

**Donderdag 29 nov - Finaliseren Document:**
- Laatste details
- Taalgebruik (moet Kamer overtuigen)
- Presentatiestrategie

**Vrijdag 30 nov - Interne Goedkeuring:**
- Jetten: Akkoord D66-fractie
- Bontenbal: Akkoord CDA-fractie
- Eventuele laatste wijzigingen

**Weekend 1-2 dec:**
- Document definitief maken
- Presentatie voorbereiden

#### Week 3+ (3-9 dec): Presentatie & Vervolg
**Maandag 3 dec - Leak-proof Check:**
- Document beveiligen tegen vroegtijdige publicatie
- Media-strategie

**Dinsdag 4 dec - Presentatie aan Fracties:**
- D66-fractie
- CDA-fractie
- Feedback verwerken

**Woensdag 5 dec (Pakjesavond):**
- Geen officiële activiteiten

**Donderdag 6 dec - Presentatie Tweede Kamer:**
- Buma presenteert bevindingen
- Jetten en Bontenbal presenteren "Positieve Agenda"
- Vragenronde Kamer

**Vrijdag 7-9 dec - Besluit Kamer:**
- Kamer debatteert over vervolg
- Opdracht aan nieuwe informateur? Of formateur?
- Met welke partijen vervolg?

---

## Component 4: Decision Tracking System

### Issue Tracker

```python
class IssueTracker:
    def __init__(self):
        self.issues = {
            'woningbouw': Issue(priority=HIGH, difficulty=LOW),
            'onderwijs': Issue(priority=HIGH, difficulty=LOW),
            'klimaat': Issue(priority=HIGH, difficulty=MEDIUM),
            'migratie': Issue(priority=HIGH, difficulty=HIGH),
            'economie': Issue(priority=MEDIUM, difficulty=MEDIUM),
            'europa': Issue(priority=MEDIUM, difficulty=LOW),
            'defensie': Issue(priority=MEDIUM, difficulty=LOW),
            'zorg': Issue(priority=MEDIUM, difficulty=MEDIUM),
        }

class Issue:
    def __init__(self, priority, difficulty):
        self.priority = priority
        self.difficulty = difficulty
        self.d66_position = None
        self.cda_position = None
        self.compromise = None
        self.status = 'open'  # open, discussing, agreed, impasse
        self.history = []

    def calculate_distance(self):
        """How far apart are D66 and CDA?"""
        return abs(self.d66_position.score - self.cda_position.score)

    def predict_agreement_probability(self):
        """Based on flexibility & distance"""
        distance = self.calculate_distance()
        jetten_flex = Jetten.negotiation_style['flexibility']
        bontenbal_flex = Bontenbal.negotiation_style['flexibility']
        avg_flex = (jetten_flex + bontenbal_flex) / 2

        probability = avg_flex / (1 + distance/10)
        return probability
```

### Decision Tree

```
Week 1: Easy Issues (Woningbouw, Onderwijs, Europa)
  ├─ Success → Momentum + Trust ↑
  └─ Failure → Red flag, process issue

Week 2: Hard Issues (Klimaat, Migratie, Economie)
  ├─ Agreement → Strong coalition basis
  ├─ Compromise → Workable coalition
  └─ Impasse → Need 3rd party or different approach

Week 3: Synthesis
  ├─ Strong agreement W1+W2 → Recommend broad coalition
  ├─ Partial agreement → Recommend minority cabinet
  └─ Major impasses → Recommend different constellation
```

---

## Component 5: Output Generator

### "Positieve Agenda" Document Structure

```markdown
# Positieve Agenda D66-CDA
**Periode:** 12 november - 9 december 2025
**Informateurs:** Sybrand Buma (solo na Wijers)
**Partijen:** D66 (Rob Jetten, 26 zetels) + CDA (Henri Bontenbal, 18 zetels)

## Samenvatting
[3 paragrafen: wat onderzocht, wat gevonden, wat aanbevolen]

## 1. Gemeenschappelijke Grond (Week 1 resultaten)
### 1.1 Woningbouw
- **Akkoord:** [Concrete voorstellen]
- **Basis:** D66 + CDA beide voor massale woningbouw

### 1.2 Onderwijs
- **Akkoord:** Basisbeurs + investeringen
- **Basis:** Beide partijen zien onderwijs als prioriteit

### 1.3 Europa & Defensie
- **Akkoord:** Pro-Europa, 3,5% defensie
- **Basis:** Internationale oriëntatie beide partijen

## 2. Uitgewerkte Compromissen (Week 2 resultaten)
### 2.1 Klimaat
- **D66 positie:** [Ambitieus]
- **CDA positie:** [Pragmatisch]
- **Compromis:** [Details]
- **Uitvoerbaarheid:** [Hoe te implementeren]

### 2.2 Migratie
- **D66 positie:** [Humaan]
- **CDA positie:** [Streng maar rechtvaardig]
- **Compromis:** [Details]
- **Uitdaging:** VVD wil strenger, GL-PvdA soepeler

### 2.3 Economie & Belastingen
- **D66 positie:** [Vermogensbelasting]
- **CDA positie:** [Behoudend]
- **Compromis:** [Details]

## 3. Uitbreidingsmogelijkheden (Week 3 analyse)
### 3.1 Scenario Centrum-Rechts: + VVD
- **Zetels:** 66 (22+26+18)
- **Voor:** Ervaring, economisch liberaal
- **Tegen:** VVD sluit GL-PvdA uit, beschadigde relatie na Wijers
- **Kans:** 40%

### 3.2 Scenario Centrum-Links: + GL-PvdA
- **Zetels:** 64 (26+18+20)
- **Voor:** Klimaatambitie, progressief
- **Tegen:** VVD blokkeert dit! Mathematisch te weinig zetels
- **Kans:** 20%

### 3.3 Scenario Breed Centrum: + VVD + GL-PvdA + CU
- **Zetels:** 89 (26+18+22+20+3)
- **Voor:** Ruime meerderheid TK, exact meerderheid EK (38!)
- **Tegen:** VVD-GL/PvdA blokkade, zeer complex (5 partijen)
- **Kans:** 25%

### 3.4 Scenario Minderheidskabinet: D66-CDA-VVD + gedoog
- **Zetels kabinet:** 66
- **Gedoog rechts (migratie):** JA21, BBB, mogelijk PVV
- **Gedoog links (klimaat/zorg):** GL-PvdA, SP, PvdD
- **Kans:** 15%

## 4. Eerste Kamer Uitdaging
**Probleem:** Elke realistische coalitie heeft moeite met EK-meerderheid (38 zetels)

**Oplossingen:**
1. Brede coalitie (5+ partijen) → kan EK halen
2. Gedoogconstructie ook in EK → ad-hoc meerderheden
3. Accepteren dat sommige wetten oppositie-steun nodig hebben

## 5. Aanbeveling aan Tweede Kamer
[Op basis van simulatie-resultaten, zie hieronder]

## 6. Procesverloop
- Week 1: Constructief, snelle voortgang, vertrouwen opgebouwd
- Week 2: Moeilijker, maar compromissen bereikt
- Week 3: Realistische scenario's geïdentificeerd

## 7. Conclusie
[Eindoordeel: welke richting beste kans van slagen + stabiel kabinet]
```

---

## Component 6: Simulation Execution Protocol

### Step-by-Step Execution

**Phase 1: Initialization**
1. Load all agent profiles (Jetten, Bontenbal, Buma)
2. Initialize issue tracker with 8 main themes
3. Set up meeting calendar (3 weeks)
4. Load context (verkiezingsuitslag, Koolmees rapport, etc.)

**Phase 2: Week 1 Simulation**
1. Run 5-6 meetings (easy issues)
2. Track decisions per issue
3. Update agent memory (what was agreed)
4. Generate week 1 summary

**Phase 3: Week 2 Simulation**
1. Run 5-6 meetings (hard issues)
2. Track compromises & impasses
3. Update positions based on week 1 trust
4. Generate week 2 summary

**Phase 4: Week 3 Simulation**
1. Synthesize week 1+2 results
2. Explore coalition scenarios
3. Draft "Positieve Agenda" document
4. Get agent approval (Jetten, Bontenbal)

**Phase 5: Output Generation**
1. Finalize "Positieve Agenda"
2. Predict Kamer reaction
3. Forecast next formatie phase
4. Generate confidence intervals

---

## Component 7: Validation & Realism Checks

### Reality Anchors

**1. Historical Comparison:**
- Compare with previous formations (Rutte I, II, III)
- Check if compromises are realistic given party histories
- Validate timeline (3 weeks is tight but doable)

**2. External Constraints:**
- VVD-GL/PvdA blokkade is HARD (cannot be ignored)
- Eerste Kamer math is unforgiving
- Media leaks are inevitable (include in simulation)
- Party rebellions possible (check if compromises sell to factions)

**3. Personality Consistency:**
- Check if agent responses match profile
- Jetten should be strategic, not impulsive
- Bontenbal should be pragmatic, not ideological
- Buma should be procedural, not partisan

**4. Political Viability:**
- Would D66 achterban accept this?
- Would CDA achterban accept this?
- Would other parties support or block?

---

## Component 8: Implementation Strategy

### Option A: Full Multi-Agent Simulation (Complex)
**Pros:**
- Most realistic
- Captures emergent behavior
- Unpredictable outcomes (like reality)

**Cons:**
- Computationally intensive
- Requires sophisticated agent framework
- Hard to debug

### Option B: Scripted Scenario Tree (Simple)
**Pros:**
- Faster
- Predictable
- Easy to understand

**Cons:**
- Less realistic
- Misses emergent dynamics
- Predetermined outcomes feel artificial

### Option C: Hybrid Approach (Recommended)
**Method:**
1. **Pre-defined structure** (3 weeks, meeting schedule)
2. **Agent-driven content** (what is said, positions taken)
3. **Probabilistic outcomes** (agreements have success probability based on profiles)
4. **Human checkpoints** (user can intervene, adjust, or approve key decisions)

**Implementation:**
```
User specifies:
  - Which week to simulate
  - Which meeting to run
  - Any interventions (e.g., "VVD contacts Bontenbal privately")

System generates:
  - Meeting transcript (agents interact)
  - Decisions reached
  - Updated issue tracker
  - Next meeting agenda

User reviews:
  - Does this make sense?
  - Adjust if needed
  - Continue to next meeting
```

---

## Next Steps

1. **Choose implementation approach:** Full agent / Scripted / Hybrid
2. **Build first meeting:** Week 1, Day 1 (Kick-off)
3. **Test agent interactions:** Do Jetten & Bontenbal behave realistically?
4. **Iterate:** Run full 3 weeks
5. **Generate output:** "Positieve Agenda" document
6. **Validate:** Does this predict realistic outcome?

---

**Status:** Framework complete, ready for implementation!

**Recommendation:** Start with **Hybrid Approach**
- Use Task agents for each meeting (parallel processing)
- Each agent reads profiles + context + previous meetings
- Generates meeting output (transcript, decisions)
- Main orchestrator assembles into "Positieve Agenda"

**Estimated token usage per meeting:** ~20-30K
**Total for 3 weeks (~15 meetings):** ~300-450K tokens
**Solution:** Use parallel agents (each has own 200K window!)

Klaar om te beginnen met Week 1, Meeting 1?
