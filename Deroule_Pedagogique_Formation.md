# Déroulé pédagogique — Formation Python Intermédiaire CBC (actualisé)

**Scope de ce document :** planning du parcours **Python Intermédiaire**
(`02_Parcours_Intermediaire/`, 7 modules), construit à partir du brief client
(contenu repris dans chaque `Cours_Formateur_0N_*.ipynb`) et audité
(`02_Parcours_Intermediaire/audit_comments.txt`). Intègre le matériel transverse
(`04_Support_Spark_et_FAQ/`) et le mini-module de mise à niveau
(`03_Mini_Module_Debutant_Pandas/`), avec des points de contrôle **Quiz
Wooclap** après chaque module.

Un second parcours existe en parallèle, indépendant : **Python Débutants CBC**
(1 jour, `01_Parcours_Debutants_CBC/`, déroulé propre dans
`01_Parcours_Debutants_CBC/Deroule_Pedagogique_Journee.md`). Ce document-ci ne
le reprend pas, il le référence seulement comme option de mise à niveau.

**Prérequis techniques (poste participant) :** Python 3.10+, Jupyter, `pandas`,
`openpyxl`, `python-dateutil`, `matplotlib`, `pyspark` + Java compatible. Les
sections Oktopuss/LEDAS (Module 5) ne s'exécutent que dans l'environnement CBC
autorisé — appels propriétaires commentés dans le notebook.

**Avant la formation (à communiquer aux inscrits) :** si un participant n'a
jamais touché Pandas, lui envoyer en amont `03_Mini_Module_Debutant_Pandas/`
(2 notebooks, ~1h30 en autonomie) pour arriver à niveau sur Module 2 — ne pas
le traiter en salle, le temps de la journée n'en permet pas.

**9h00 – 16h00 chaque jour · 2 jours · 1h de déjeuner · 2 pauses de 15 min/jour**

---

## Jour 1 — Fondamentaux, Pandas, Imports, PySpark

| Horaire | Durée | Bloc | Support | Format |
|---|---|---|---|---|
| 9h00–9h15 | 15 min | Accueil, fil rouge dataset CBC (`DATASET/`), tour de table niveau Pandas | — | Intro formateur |
| 9h15–10h00 | 45 min | **Module 1** — Fondamentaux Python | `02_Parcours_Intermediaire/01_Fondamentaux_Python/Cours_Formateur_01_Fondamentaux_Python.ipynb` + `Cahier_Exercices_Participants_01.ipynb` en parallèle | Cours + pratique guidée |
| 10h00–10h10 | 10 min | 📊 **Quiz Wooclap 1** — variables, types, boucles, fonctions, compréhensions | thèmes : §1 à §8 du Module 1 | Quiz flash |
| 10h10–10h25 | 15 min | Pause | — | — |
| 10h25–11h25 | 60 min | **Module 2** — Pandas : préparation et analyse (le plus dense, 12 sections) | `02_Parcours_Intermediaire/02_Pandas_Preparation_Analyse/Cours_Formateur_02_...ipynb` + `Cahier_Exercices_Participants_02.ipynb` | Cours + pratique guidée |
| 11h25–11h35 | 10 min | 📊 **Quiz Wooclap 2** — filtres, doublons/NaN, groupby, merge, pivot | thèmes : §4, §5, §8, §9, §10 du Module 2 | Quiz flash |
| 11h35–12h00 | 25 min | Renfort optionnel (participants à l'aise seulement) : 2-3 exercices sur le vrai dataset clients CBC | `03_Mini_Module_Debutant_Pandas/Cahier_Exercices_Participants_Audit_CBC.ipynb` | Pratique autonome |
| 12h00–13h00 | 60 min | Déjeuner | — | — |
| 13h00–13h45 | 45 min | **Module 3** — Imports, fichiers, dates | `02_Parcours_Intermediaire/03_Imports_Fichiers_Dates/Cours_Formateur_03_...ipynb` + `Cahier_Exercices_Participants_03.ipynb` | Cours + pratique guidée |
| 13h45–13h55 | 10 min | 📊 **Quiz Wooclap 3** — lecture CSV/Excel multi-fichiers, date/datetime/timedelta/relativedelta | thèmes : §4 à §9 du Module 3 | Quiz flash |
| 13h55–14h55 | 60 min | **Module 4** — PySpark DataFrames | `02_Parcours_Intermediaire/04_PySpark_DataFrames/Cours_Formateur_04_...ipynb` + `Cahier_Exercices_Participants_04.ipynb` — projeter en ouverture `04_Support_Spark_et_FAQ/Spark_explique_simplement_en_schemas.ipynb` (schémas visuels avant la syntaxe) | Cours + pratique guidée |
| 14h55–15h10 | 15 min | Pause | — | — |
| 15h10–15h20 | 10 min | 📊 **Quiz Wooclap 4** — DataFrame distribué, Window, pivot Spark | thèmes : §2, §5, §7, §9 du Module 4 | Quiz flash |
| 15h20–15h50 | 30 min | Lecture guidée : code réel CBC commenté ligne par ligne (pont vers le Module 5 du lendemain) | `04_Support_Spark_et_FAQ/Notebook_CBC_commente_Orsys.ipynb` | Lecture commentée formateur |
| 15h50–16h00 | 10 min | Bilan Jour 1, questions ouvertes (piocher si besoin dans la banque de réponses) | `04_Support_Spark_et_FAQ/Python_Intermediaire_Reponses_Questions_Orsys.ipynb` | Discussion |

## Jour 2 — CBC interne, optimisation, reporting, synthèse

| Horaire | Durée | Bloc | Support | Format |
|---|---|---|---|---|
| 9h00–9h15 | 15 min | Retour sur Jour 1, questions en attente | — | Discussion |
| 9h15–10h15 | 60 min | **Module 5** — CBC Oktopuss/LEDAS (`read_latest`, partitions, `starting_date`) | `02_Parcours_Intermediaire/05_CBC_Oktopuss_LEDAS/Cours_Formateur_05_...ipynb` + `Cahier_Exercices_Participants_05.ipynb` — 📎 montrer `01_Parcours_Debutants_CBC/Annexe_Syntaxe_Interne_CBC.ipynb` (référence passive, jamais exécutée) | Cours + pratique guidée |
| 10h15–10h25 | 10 min | 📊 **Quiz Wooclap 5** — patrons de lecture LEDAS, points de contrôle du classeur source | thèmes : §6 à §10 du Module 5 | Quiz flash |
| 10h25–10h40 | 15 min | Pause | — | — |
| 10h40–11h40 | 60 min | **Module 6** — Optimisation Python/PySpark | `02_Parcours_Intermediaire/06_Optimisation_Python_PySpark/Cours_Formateur_06_...ipynb` + `Cahier_Exercices_Participants_06.ipynb` | Cours + pratique guidée |
| 11h40–11h50 | 10 min | 📊 **Quiz Wooclap 6** — filtres positifs/négatifs, cache, broadcast join, `explain()` | thèmes : §2, §3, §6, §8 du Module 6 | Quiz flash |
| 11h50–12h50 | 60 min | Déjeuner | — | — |
| 12h50–13h50 | 60 min | **Module 7** — Reporting, échantillonnage, Copilot | `02_Parcours_Intermediaire/07_Reporting_Echantillonnage_Copilot/Cours_Formateur_07_...ipynb` + `Cahier_Exercices_Participants_07.ipynb` | Cours + pratique guidée |
| 13h50–14h00 | 10 min | 📊 **Quiz Wooclap 7** — `sample`, pivot avec agrégation, prompts Copilot, lecture d'erreurs | thèmes : §3, §5, §8, §9 du Module 7 | Quiz flash |
| 14h00–14h15 | 15 min | Pause | — | — |
| 14h15–15h00 | 45 min | Mises en situation CBC — piocher 4 à 5 scénarios combinant plusieurs modules | `01_Parcours_Debutants_CBC/Mises_En_Situation_CBC.ipynb` | Démo narrée formateur |
| 15h00–15h45 | 45 min | 🏁 **Exercice Final combiné** (synthèse des 7 modules) + correction collective | `Cahier_Exercices_Participants_0N.ipynb` (exercice final de chaque module) puis `Cahier_Corrige_Formateur_0N.ipynb` | Synthèse |
| 15h45–16h00 | 15 min | 📊 **Quiz Wooclap Final** — 15 questions mixtes tous modules, classement équipe | tous modules | Quiz debrief ludique |

---

## Logique du fil rouge

Un seul dataset réel CBC (`DATASET/` — Clients, Contrats, Produits, Distribution,
Graydon, Codes_NACE, Codes_postaux, Segmentation) traverse les Modules 2 à 7. Le
Module 1 reste volontairement générique pour ne pas mélanger syntaxe Python pure
et données bancaires réelles dès le premier contact.

## Logique des Quiz Wooclap

Un quiz de 5 à 8 questions après **chaque** module, jamais avant — il vérifie que
le module vient d'être compris, pas qu'il sera retenu plus tard. Les questions
ne sont pas pré-écrites dans ce dépôt (Wooclap se crée en direct sur la
plateforme) ; les thèmes indiqués dans la colonne "Support" de chaque ligne de
quiz listent les sous-sections exactes du `Cours_Formateur_0N` à couvrir, pour
que le formateur rédige ses questions en 5 minutes avant la session. Alterner
QCM (concept) et réponse courte (syntaxe exacte) : le `Cours_Formateur_0N`
donne déjà les bonnes réponses en commentaire `# →`.

## Où se place chaque notebook

- **`02_Parcours_Intermediaire/01_` à `07_`** : le cœur de la journée — Cours
  projeté, Exercices en pratique guidée, Corrigé projeté seulement après
  recherche (fichier ignoré par git, voir `../.gitignore`).
- **`04_Support_Spark_et_FAQ/Spark_explique_simplement_en_schemas.ipynb`** :
  projeté en **ouverture** du Module 4 (schémas avant syntaxe), jamais après.
- **`04_Support_Spark_et_FAQ/Notebook_CBC_commente_Orsys.ipynb`** : lecture
  guidée en fin de Jour 1, pont vers le Module 5 (mêmes patrons `read_latest*`).
- **`04_Support_Spark_et_FAQ/Python_Intermediaire_Reponses_Questions_Orsys.ipynb`** :
  banque de réponses déjà posées par des groupes précédents — à garder sous la
  main, piocher la réponse exacte quand une question similaire revient.
- **`03_Mini_Module_Debutant_Pandas/`** : hors parcours Intermédiaire — à
  envoyer en pré-requis aux profils faibles en Pandas, ou en renfort optionnel
  après le Module 2 (cf. tableau Jour 1).
- **`01_Parcours_Debutants_CBC/Annexe_Syntaxe_Interne_CBC.ipynb`** et
  `Lexique_Commandes_CBC.ipynb` : références passives 📎, jamais exécutées en
  salle — à montrer brièvement et laisser en lecture libre.
- **`01_Parcours_Debutants_CBC/Mises_En_Situation_CBC.ipynb`** : banque de 12
  scénarios, 4-5 suffisent en Jour 2, le reste en lecture libre.

## Notes formateur

- Le Module 2 (Pandas, 12 sections) est le point de bascule de la journée : ne
  jamais le sacrifier, quitte à raccourcir le Module 7 (Copilot).
- Si le groupe a déjà fait `03_Mini_Module_Debutant_Pandas/` en amont : le
  Module 2 peut descendre à 45 min, le temps gagné va au renfort optionnel sur
  le dataset CBC réel plutôt qu'à avancer le programme.
- Les Modules 5 et 6 sont les plus spécifiques CBC (Oktopuss/LEDAS,
  optimisation cloud) : cœur du besoin exprimé dans le brief client — ne
  jamais les compresser pour rattraper du retard pris en Module 1-3.
- Si le Quiz Wooclap d'un module révèle un taux de réussite faible (<60%),
  reprendre 5 min sur le point raté avant d'enchaîner.
