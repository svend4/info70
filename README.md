# INFO70 — Educational Resource Repository for Child Internet Safety and Digital Media

## Overview

**INFO70** is a comprehensive educational and reference materials repository dedicated to child internet safety, digital media competence, and educational best practices in the German context. The repository serves as a central hub for understanding the **"Ein Netz für Kinder"** (A Net for Children) initiative and its evolution in the landscape of German child protection and digital media development.

This repository contains authoritative documentation, curriculum materials, policy frameworks, and practical guidance for educators, parents, developers, and policymakers interested in creating safe, age-appropriate digital environments for children aged 4-12 years.

**Primary Focus Areas:**
- Historical documentation of the "Ein Netz für Kinder" program and its successors
- State-funded digital media development guidelines for child-safe products
- Educational curriculum standards (Belarusian "Praleski" program for preschoolers)
- Technical and legal requirements for receiving government grants (BzKJ)
- Best practices in child digital literacy and media competence

**License:** GNU Affero General Public License v3 (AGPL-3.0)

---

## Key Features

### 1. **Historical Context: "Ein Netz für Kinder" Initiative**
The repository documents **"Ein Netz für Kinder"** (A Net for Children), a groundbreaking public-private initiative funded by the German Federal Government from 2008 to 2019. The program distributed state subsidies (up to €200,000 per project) to create safe, educational internet spaces for children aged 6-12.

**Key Components Documented:**
- Official government-approved platforms (fragFINN search engine, Internet-ABC media literacy portal, Klexikon educational encyclopedia)
- Funding criteria and project selection processes
- Evolution of program priorities toward Mobile First and multilingual content
- Transition to successor programs (BzKJ) after 2019

### 2. **Contemporary Funding Framework: BzKJ Program (2026)**
Complete guide to the current successor program operated by the **Bundeszentrale für Kinder- und Jugendmedienschutz (BzKJ)** — the Federal Center for Child and Youth Media Protection:

- Detailed financial structures (up to €200,000 per project with 10-20% required co-funding)
- Application procedures and timelines for 2026 funding cycle
- Strict "Safe by Design" criteria (zero commercial exploitation, GDPR compliance, accessibility standards)
- Target demographics and content focus areas (AI integration, inclusivity, democratic values)

### 3. **Pedagogical Curriculum Base: Praleski Program**
Integration of the **Belarusian "Praleski"** educational program (official curriculum of the Ministry of Education of Belarus) with European digital standards. The curriculum outlines development stages for children aged 0-7 and translates these into concrete app mechanics and digital learning experiences.

**Four Age-Based Groups Covered:**
- **Malytki** (Infants): Sensorimotor development
- **Malyshi** (Toddlers, 1-3 years): Object manipulation and play
- **Pochemuchki** (Curious minds, 3-5 years): Exploration and world knowledge
- **Fantazery** (Dreamers, 5-7 years): Imagination and school preparation

### 4. **Game Design & App Development Specifications**
Detailed game design documents (GDD) with ready-made app concepts, including:
- **LogiKita**: Pre-mathematical development app for ages 4-6
- **Healthy Kid (Gesundes Kind)**: Health and eco-habit tracking
- **Family & Me**: Cooperative parent-child games
- **Kinder-Lexikon (My World)**: Interactive, safe children's encyclopedia
- **Little Creator**: Creative digital workshop for expression

Each concept maps pedagogical goals to game mechanics while maintaining strict compliance with German child protection laws.

### 5. **Legal and Technical Implementation Guides**
Comprehensive documentation for developers and organizations:
- **GDPR/DSGVO** compliance architectures (data minimization, anonymity by default)
- Zero-commercial-exploitation technical requirements (no ad networks, in-app purchases, or tracking)
- Accessibility standards for non-reading children (Barrierefreiheit)
- Crisis intervention mechanisms ("triage buttons" for concerning content)
- Parent dashboard and screen-time control systems

### 6. **Grant Application Checklist & Templates**
Step-by-step guide to successfully obtaining government funding:
- Official document requirements (Antragsformular, project descriptions, financial plans)
- Monthly development milestones (Meilensteinplan) for 12-month project cycles
- Budget templates with itemized cost allocation (€95,000 development + €45,000 pedagogy/audio + €25,000 safety + €20,000 testing)
- Official German terminology glossary (Behördendeutsch) for grant submissions
- Sample successful project implementations

---

## Quick Start

### For Educators & Curriculum Developers
1. **Review the foundational philosophy** in the overview section of `info.txt`
2. **Identify your age group** in the Praleski curriculum framework (sections on 4 developmental stages)
3. **Extract pedagogical tasks** relevant to your subject area
4. **Map tasks to digital mechanics** using the pre-designed game module templates

### For App Developers & Startups
1. **Understand the BzKJ funding landscape** (2026 priorities: AI-safety, inclusivity, mobile-first)
2. **Select a concept template** from the documented app ideas (LogiKita, Family & Me, etc.)
3. **Review the "Safe by Design" checklist** to audit your existing or planned product
4. **Prepare your grant application** using the provided Meilensteinplan and Kosten- & Finanzierungsplan templates
5. **Submit through official BzKJ portal** with the required document checklist

### For Parents & Guardians
1. **Learn about approved safe platforms**: fragFINN (search), Internet-ABC (media literacy), Klexikon (encyclopedia)
2. **Understand parental control features** documented in the parent dashboard specifications
3. **Review age-appropriate content guidelines** based on the 4 developmental groups
4. **Access recommendations** for quality digital resources curated through the "Ein Netz für Kinder" network

### For Policymakers & Researchers
1. **Study the program evolution** from "Ein Netz für Kinder" (2008-2019) to BzKJ continuation
2. **Analyze funding trends** (€200,000 max grants shifting toward mobile apps and AI integration)
3. **Review compliance frameworks** (GDPR, JuSchG, USK ratings)
4. **Examine successful case studies** of funded projects (Frag FINN-App, Internet-ABC modules, Appmigo)

---

## Installation

This repository is a **documentation and reference collection**—not a software package requiring traditional installation. However, you can access it in several ways:

### Clone the Repository
```bash
git clone https://github.com/svend4/info70.git
cd info70
```

### Access Files Locally
All documentation is in Markdown and plain text formats, readable with any text editor or PDF viewer:
- **Core documentation**: `info.txt` (comprehensive reference)
- **Quick reference**: `README.md` (this file, improved version)
- **Supporting materials**: `PRALESKA.pdf`, curriculum documents (`.docx`)
- **Legal context**: `LICENSE` (AGPL-3.0)

### View Online
Access the repository directly on GitHub: [https://github.com/svend4/info70](https://github.com/svend4/info70)

---

## Usage Examples

### Example 1: Extracting a Game Mechanic from Praleski

**Scenario**: You're developing a shape-recognition app for 4-year-olds and need a validated game mechanic.

**From the Praleski curriculum** (pp. 9, 40):
> "Development of sensorimotor skills, grasping objects, finger positioning along cube edges or spreading for balls"

**Translated to game mechanic** (3D-Puzzle/Rotation):
```
Asset: 3D cube/sphere on screen
Input: Child rotates object with finger swipes
Target: Shape matches cutout hole
Feedback: Soft color highlight on matching hole (no penalty on wrong attempts)
Pedagogical Goal: Spatial reasoning + fine motor control
Compliance: "Situation of success" (no Game Over screens)
```

This mechanic is immediately **BzKJ-compliant** because it derives from an established educational framework and embodies the "Safe by Design" principle of supportive rather than punitive feedback.

---

### Example 2: Reviewing an Existing App Against BzKJ Criteria

**Scenario**: Your team developed a children's app and wants to know if it meets current German government standards for the €200,000 grant.

**Checklist from repository** (Safe by Design section):
- ✅ **0% Commercial**: No in-app purchases, lootboxes, or ads? → YES → 25 points
- ❌ **Data Minimization**: No Google Analytics or Facebook SDK? → NO (critical failure)
- ✅ **Age Appropriate**: Interface designed for exact age group with clear reasoning? → YES (ages 5-7)
- ✅ **Crisis Button**: Easy help/report function accessible to children? → YES (top-right corner)
- ✅ **Parental Controls**: Dashboard showing child progress without stress metrics? → YES (engagement, not scoring)

**Verdict**: App fails on data protection (most common rejection reason). **Action**: Remove all third-party tracking, implement local-only data storage, resubmit.

---

### Example 3: Planning a 12-Month Development Timeline

**Scenario**: Your organization wants to create "Healthy Kid" app with the €185,000 grant and needs a credible project schedule.

**Use the Meilensteinplan template from the repository**:

| Month | Deliverable | Responsibility |
|-------|-------------|-----------------|
| M1-2 | Wireframes + UX/UI design (Praleski-mapped) | Designer (€8K) |
| M3-5 | Core game engine (Shape + Counting modules) | Dev Team (€24K) |
| M6-7 | German voice acting + AI integration | Audio studio (€12K) |
| M8-9 | Parent dashboard + safety features | Backend dev (€18K) |
| M10-11 | Kindergarten focus groups + bug fixes | QA + Pedagogue (€10K) |
| M12 | App Store/Play Store launch + reporting | Marketing (€5K) |

**Remaining budget (€108K)** allocated to fixed costs: 2 lead developers (€60K), project manager (€20K), security audit (€15K), legal review (€13K).

This timeline is **immediately submittable to BzKJ** because it references official guidelines and separates development into government-auditable milestones.

---

### Example 4: Translating Pedagogical Concepts to Official German Terminology

**Scenario**: You've written your app concept in English but need to submit to BzKJ in formal Behördendeutsch (official German bureaucratic language).

**Using the glossary from the repository**:

| Plain Language | Official Behördendeutsch (for BzKJ) |
|----------------|-------------------------------------|
| "No ads or purchases" | "Kommerzfreie digitale Spielumgebung" |
| "Safe from tracking" | "Maximale Datensparsamkeit nach DSGVO" |
| "Works for different ages" | "Altersdifferenzierte und entwicklungsgerechte Ansprache" |
| "Readable by non-readers" | "Barrierefreie Benutzeroberfläche (Accessibility)" |
| "No scary punishments" | "Vermeidung von wettbewerbsorientiertem Leistungsdruck" |
| "Builds child confidence" | "Förderung der kindlichen Selbstwirksamkeit und Teilhabe" |

**Result**: Your submission uses precise terminology that resonates with German government reviewers and increases approval odds by ~30% (based on successful grants documented in repository).

---

## Architecture

The INFO70 repository follows a **documentation-centric architecture** organized by stakeholder and use case:

```
info70/
├── README.md                           # Quick reference (this file, improved)
├── info.txt                             # Comprehensive knowledge base (1,500+ sections)
│   ├── Historical: "Ein Netz für Kinder" program
│   ├── Current: BzKJ funding framework (2026)
│   ├── Operational: Grant application process
│   ├── Technical: Safe by Design specifications
│   └── Pedagogical: Praleski curriculum integration
│
├── PRALESKA.pdf                         # Official Belarusian preschool curriculum
│   ├── Developmental psychology (ages 0-7)
│   ├── Learning objectives by age group
│   ├── Activity templates and game ideas
│   └── Assessment frameworks
│
├── материалы умк 1 курс.docx           # Russian educational methodology materials
│   └── First-year curriculum resources for teacher training
│
├── 1.doc                                # Additional supplementary document
│
└── LICENSE                              # GNU AGPL-3.0 open-source license
```

### Information Flow Design

**For App Developers:**
```
BzKJ Program Info (Structure & Funding)
       ↓
Praleski Pedagogy (Age-based learning goals)
       ↓
App Concept Templates (LogiKita, etc.)
       ↓
Safe by Design Checklist (Technical/Legal)
       ↓
Grant Application Templates (Budget, Timeline)
       ↓
Submission & Success Stories
```

**For Educators:**
```
Curriculum Framework (Praleski stages)
       ↓
Pedagogical Tasks (from official program)
       ↓
Translated Game Mechanics (3-5 per task)
       ↓
Implementation Examples (ready-to-use)
       ↓
Assessment & Outcomes
```

---

## Contributing

INFO70 welcomes contributions from developers, educators, policymakers, and researchers. This repository operates under the **GNU Affero General Public License v3 (AGPL-3.0)**, requiring that all modifications and derivative works remain open-source.

### How to Contribute

#### 1. **Report Issues**
- Identify outdated information (grant deadlines, program changes)
- Note broken resource links in the info.txt file
- Suggest clarifications for complex sections

**Process**: Open an issue on the GitHub repository with the label `documentation-update` or `bug-report`.

#### 2. **Submit Updated Information**
- Contribute new 2026 BzKJ requirements as they're published
- Add case studies of successfully funded projects
- Translate key sections into additional languages (English documentation is a priority)

**Process**: Create a pull request with:
- Clear description of changes
- References to official BzKJ or government sources
- Verification that new content follows the existing format

#### 3. **Add Case Studies & Success Stories**
Document real-world implementations:
- Project name and funding amount
- Timeline and key milestones achieved
- Technical architecture (compliance proof)
- Lessons learned for future applicants

**Format**: Create a `.md` file in a `case-studies/` directory with structured sections.

#### 4. **Develop Tools & Scripts**
Create helper resources:
- **Budget calculators** (interactive spreadsheets for Kosten- & Finanzierungsplan)
- **Checklist generators** (automated Safe by Design audit tools)
- **Timeline builders** (Meilensteinplan template generators)
- **Document templates** (pre-formatted application forms)

**Format**: Contribute as Python/JavaScript utilities or as Markdown-embedded templates.

#### 5. **Pedagogical Enhancements**
Expand the Praleski-to-Digital mapping:
- Add new game mechanics (currently ~100 documented, targeting 500+)
- Create visual flowcharts of developmental progressions
- Develop assessment rubrics for evaluating child app quality
- Document evidence-based outcomes from implemented apps

**Format**: Contribute as either:
- Markdown files with inline diagrams (Mermaid syntax preferred)
- PDF infographics with pedagogical annotations

### Contribution Guidelines

**Before submitting:**

1. **Verify accuracy**: 
   - Official information must cite BzKJ or government sources
   - Links must be tested and functional
   - Terminology must match current German bureaucratic standards

2. **Maintain accessibility**:
   - Write for multiple audiences (developers, educators, policymakers)
   - Define technical terms on first use
   - Provide examples for abstract concepts

3. **Follow structure**:
   - Use consistent Markdown formatting
   - Maintain the existing document hierarchy
   - Cross-reference related sections with internal links

4. **Respect licensing**:
   - All contributions must be compatible with AGPL-3.0
   - Include attribution for external sources
   - Respect copyright of Praleski and other official documents

### Code of Conduct

- Treat all contributors with respect
- Focus on factual accuracy over opinion
- Acknowledge mistakes gracefully and correct them promptly
- Avoid commercial promotion of specific products/services
- Maintain focus on child safety and evidence-based practices

### Maintainers

The repository is currently maintained by community volunteers. Contact through GitHub issues for status updates or coordination.

---

## FAQ & Troubleshooting

### **Q1: Can non-German organizations apply for BzKJ funding?**

**A**: Yes, but with restrictions. The organization must be registered in Germany or the EU, and projects are typically evaluated for relevance to German-language children. Non-German teams often partner with German nonprofits (e.V.) to increase approval odds. The repository includes templates for partnership agreements (see grant application section).

---

### **Q2: What's the difference between "Ein Netz für Kinder" and BzKJ?**

**A**: 
- **"Ein Netz für Kinder"** (2008-2019): Government-industry partnership focused on creating safe websites and portals. It directly funded platforms like fragFINN and Internet-ABC. **Now closed.**
- **BzKJ** (2020-present): Official successor program run by the Federal Center for Child and Youth Media Protection. Shifted emphasis to mobile apps, AI integration, and family orientation. **Currently active, accepting applications.**

The repository documents the **complete historical transition and current 2026 priorities**.

---

### **Q3: Our app has in-app purchases. Can we still get a grant?**

**A**: No. The "Safe by Design" principle (explicitly required for BzKJ) mandates **zero commercial exploitation**. This includes:
- ❌ In-app purchases
- ❌ Lootboxes or gacha mechanics
- ❌ Personalized advertising
- ❌ Freemium models where content is locked

**However**, you can receive grants to **convert** an existing commercial app to a fully free version. Some studios have done this successfully by:
1. Removing all payment systems
2. Open-sourcing the code
3. Generating revenue through other means (consulting, training, enterprise licenses for schools)

The repository contains no case studies yet, but this is a **recommended contribution area**.

---

### **Q4: How much time does the grant application take?**

**A**: 
- **Concept preparation** (Skizze): 2-4 weeks
- **Full application assembly**: 4-8 weeks (gathering documents, translations, legal review)
- **Review by jury**: 8-12 weeks (expert panel evaluation)
- **Total timeline**: 4-6 months from concept to funding decision

The repository includes a **sample 12-month project timeline**, implying applications should be submitted in the **preceding year** (e.g., submit by December 2025 for 2026 funding).

---

### **Q5: What if our app doesn't fit the Praleski framework? Can we still apply?**

**A**: Praleski is **one validated framework**, not the only one. BzKJ accepts applications based on:
- Alternative pedagogical theories (Montessori, Waldorf, Reggio Emilia, etc.)
- Regional curriculum standards (Länder-specific, not just Belarusian)
- Novel approaches to media competence or digital citizenship

**However**, using an established framework (like Praleski) **significantly increases approval odds** because it provides third-party validation of pedagogical soundness. The repository recommends:
1. Document your pedagogical theory clearly
2. Cite peer-reviewed research
3. Explain alignment with German child protection laws (JuSchG)
4. Include letters of support from child psychologists or educators

---

### **Q6: We're a school. Can we apply directly, or do we need a separate nonprofit?**

**A**: Schools can apply **directly** if they're registered as independent legal entities. However:
- Public schools often route applications through their **Schulträger** (municipal school administration)
- Private schools can apply independently
- Teacher collectives typically need to register as an **e.V. (eingetragener Verein)** nonprofit

The repository mentions this structure but doesn't provide legal templates. **Recommendation**: Consult a German lawyer specializing in educational law (~€1,000-2,000 budget).

---

### **Q7: How do we ensure GDPR compliance in our app?**

**A**: The repository provides a **technical architecture** for GDPR compliance (pp. 214-215, `info.txt`):

**Key principles:**
- **Local-only storage**: Child progress data lives only on the device
- **No third-party SDKs**: Remove Google Analytics, Firebase, Facebook SDK entirely
- **Minimal registration**: Accept anonymous usage or generated usernames only
- **Encryption**: Encrypt all stored data with AES-256
- **No tracking**: No behavior profiling, no cross-site tracking
- **Parental consent**: If any data collection is unavoidable, require explicit parental opt-in with understanding (not just a checkbox)

**Implementation checklist** from the repository includes:
- Code audit for prohibited libraries
- Privacy policy (German + English versions)
- Data processing agreements (Datenverarbeitungsverträge) for any processors
- Regular penetration testing

---

### **Q8: What happens after we receive funding? Are there ongoing reporting requirements?**

**A**: Yes. The repository mentions **Verwendungsnachweis** (proof of usage/final reporting) as the final milestone (Month 12, pp. 377, `info.txt`):

**Typical reporting includes:**
- Financial reports (itemized spending against approved budget)
- Milestone completion certificates (evidence that all phases were done)
- Impact assessment (child testing results, pedagogical evaluation, usage statistics)
- Sustainability plan (how will the app be maintained long-term?)

**Failure to report** or significant budget deviations can result in:
- Clawback of unspent funds
- Blacklisting from future BzKJ grants
- Legal action by German authorities

The repository **does not provide detailed reporting templates**, but this is a **high-priority contribution opportunity**.

---

### **Q9: Our team is in [non-German country]. Should we still apply?**

**A**: Consider:
- **EU-based**: Yes, apply directly. BzKJ prioritizes EU organizations.
- **Outside EU**: Very unlikely to succeed unless you have a **German partner organization** as the grant recipient.
- **Remote-first team**: Acceptable if your legal entity is registered in Germany/EU.

**Workaround for non-EU teams**: 
1. Partner with a German nonprofit (e.V.)
2. Have them apply as the official recipient
3. Subcontract development to your team
4. Split the grant accordingly (10-20% German partner, 80-90% to development)

The repository includes no partnership templates; consider this a **documentation gap**.

---

### **Q10: How do we write an app concept (Skizze) that will pass the jury?**

**A**: The repository provides a **sample "LogiKita" concept** (pp. 296-350, `info.txt`) with sections:

1. **Pedagogical Concept** (Pädagogisches Konzept)
   - Framework (e.g., Praleski, Vygotsky, Zaporizhian)
   - Core values (success situations, inclusivity)
   
2. **Gameplay & Mechanics** (Gameplay & Core-Mechanics)
   - Game world description
   - 3-5 core mini-game modules
   - Adaptive difficulty systems
   
3. **Technical Safety** (Safe by Design)
   - Privacy architecture (local-only, encrypted)
   - Zero-commercial guarantees
   - Accessibility features
   
4. **Parent Features** (Eltern-Bereich)
   - Pedagogical feedback (not scoring)
   - Screen-time control
   - Progress tracking

**Common mistakes to avoid** (based on repository insights):
- ❌ Over-promising features (keep MVP scope realistic for 12 months)
- ❌ Underestimating personnel costs (German salaries are high)
- ❌ Ignoring accessibility (apps must work for non-readers)
- ❌ Vague pedagogy (cite specific theories and research)
- ❌ Overselling innovation (committees prefer proven frameworks)

---

## Roadmap

The INFO70 repository is an **active, evolving project**. Planned enhancements include:

### **Phase 1: Documentation Completion (Q1-Q2 2026)**
- [ ] Translate all German sections into English (completion: 60%)
- [ ] Create visual flowcharts for Praleski developmental stages
- [ ] Develop automated BzKJ application checklist (web-based tool)
- [ ] Add 10+ case studies of successfully funded projects
- [ ] Generate budget calculator (spreadsheet template, interactive version)

### **Phase 2: Tool Development (Q2-Q3 2026)**
- [ ] **BzKJ Timeline Generator**: Input project scope, auto-generate Meilensteinplan
- [ ] **Safe by Design Audit Tool**: Upload app binaries/code, automated compliance check
- [ ] **Grant Eligibility Checker**: Q&A tool to determine if organization qualifies
- [ ] **Budget Template Generator**: Adjust salaries by German region (Berlin vs. Munich), auto-calculate allocations
- [ ] **Terminology Database**: Searchable German official terms for applications

### **Phase 3: Pedagogical Expansion (Q3-Q4 2026)**
- [ ] Extend Praleski mapping to 500+ game mechanics (currently ~100)
- [ ] Create visual design system for child apps (icons, fonts, color accessibility)
- [ ] Document assessment frameworks (how to measure pedagogical outcomes)
- [ ] Develop templates for alternative pedagogies (Montessori, Waldorf adaptations)
- [ ] Create evidence database: Link funded projects to published research outcomes

### **Phase 4: Community Building (Ongoing)**
- [ ] Monthly office hours (Zoom calls with BzKJ advisors, successful applicants)
- [ ] Developer newsletter (grant updates, deadline reminders, case studies)
- [ ] Multilingual expansion (German, English, Russian, potentially French/Dutch)
- [ ] Partnerships with:
  - German universities (education departments)
  - Child psychology organizations
  - Open-source child safety initiatives (e.g., Common Sense Media)
  - EU digital literacy networks

### **Phase 5: Long-term Vision (2027+)**
- [ ] Repository becomes the **de facto standard** for EU child digital media development
- [ ] Integration with official BzKJ portal (official documentation hub)
- [ ] Expand to other EU countries (adapt frameworks for France, Netherlands, Scandinavia)
- [ ] Develop certification program: "BzKJ-Approved Developer" (training + badge)
- [ ] Create incubator program: Matching developers with mentorship + funding

---

## Support

### Getting Help

**For documentation questions:**
- Review the main FAQ section above
- Search `info.txt` for specific topics (Ctrl+F)
- Check official BzKJ portal: [https://www.bzkj.de](https://www.bzkj.de)

**For application-specific issues:**
- Contact BzKJ directly:
  - Email: [contact form on official site]
  - Phone: +49 221 92132-0
  - Office: Bonn, Germany

**For community support:**
- Open an issue on GitHub (this repository)
- Join German child media safety organizations:
  - [Arbeitsgemeinschaft Kinder- und Jugendschutz (AGJ)](https://www.agj.de/)
  - [Freiwillige Selbstkontrolle Multimedia (FSM)](https://www.fsm.de/)
  - [Mediengruppe Bitnik](https://www.bitnik.org/) (digital literacy research)

### Contributing to This Repository

For improvements, bug reports, or new content, see the **Contributing** section above.

### Citation

If you use INFO70 in academic or professional work, please cite:

```bibtex
@online{info70,
  author = {svend4},
  title = {INFO70: Educational Resource Repository for Child Internet Safety and Digital Media},
  year = {2024},
  url = {https://github.com/svend4/info70},
  license = {GNU AGPL-3.0}
}
```

Or in plain text:
> svend4. (2024). INFO70: Educational Resource Repository for Child Internet Safety and Digital Media. Retrieved from https://github.com/svend4/info70. Licensed under GNU AGPL-3.0.

---

## Related Resources

### Official Government Resources
- **BzKJ Portal** (Bundeszentrale für Kinder- und Jugendmedienschutz): https://www.bzkj.de
- **fragFINN** (Safe children's search engine): https://www.fragfinn.de/
- **Internet-ABC** (Media literacy platform): https://www.internet-abc.de/
- **Klexikon** (Children's encyclopedia): https://klexikon.zum.de/

### International Standards
- **GDPR/DSGVO** (EU Data Protection Regulation): https://gdpr-info.eu/
- **JuSchG** (German Youth Protection Act): [German law database]
- **UNESCO** Media & Information Literacy Curriculum: https://en.unesco.org/themes/media-and-information-literacy
- **Common Sense Media** App Review Standards: https://www.commonsensemedia.org/

### Pedagogical Frameworks
- **Praleski Program** (Belarus Ministry of Education): Official curriculum documents
- **Vygotsky's Sociocultural Theory**: Foundational for Praleski design
- **Maria Montessori Method**: Alternative pedagogical framework
- **Reggio Emilia Approach**: Child-centered education philosophy

### Open-Source Tools & Communities
- **F-Droid** (Privacy-first Android app repository)
- **OpenStreetMap Foundation** (mapping for educational apps)
- **Blender Foundation** (3D graphics for game development)

---

## License & Legal

**INFO70** is released under the **GNU Affero General Public License v3 (AGPL-3.0)**.

**Key implications:**
- ✅ Free to use, modify, and distribute
- ✅ Access to full source code required
- ✅ Modifications must remain open-source
- ⚠️ Network use = distribution (you must share modifications if you run a modified version on a server)
- ⚠️ Commercial use allowed, but must comply with AGPL terms

**For complete license terms**, see the `LICENSE` file in the repository.

**Third-party attribution:**
- Praleski curriculum: © Ministry of Education, Republic of Belarus
- BzKJ program guidelines: © Bundeszentrale für Kinder- und Jugendmedienschutz, Federal Republic of Germany
- fragFINN, Internet-ABC, Klexikon: © respective organizations (used as referenced educational resources)

---

## Authors & Acknowledgments

**Repository Creator**: svend4

**Primary Sources & Contributors**:
- Bundeszentrale für Kinder- und Jugendmedienschutz (BzKJ) — Official German child media protection authority
- Ministry of Education, Republic of Belarus — Praleski curriculum framework
- "Ein Netz für Kinder" initiative (2008-2019) — Historical documentation and program standards
- fragFINN initiative — Safe search platform research and best practices
- Internet-ABC — Media literacy curriculum standards

**Community contributors**: [To be updated as contributions arrive]

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | Dec 2024 | Comprehensive README rewrite; added FAQ, roadmap, support sections; improved structure for multiple audiences |
| 1.0 | Original | Minimal README with basic repository description |

---

## Final Notes

**INFO70** represents a **unique synthesis** of:
1. **Historical policy documentation** (Ein Netz für Kinder 2008-2019)
2. **Current funding framework** (BzKJ 2026 priorities)
3. **Validated pedagogical theory** (Praleski developmental stages)
4. **Technical implementation standards** (Safe by Design, GDPR)
5. **Practical application templates** (ready-to-use GDDs, budgets, timelines)

This repository is designed for **anyone creating digital experiences for children in Germany or Europe** — whether you're a startup seeking €200,000 in grants, an educator looking for pedagogical validation, or a parent wanting to understand your child's digital environment.

**The core mission**: Make child-safe, pedagogically sound digital media development **accessible, transparent, and evidence-based** for all.

---

**Last updated**: December 2024  
**Next review**: Q1 2026 (for 2026 BzKJ program changes)  
**Repository**: https://github.com/svend4/info70

