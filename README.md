# quiz-eco 🧠

Interactive self-assessment test engine for ECO (Expresión y Comunicación in Early Childhood Education / 0–6 years).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the DevQuiz-Hub ecosystem.

## 📚 Core Topics Covered

* **Foundations of Communication & Human Language:**
  * Communication vs. expression, communicative process elements (sender, receiver, code, message, channel, context), semantic noise, and non-verbal codes (kinesic/gestural, proxemic/spatial, paralinguistic).
  * Characteristics of human language (arbitrariness, conventionality, stability, structure dependence, monemes) and linguistic study levels (phonology, semantics, syntax/morphosyntax, pragmatics).
  * Early Childhood curriculum framework (RD 95/2022 and Decree 36/2022 of the Community of Madrid) and types of expression (oral, corporal, plastic, musical, logical-mathematical, graphic).
* **Language Acquisition, Theories & Developmental Stages (0–6 years):**
  * Internal factors (biological/neurological/sensory and cognitive functions such as attention, memory, and symbolic function) and external factors (such as verbal stimulation).
  * Theoretical perspectives: Vygotsky (social context and language as basis of thought), Bruner (LASS and scaffolding), Chomsky (innatist/generativist approach and LAD), and Halliday's communicative functions (including Phase II transition).
  * Developmental stages: pre-linguistic period (0–12 months, protoconversations, deictic gestures), non-combinatory language stage (13–26 months, holophrases), and combinatory language stage (including telegraphic speech and multi-word/complex sentences).
* **SAAC, Bilingualism, Speech/Language Difficulties, Literacy & Children's Literature:**
  * Augmentative and Alternative Communication Systems (SAAC): aided vs. unaided systems (such as Benson Schaeffer's Total Communication Program, SPC, Bliss system) and alternative vs. augmentative roles.
  * Bilingualism, diglossia vs. dysglossia, CLIL/AICLE approach, sociocultural deprivation effects, and articulation/speech disorders (such as functional dyslalia).
  * Literacy initiation methods (synthetic/bottom-up, analytic/top-down, eclectic/mixed), children's literature and oral tradition (rhymed songs/pre-cuentos, riddles, age-tailored story selection for 0–3 and 3–5 years), psychomotricity vs. corporal expression, and dramatic play vs. children's theater.

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `eco_questions.json`: Holds the structured question schema (`settings`, `questions` with `single_choice` format, explanatory justifications, and `meta` tags)[cite: 1].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-eco/
