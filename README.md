<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img src="assets/banner-light.svg" alt="Shezin Khais, Computer Science Graduate, Python Tooling, Android, Web and XR" />
</picture>

Computer science graduate building small, focused things: developer tooling and
research-analysis utilities in Python, Android apps in Kotlin, full-stack web
work in Node, and AR in Unity. I try to make the tools genuinely usable rather than demos, so
they carry test suites and READMEs that explain both how they work and where
they fall short, and the Python ones run their tests in GitHub Actions on every
push.

[![Portfolio](https://img.shields.io/badge/Portfolio-shezinkhais.github.io-3776AB?style=flat-square&logo=githubpages&logoColor=white)](https://shezinkhais.github.io/)
[![Email](https://img.shields.io/badge/Email-shezinkhais%40gmail.com-informational?style=flat-square&logo=gmail&logoColor=white)](mailto:shezinkhais@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shezinkhaiser-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shezinkhaiser/)

---

### Featured

**[C.L.I.P](https://github.com/ShezinKhais/Cognitive_Learning_Intelligence_Platform)** &nbsp;·&nbsp; [site](https://cliplearning.netlify.app/) &nbsp;·&nbsp; [![CI](https://github.com/ShezinKhais/Cognitive_Learning_Intelligence_Platform/actions/workflows/ci.yml/badge.svg)](https://github.com/ShezinKhais/Cognitive_Learning_Intelligence_Platform/actions/workflows/ci.yml)

Team capstone (CSIT321, University of Wollongong in Dubai), now finished, and
placed third at the university's innovation fair in 2026. A Microsoft Teams app
that generates comprehension checkpoints from a lecturer's own slides, then
surfaces who is following while the class is still running. The lecturer approves
every question before it reaches a student, inference runs on self-hosted
infrastructure rather than an external API, and no video, audio or transcript is
ever stored.

*FastAPI · React · PostgreSQL · local LLM inference*

**[Clearlane](https://github.com/ShezinKhais/clearlane)**

An Android routing app that looks for the least congested way to a destination
instead of the quickest one, and tells you exactly what the calm route costs in
minutes. Built for the UAE, where five motorways run the same direction a few
kilometres apart and a routing API asked for alternatives will never offer you
the far one. Includes a driving screen with speed against the posted limit and
warnings from 1,566 real camera positions, plus a congestion model, a drive
score, and Salik tariff windows. 102 tests across the pure-Kotlin modules.

*Kotlin · Jetpack Compose · MapLibre · routing and congestion modelling*

**[Pearl Hunters AR](https://github.com/ShezinKhais/pearl-hunters-ar)**

A passthrough AR treasure hunt for the Meta Quest 3, built solo and themed on
Gulf pearl diving. You solve riddles to find clues placed around your own room,
then step through a portal into an underwater dhow wreck. The 3D models and the
character voice lines are mine as well. Standalone headset performance came from
triangle budgets, LODs, GPU instancing and texture compression rather than from
turning the detail down, and there is a phone fallback for anyone without a
headset.

*Unity · C# · AR Foundation · Meta Quest 3*

**[CodeCartographer](https://github.com/ShezinKhais/codecartographer)** &nbsp;·&nbsp; [live demo](https://shezinkhais.github.io/codecartographer/) &nbsp;·&nbsp; [![tests](https://github.com/ShezinKhais/codecartographer/actions/workflows/tests.yml/badge.svg)](https://github.com/ShezinKhais/codecartographer/actions/workflows/tests.yml)

Static analysis for Python codebases: module dependency graphs, circular-import
detection via Tarjan's strongly connected components, a static call graph, and
dead-code detection. No runtime dependencies, and the graph algorithms are
implemented from scratch. It generates a self-contained HTML report, with the
import map, the findings as readable prose, and a view that traces how execution
reaches any function you name.

*Python · AST · graph algorithms · zero dependencies*

**[HarmonicDNA](https://github.com/ShezinKhais/harmonicDNA)** &nbsp;·&nbsp; [![tests](https://github.com/ShezinKhais/harmonicDNA/actions/workflows/tests.yml/badge.svg)](https://github.com/ShezinKhais/harmonicDNA/actions/workflows/tests.yml)

Applies Smith-Waterman local alignment, the bioinformatics algorithm for
comparing DNA sequences, to chord progressions extracted from audio. Two songs
in, out comes a similarity score and a visual alignment of the passages that are
most harmonically alike.

*Python · signal processing · sequence alignment*

---

### Web

**[Astana Elite](https://astana-elite.netlify.app/)**

A bilingual booking and workshop platform for a luxury and performance car
service centre in Dubai: English and Arabic, with a full right-to-left layout
rather than a mirrored afterthought. The part worth opening is the registration
card scanner. A customer photographs their Mulkiya and the make, model, year,
chassis number, plate and owner name fill themselves in, read by Tesseract and
pdf.js running in the browser, so the document never leaves the device. It fills
the chassis number only when the check digit validates or every pass agrees,
because a plausible wrong VIN is worse than an empty field. Behind the public
pages, in the codebase rather than on the static deploy the link above serves,
sit an Express API, a customer portal with estimate approval and invoices, and
a workshop console for status, rescheduling and reminders. 30 tests cover the
API and the card reader. The contact details on the live build are placeholders.

*Node · Express · SQLite · in-browser OCR*

**[Plot Twist](https://plottwisthackathonn.netlify.app/)**

A property matcher for the UAE market. You swipe through listings, a preference
model re-ranks the deck as you go, each asking price is set against the median
for the same bedroom count in the same community, and news headlines are tagged
with the areas they move. Built in one hour at a hackathon and left exactly as
submitted, so it is a sketch of an idea rather than a finished thing, and there
will be bugs.

*hackathon build, one hour, untouched since*

---

### In progress

**[EchoLock](https://github.com/ShezinKhais/echolock)** &nbsp;·&nbsp; [![tests](https://github.com/ShezinKhais/echolock/actions/workflows/tests.yml/badge.svg)](https://github.com/ShezinKhais/echolock/actions/workflows/tests.yml)

A voice-and-passphrase unlock overlay. The MFCC speaker-verification pipeline is
implemented from scratch on numpy, paired with a passphrase that rotates daily
and is checked by an offline speech recognizer. No pretrained speaker model and
no cloud calls. The README documents the measured tradeoffs behind the scoring
function and threshold, including the approach that looked safe and was not.

*Python · signal processing · speaker verification*

---

### Other projects

| Project | What it does |
|---|---|
| [claimaudit](https://github.com/ShezinKhais/claimaudit) | Tracks whether a paper's empirical claims are later confirmed, challenged, or extended by the work that cites them. |
| [Hypothesisgraveyard](https://github.com/ShezinKhais/Hypothesisgraveyard) | Finds scientific hypotheses that were published and then never meaningfully engaged with by later citations. |
| [argumentminer](https://github.com/ShezinKhais/argumentminer) | Extracts claims, premises, and the phrasing of eight logical fallacies from argumentative text, and lays the structure out as a readable report. |
| [federated-aml](https://github.com/ShezinKhais/federated-aml) | Federated Averaging (FedAvg) for fraud detection across simulated banks: models train locally, only weights are shared. |

---

### How these are built

The Python tools are standard-library-first where practical, with small
dependency footprints, pytest suites and GitHub Actions CI on every push. The
ones that depend on external APIs ship an offline demo mode so they run from a
fresh clone with no setup. Astana Elite is plain Node with no framework, built out
to static files and tested with the runtime's own test runner.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg" />
  <img src="assets/activity-light.svg" alt="Contribution activity over the past year" />
</picture>
