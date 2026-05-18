# Lehrveranstaltung: Critical AI – Data Ethics for a Digital Society

**Studiengang:** Micro-Credential (2 ECTS), interdisziplinär
**Semester:** —
**Sprache:** de

---

## Kapitelübersicht — Modul 1: How AI Systems Work

| Nr | Titel | Datei | Status | Kernthemen |
|---|---|---|---|---|
| 01 | KI entmystifizieren | kap-01-was-ist-ki.qmd | ✅ fertig | Anthropomorphisierung, Machine Learning, ANI/AGI/ASI, Soziotechnische Assemblagen |
| 02 | Die drei Säulen: Algorithmen, Daten, Rechenleistung | kap-02-drei-saeulen.qmd | ✅ fertig | Algorithmen, Training Data, Compute, Big Data (4 Vs), GPU/TPU, Machtkonzentration |
| 03 | Wie Modelle lernen | kap-03-wie-modelle-lernen.qmd | ✅ fertig | Trainingsprozess, Supervised/Unsupervised Learning, Modell als Artefakt, Brittleness, Generalisierung |
| 04 | KI-Typen in der Praxis | kap-04-ki-typen.qmd | ✅ fertig | Prädiktive KI, Generative KI, LLMs, Halluzinationen, Anwendungsbeispiele |
| 05 | Wenn Systeme „entscheiden" | kap-05-wenn-systeme-entscheiden.qmd | ✅ fertig | Black Box/Opazität, Automation Bias, Accountability Gap, Werteeinbettung, Brücke zu Modul 2 |

**Status-Legende:** ✅ fertig · 🔄 aktiv · 📋 geplant · ⏸ pausiert

---

## Kapitelübersicht — Modul 2: Bias, Fairness & Accountability

| Nr | Titel | Datei | Status | Kernthemen |
|---|---|---|---|---|
| 06 | Algorithmische Diskriminierung | kap-06-algorithmische-diskriminierung.qmd | ✅ fertig | Algorithmic Bias, 4 Bias-Familien, Proxy-Variablen, Feedback Loops, historische Muster |
| 07 | Fairness — was bedeutet das eigentlich? | kap-07-fairness.qmd | ✅ fertig | Algorithmic Fairness (Group/Individual/Counterfactual), mathematische Inkompatibilität, COMPAS-Fallstudie |
| 08 | Black Box, XAI und das Recht zu wissen | kap-08-black-box-xai.qmd | ✅ fertig | Black Box/Opazität (Burrell 3 Typen), XAI-Methoden (LIME/SHAP), Erklärbarkeit als Rechtsanspruch |
| 09 | Der EU AI Act — risikobasiert regulieren | kap-09-eu-ai-act.qmd | ✅ fertig | 4 Risikokategorien, Hochrisiko-Pflichten, GPAI-Regeln, Regulatory Sandboxes, Penalties |
| 10 | Verantwortung, DSGVO und Governance | kap-10-accountability-governance.qmd | ✅ fertig | Accountability Gap, HITL/HOTL/HOOTL, DSGVO Art. 22, AI Act Art. 86, AI Governance-Ebenen |

**Status-Legende:** ✅ fertig · 🔄 aktiv · 📋 geplant · ⏸ pausiert

---

## Kursweite Lernziele

**Modul 1**

1. KI-Systeme präzise beschreiben — jenseits von Popkultur-Metaphern und Anthropomorphisierung
2. Die soziotechnische Natur von KI erkennen: Daten, Arbeit, Infrastruktur und Macht als konstituierende Elemente
3. Verschiedene KI-Typen (prädiktiv, generativ) und ihre spezifischen Risikoprofile unterscheiden
4. Automatisierte Entscheidungen kritisch einordnen — Bias, Opazität und Accountability Gap benennen
5. Regulatorische Grundbegriffe (EU AI Act, GPAI, Hochrisiko-KI) auf konkrete Systeme anwenden

**Modul 2**

6. Algorithmische Diskriminierung erkennen und erklären — Bias-Quellen, Bias-Familien, Fallbeispiele (COMPAS, Amazon, Gender Shades)
7. Fairness-Kriterien und ihre mathematischen Spannungen benennen und auf reale Systeme beziehen
8. Opazität und Erklärbarkeit unterscheiden — Burrells Drei-Typen-Taxonomie anwenden, XAI-Methoden einordnen
9. Den EU AI Act in seiner Grundstruktur verstehen — Risikokategorien, Hochrisiko-Pflichten und GPAI-Regeln auf konkrete Fälle anwenden
10. Accountability-Strukturen beurteilen — Verantwortungsvakuum, menschliche Aufsicht (HITL/HOTL/HOOTL) und DSGVO Art. 22 auf automatisierte Entscheidungen anwenden

---

## Terminologie-Konventionen

- **KI** = Künstliche Intelligenz — beim ersten Vorkommen im Kapitel ausschreiben
- **ANI** = Artificial Narrow Intelligence (nicht „schwache KI" als primärer Begriff)
- **AGI** = Artificial General Intelligence
- **ASI** = Artificial Super Intelligence
- **ML** = Machine Learning — beim ersten Vorkommen ausschreiben
- **LLM** = Large Language Model — beim ersten Vorkommen ausschreiben
- Englische Fachtermini werden beim ersten Vorkommen kursiviert und erklärt: *Automation Bias*, *Ground Truthing*, *Ghost Work*
- „Modell" bezeichnet immer das fertige ML-Artefakt (nicht das konzeptuelle Modell)
- Personenbezeichnungen: Genderzeichen `:innen` (Entwickler:innen, Nutzer:innen)

---

## Kapitel-Leitfragen

| Nr | Leitfrage |
|---|---|
| 01 | Was ist KI wirklich — und was nicht? |
| 02 | Woraus besteht ein KI-System eigentlich? |
| 03 | Was passiert beim Training, und was ist ein „Modell"? |
| 04 | Was tun verschiedene KI-Systeme — und wie unterscheiden sie sich? |
| 05 | Was steckt hinter einer automatisierten Entscheidung? |
| 06 | Warum diskriminieren KI-Systeme — und wie entsteht das? |
| 07 | Was heißt „fair" — und warum kann ein System nicht alles gleichzeitig sein? |
| 08 | Wer kann erklären, was eine KI entschieden hat — und warum ist das so schwer? |
| 09 | Wie reguliert Europa KI-Risiken — und wen schützt der AI Act? |
| 10 | Wer trägt Verantwortung, wenn ein Algorithmus falsch liegt? |

---

## Kontext-Verzeichnis

```
book/                                           ← Quarto-Buch & Skills-Arbeitsverzeichnis
├── _quarto.yml
├── _curriculum.md                              ← diese Datei
├── index.qmd
├── kap-01-was-ist-ki.qmd                       ✅
├── kap-02-drei-saeulen.qmd                     ✅
├── kap-03-wie-modelle-lernen.qmd               ✅
├── kap-04-ki-typen.qmd                         ✅
├── kap-05-wenn-systeme-entscheiden.qmd         ✅
├── kap-06-algorithmische-diskriminierung.qmd   ✅ (widget: feedback-loop · diagram: feedback-loop)
├── kap-07-fairness.qmd                         ✅ (widget: fairness-simulator · diagram: compas-fairness-konflikt)
├── kap-08-black-box-xai.qmd                    ✅ (widget: opazitaetstypen)
├── kap-09-eu-ai-act.qmd                        ✅ (widget: risiko-explorer · diagram: risikopyramide)
├── kap-10-accountability-governance.qmd        ✅ (widget: hitl-spektrum · diagram: accountability-gap)
├── widgets/
│   ├── kapitel-01/ … kapitel-05/  (Modul 1 Widgets)
│   ├── kapitel-06/widget-feedback-loop.html
│   ├── kapitel-07/widget-fairness-simulator.html
│   ├── kapitel-08/widget-opazitaetstypen.html
│   ├── kapitel-09/widget-risiko-explorer.html
│   └── kapitel-10/widget-hitl-spektrum.html
└── diagrams/
    ├── kapitel-01/ … kapitel-02/  (Modul 1 Diagramme)
    ├── kapitel-06/feedback-loop.png
    ├── kapitel-07/compas-fairness-konflikt.png
    ├── kapitel-09/risikopyramide.png
    └── kapitel-10/accountability-gap.png
```

Wiki (Second Brain): `/Users/christiankraus/Library/Mobile Documents/com~apple~CloudDocs/01_THWS/07_Brains/Ethics_AI/wiki/` (Symlink: `project/wiki`)
Raw Sources: `/Users/christiankraus/Library/Mobile Documents/com~apple~CloudDocs/01_THWS/07_Brains/Ethics_AI/raw/` (Symlink: `project/raw`)
