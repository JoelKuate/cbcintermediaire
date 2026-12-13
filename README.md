# Formation Python Intermédiaire CBC — parcours 1 jour

Un seul chemin, 6 chapitres choisis par similarité de contenu parmi tous les
notebooks du projet, pour tenir une journée 9h00–16h00. Les doublons entre
dossiers ont été écartés (liste complète dans `Deroule_Pedagogique_1_Jour.md`).

## Structure

```
Formation_Python_1_Jour_CBC/
├── DATASET/                                  ← dataset CBC partagé par tous les chapitres
├── 01_Pandas_Preparation_Analyse/            ← Cours + Exercices + Corrigé (ignoré)
├── 02_Imports_Fichiers_Dates/                ← idem
├── 03_PySpark_DataFrames/
│   ├── Spark_explique_simplement_en_schemas.ipynb   ← vulgarisation visuelle (ouverture)
│   ├── Cours_Formateur_04_PySpark_DataFrames.ipynb
│   ├── Cahier_Exercices_Participants_04.ipynb
│   └── Cahier_Corrige_Formateur_04.ipynb      (ignoré)
├── 04_CBC_Oktopuss_LEDAS/
│   ├── Annexe_Syntaxe_Interne_CBC.ipynb       ← référence passive, jamais exécutée
│   ├── Cours_Formateur_05_CBC_Oktopuss_LEDAS.ipynb
│   ├── Cahier_Exercices_Participants_05.ipynb
│   └── Cahier_Corrige_Formateur_05.ipynb      (ignoré)
├── 05_Optimisation_Python_PySpark/           ← Cours + Exercices + Corrigé (ignoré)
├── 06_Reporting_Echantillonnage_Copilot/     ← Cours + Exercices + Corrigé (ignoré)
├── Annexes/
│   ├── Mises_En_Situation_CBC.ipynb          ← banque de scénarios, pas chronométrée
│   ├── Lexique_Commandes_CBC.ipynb           ← glossaire post-formation
│   └── Python_Intermediaire_Reponses_Questions_Orsys.ipynb   (ignoré, FAQ formateur)
├── Deroule_Pedagogique_1_Jour.md             ← planning horaire complet, 1 jour, avec Quiz Wooclap
├── .gitignore
└── README.md
```

## Le dataset — chemins relatifs intacts

Chaque notebook lit le CSV avec `pd.read_csv("../DATASET/Clients.csv", sep=";", encoding="cp1252")`.
Chaque chapitre (`01_` à `06_`) et `Annexes/` est au même niveau que `DATASET/` :
`../DATASET/` pointe donc toujours vers le même dossier, quel que soit le
chapitre ouvert. Vérifié en exécutant la lecture depuis chacun des 7 dossiers.
**Ne jamais déplacer un chapitre seul sans déplacer `DATASET/` au même niveau.**

## Pourquoi ces notebooks précisément (et pas les autres)

Voir la section dédiée dans `Deroule_Pedagogique_1_Jour.md` — en résumé :
chaque chapitre vient de `Cahier_Exercices_Python_Intermediaire/` (la version
auditée des 7 modules), moins le Module 1 (Fondamentaux Python, hors-scope pour
un public intermédiaire). Deux notebooks d'ailleurs dans le projet ont été
ajoutés sans créer de doublon (`Spark_explique_simplement_en_schemas.ipynb`,
`Annexe_Syntaxe_Interne_CBC.ipynb`) ; trois pistes entières ont été écartées
car redondantes (`v2 formation/`, le trio `Formation_CBC_Python` principal,
`Notebook_CBC_commente_Orsys.ipynb`, le mini-module `Cahier_Debutant_Audit_Clientele_CBC/`).

## Ce qui est ignoré par git (`.gitignore`)

Tous les `Cahier_Corrige_Formateur*.ipynb` et la FAQ formateur
(`Python_Intermediaire_Reponses_Questions_Orsys.ipynb`) : présents en local,
jamais commités.
