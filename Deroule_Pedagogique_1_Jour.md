# Déroulé pédagogique — Python Intermédiaire CBC, 1 jour

**9h00 – 16h00 · 30 min déjeuner · 2 pauses de 15 min · 6h00 de formation effective**

| Horaire | Durée | Bloc | Support | Format |
|---|---|---|---|---|
| 9h00–9h15 | 15 min | Accueil, fil rouge dataset CBC (`DATASET/`) | — | Intro formateur |
| 9h15–10h30 | 75 min | **Chapitre 1 — Pandas : préparation et analyse** (module le plus dense : filtres, nettoyage, groupby, merge, pivot) | `01_Pandas_Preparation_Analyse/Cours_Formateur_02_Pandas_Preparation_Analyse.ipynb` + `Cahier_Exercices_Participants_02.ipynb` | Cours + pratique guidée |
| 10h30–10h35 | 5 min | 📊 **Quiz Wooclap 1** — filtres, doublons/NaN, groupby, merge, pivot | §4, §5, §8, §9, §10 | Quiz flash |
| 10h35–10h50 | 15 min | Pause | — | — |
| 10h50–11h25 | 35 min | **Chapitre 2 — Imports, fichiers, dates** | `02_Imports_Fichiers_Dates/Cours_Formateur_03_Imports_Fichiers_Dates.ipynb` + `Cahier_Exercices_Participants_03.ipynb` | Cours + pratique guidée |
| 11h25–11h30 | 5 min | 📊 **Quiz Wooclap 2** — lecture CSV/Excel multi-fichiers, date/datetime/timedelta/relativedelta | §4 à §9 | Quiz flash |
| 11h30–12h30 | 60 min | **Chapitre 3 — PySpark DataFrames** — ouvrir par les schémas visuels avant la syntaxe | `03_PySpark_DataFrames/Spark_explique_simplement_en_schemas.ipynb` (10 min) puis `Cours_Formateur_04_PySpark_DataFrames.ipynb` + `Cahier_Exercices_Participants_04.ipynb` | Lecture visuelle + cours + pratique |
| 12h30–13h00 | 30 min | Déjeuner | — | — |
| 13h00–13h05 | 5 min | 📊 **Quiz Wooclap 3** — DataFrame distribué, Window, pivot Spark | §2, §5, §7, §9 | Quiz flash (relance après pause) |
| 13h05–13h55 | 50 min | **Chapitre 4 — CBC Oktopuss/LEDAS** (`read_latest`, partitions, `starting_date`) — 📎 pointer `Annexe_Syntaxe_Interne_CBC.ipynb` en lecture, jamais exécutée | `04_CBC_Oktopuss_LEDAS/Cours_Formateur_05_CBC_Oktopuss_LEDAS.ipynb` + `Cahier_Exercices_Participants_05.ipynb` | Cours + pratique guidée |
| 13h55–14h00 | 5 min | 📊 **Quiz Wooclap 4** — patrons de lecture LEDAS, points de contrôle du classeur source | §6 à §10 | Quiz flash |
| 14h00–14h15 | 15 min | Pause | — | — |
| 14h15–14h55 | 40 min | **Chapitre 5 — Optimisation Python/PySpark** | `05_Optimisation_Python_PySpark/Cours_Formateur_06_Optimisation_Python_PySpark.ipynb` + `Cahier_Exercices_Participants_06.ipynb` | Cours + pratique guidée |
| 14h55–15h00 | 5 min | 📊 **Quiz Wooclap 5** — filtres positifs/négatifs, cache, broadcast join, `explain()` | §2, §3, §6, §8 | Quiz flash |
| 15h00–15h35 | 35 min | **Chapitre 6 — Reporting, échantillonnage, Copilot** | `06_Reporting_Echantillonnage_Copilot/Cours_Formateur_07_Reporting_Echantillonnage_Copilot.ipynb` + `Cahier_Exercices_Participants_07.ipynb` | Cours + pratique guidée |
| 15h35–15h40 | 5 min | 📊 **Quiz Wooclap 6** — `sample`, pivot avec agrégation, prompts Copilot, lecture d'erreurs | §3, §5, §8, §9 | Quiz flash |
| 15h40–15h55 | 15 min | 2 Mises en situation CBC (piochées) + 🏁 synthèse rapide | `Annexes/Mises_En_Situation_CBC.ipynb` | Démo narrée |
| 15h55–16h00 | 5 min | Clôture — pointeurs `Annexes/Lexique_Commandes_CBC.ipynb` et FAQ pour la suite | `Annexes/Python_Intermediaire_Reponses_Questions_Orsys.ipynb` | Discussion |

**Total : 420 min (9h00→16h00) = 15+75+5+15+35+5+60+30+5+50+5+15+40+5+35+5+15+5.**

---

## Pourquoi ces 6 chapitres, et pas plus

Ce parcours assume un public déjà à l'aise avec la syntaxe Python de base (c'est
le sens de "Intermédiaire" dans le titre, et le brief client démarre directement
au pavé de connexion, jamais aux variables/boucles). Sur cette base, 6 chapitres
suffisent à couvrir le brief complet en une seule journée de 6h00 effectives.

## Notebooks délibérément exclus de ce parcours (doublons)

| Notebook / dossier ignoré | Pourquoi |
|---|---|
| `Cahier_Exercices_Python_Intermediaire/01_Fondamentaux_Python/` | Public intermédiaire suppose déjà acquis variables/boucles/fonctions — à envoyer en pré-requis seulement si besoin, jamais en salle sur une journée aussi dense. |
| `v2 formation/` (dossier entier) | Version pré-audit des mêmes 7 modules, remplacée par `Cahier_Exercices_Python_Intermediaire/` (voir `audit_comments.txt`). Pur doublon, aucun contenu propre. |
| `Formation_CBC_Python/Cours_Formateur_Python_CBC.ipynb` + `Cahier_Exercices_Participants_CBC.ipynb` + `Cahier_Corrige_Formateur_CBC.ipynb` | Trio "Débutants CBC" qui recouvre les mêmes thèmes (fondamentaux + Pandas + CBC Oktopuss) en moins approfondi — doublon du contenu des Chapitres 1 et 4 ici, pour un public différent (vrais débutants). |
| `Notebook_CBC_commente_Orsys.ipynb` | Mêmes 4 patrons de lecture (`read_latest`, `read_latest_days`, `read`+partitions, fenêtre glissante) déjà enseignés en détail au Chapitre 4 — doublon, pas de contenu nouveau. |
| `Cahier_Debutant_Audit_Clientele_CBC/` (mini-module pandas) | Mêmes opérations (filtrer, trier, grouper, merger) sur les mêmes tables (Clients/Segmentation/Codes_postaux) déjà couvertes au Chapitre 1, en version simplifiée — doublon pour ce public-ci. Reste utile comme pré-requis à envoyer à un public plus faible, hors de cette journée.

## Notebooks ajoutés dans un chapitre existant (pas de doublon, valeur propre)

- `Spark_explique_simplement_en_schemas.ipynb` → copié dans `03_PySpark_DataFrames/` :
  vulgarisation visuelle, aucun équivalent dans le cours PySpark textuel.
- `Annexe_Syntaxe_Interne_CBC.ipynb` → copié dans `04_CBC_Oktopuss_LEDAS/` :
  référence de syntaxe interne CBC, jamais exécutée en salle, 📎 à montrer en passant.

## Ce qui reste en annexe (pas un chapitre, pas chronométré)

- `Annexes/Mises_En_Situation_CBC.ipynb` — banque de 12 scénarios métier ; en
  piocher 2 pour le bloc 15h40, le reste en lecture libre pour qui finit vite.
- `Annexes/Lexique_Commandes_CBC.ipynb` — glossaire de commandes, référence
  post-formation.
- `Annexes/Python_Intermediaire_Reponses_Questions_Orsys.ipynb` — FAQ formateur
  (réservé, voir `.gitignore`), à consulter en direct si une question posée
  dans la salle a déjà une réponse préparée.

## Logique des Quiz Wooclap

Un quiz de 5 min après **chaque** chapitre, jamais avant. Les questions ne sont
pas pré-écrites ici (Wooclap se crée en direct sur la plateforme) ; les
sections listées dans la colonne "Support" du tableau donnent exactement quoi
couvrir. Si le taux de réussite d'un quiz est faible (<60%), reprendre 5 min
sur le point raté avant le chapitre suivant — quitte à raccourcir le Chapitre 6
(Copilot, le moins indispensable) pour compenser.

## Notes formateur

- Le Chapitre 1 (Pandas, 75 min) est le socle de toute la journée : tout le
  reste du dataset en dépend. Ne jamais le raccourcir pour rattraper du retard.
- Le Chapitre 3 démarre volontairement par les schémas visuels (10 min) avant
  la syntaxe : ne pas inverser l'ordre, c'est ce qui rend PySpark compréhensible
  à un public qui vient de SQL/SAS.
- Les Chapitres 4 et 5 (CBC Oktopuss/LEDAS, Optimisation) sont le cœur du
  besoin exprimé dans le brief client — à ne jamais sacrifier en premier si le
  temps manque.
