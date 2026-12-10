# Déroulé pédagogique — Formation Python Débutants CBC

**Prérequis techniques (poste participant) :** Python 3.10+, Jupyter (Notebook ou
JupyterLab), et les paquets `pandas`, `numpy`, `python-dateutil` (`pip install pandas
numpy python-dateutil`). Les notebooks lisent `../DATASET/*.csv` par chemin relatif :
garder le dossier `Formation_CBC_Python/` au même niveau que `DATASET/`. Aucun
prérequis Python préalable n'est nécessaire — le Module 0 part de zéro.

**9h00 – 16h00 · 30 min pause déjeuner · 2 pauses de 15 min · 6h00 de formation effective**

| Horaire | Durée | Bloc | Support | Format |
|---|---|---|---|---|
| 9h00–9h15 | 15 min | Accueil, présentation du fil rouge CBC et du dataset | — | Intro formateur |
| 9h15–10h00 | 45 min | Module 0 — Les bases du langage Python (variables, types, listes, boucles, conditions, dictionnaires, import) | `Cours_Formateur_Python_CBC.ipynb` (Module 0) | Cours + démo |
| 9h15–10h00 | — | → Exercices 1 et 2 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 10h00–10h15 | 15 min | Pause | — | — |
| 10h15–10h55 | 40 min | Module 1 — Pavé de connexion & environnement | `Cours...` (Module 1) | Cours + démo |
| 10h15–10h55 | — | → Exercice 3 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 10h55–11h10 | 15 min | Module 2 — Librairies & Imports | `Cours...` (Module 2) | Cours + démo |
| 10h55–11h10 | — | → Exercice 4 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 11h10–11h55 | 45 min | Module 3 — Paramètres (dates, DataFrame manuel) | `Cours...` (Module 3) | Cours + démo |
| 11h10–11h55 | — | → Exercices 5 et 6 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 11h55–12h30 | 35 min | Module 4 — Inputs : lecture optimisée (partie 1) | `Cours...` (Module 4) | Cours + démo |
| 12h30–13h00 | 30 min | Déjeuner | — | — |
| 13h00–13h25 | 25 min | Module 4 — Inputs : lecture optimisée (fin) + Exercices 7 et 8 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 13h25–14h25 | 60 min | Module 5 — Transformations (jointures, types, groupby) | `Cours...` (Module 5) | Cours + démo |
| 13h25–14h25 | — | → Exercices 9, 10, 11, 12 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 14h25–14h40 | 15 min | Pause | — | — |
| 14h40–15h10 | 30 min | Module 6 — Affichage résumé & échantillonnage (pivot) | `Cours...` (Module 6) | Cours + démo |
| 14h40–15h10 | — | → Exercice 13 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 15h10–15h25 | 15 min | Module 7 — CoPilot vs Python | `Cours...` (Module 7) | Discussion + démo |
| 15h10–15h25 | — | → Exercice 14 | `Cahier_Exercices_Participants_CBC.ipynb` | Pratique guidée |
| 15h25–16h00 | 35 min | 🏁 Exercice Final + correction collective + clôture | `Cahier_Exercices_Participants_CBC.ipynb` puis `Cahier_Corrige_Formateur_CBC.ipynb` | Synthèse |

**Logique du fil rouge** : un seul extrait de données réelles CBC Banque (8 fichiers
CSV liés — Clients, Contrats, Produits, Distribution, Graydon, Codes_NACE,
Codes_postaux, Segmentation) traverse toute la journée, à partir du Module 1. Le
Module 0, lui, utilise volontairement des exemples très simples et génériques (un
solde de compte, une liste de montants) pour ne pas mélanger "apprendre Python" et
"comprendre un vrai jeu de données bancaires" en même temps — les deux viennent
ensuite, à partir du Module 1.

**Où se place quoi** :
- `Cours_Formateur_Python_CBC.ipynb` : à projeter, module par module (le formateur
  l'exécute en live, les participants observent, puis reproduisent).
- `Cahier_Exercices_Participants_CBC.ipynb` : les participants travaillent dessus en
  parallèle de chaque module (temps indiqué "→" dans le tableau, imbriqué dans le
  créneau du module).
- `Cahier_Corrige_Formateur_CBC.ipynb` : projeté UNIQUEMENT après que les participants
  ont cherché — jamais avant, pour ne pas donner la réponse trop tôt.
- `Mises_En_Situation_CBC.ipynb` : banque de 12 scénarios métier, **pas tous à montrer
  en démo** — en piocher 3 ou 4 au fil de la journée pour illustrer un module (ex.
  Situation 4 "le piège de MONTANT CONTRAT" juste après le Module 5.2), et laisser les
  autres en lecture libre pour les participants plus rapides ou en complément à la fin.
- `Annexe_Syntaxe_Interne_CBC.ipynb` : référence passive (📎), à montrer brièvement à
  chaque module concerné (1 à 5) pour que les participants reconnaissent la syntaxe
  PySpark/Oktopuss qu'ils verront en production — jamais exécutée en formation.

**Notes formateur** :
- Le Module 0 est la fondation de toute la journée pour un vrai débutant : ne pas le
  sacrifier, même si le planning déborde un peu — mieux vaut raccourcir le Module 4
  ou l'Exercice 13 (pivot_table, moins indispensable pour l'Exercice Final).
- Si le groupe a déjà un peu pratiqué Python ailleurs : le Module 0 peut être parcouru
  en 20-25 minutes au lieu de 45 (démontré oralement, exercices 1 et 2 laissés en
  autonomie), pour donner plus de temps au Module 5.
- Ne jamais sacrifier les Exercices 9-10-11-12 (Module 5) : c'est le cœur technique
  de la journée (jointures, dates, groupby).
- Les scénarios 1, 4 et 9 des Mises en situation sont les plus simples : à réserver en
  priorité pour une démo si besoin d'un exemple "facile" avant un module dense.
- L'Annexe (syntaxe interne CBC) n'est volontairement PAS exécutable : insister dès le
  début sur le fait que c'est une référence de lecture, pas du code à faire tourner en
  salle (pas d'accès cluster en formation).
