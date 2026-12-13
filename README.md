# Formation Python CBC — dossier final

Dossier organisé regroupant les 3 parcours de formation + le matériel de support,
tous bâtis sur le même dataset réel CBC Banque (`DATASET/`). C'est la version à
distribuer / versionner ; les dossiers de travail d'origine (à la racine du
projet, hors de ce dossier) restent intacts en cas de besoin.

## Structure

```
Formation_Python_CBC_Final/
├── DATASET/                          ← dataset partagé (Clients, Contrats, Produits,
│                                        Distribution, Graydon, Codes_NACE,
│                                        Codes_postaux, Segmentation)
├── 01_Parcours_Debutants_CBC/        ← formation 1 jour, zéro prérequis Python
│   ├── Cours_Formateur_Python_CBC.ipynb
│   ├── Cahier_Exercices_Participants_CBC.ipynb
│   ├── Cahier_Corrige_Formateur_CBC.ipynb       (ignoré par git)
│   ├── Mises_En_Situation_CBC.ipynb
│   ├── Annexe_Syntaxe_Interne_CBC.ipynb
│   ├── Lexique_Commandes_CBC.ipynb
│   └── Deroule_Pedagogique_Journee.md
│
├── 02_Parcours_Intermediaire/        ← formation 2 jours, 7 modules (Pandas → PySpark
│   │                                    → CBC interne → optimisation → reporting)
│   ├── DATASET/                      ← copie dédiée (modules 2 niveaux de profondeur)
│   ├── 01_Fondamentaux_Python/  … 07_Reporting_Echantillonnage_Copilot/
│   │     ├── Cours_Formateur_0N_*.ipynb
│   │     ├── Cahier_Exercices_Participants_0N.ipynb
│   │     └── Cahier_Corrige_Formateur_0N.ipynb       (ignoré par git)
│   └── audit_comments.txt            ← audit qualité (densité de commentaires)
│
├── 03_Mini_Module_Debutant_Pandas/   ← mise à niveau Pandas autonome (à envoyer en
│   │                                    amont aux profils sans expérience Pandas)
│   ├── Cahier_Exercices_Participants_Audit_CBC.ipynb
│   └── Cahier_Corrige_Formateur_Audit_CBC.ipynb      (ignoré par git)
│
├── 04_Support_Spark_et_FAQ/          ← matériel transverse, à piocher pendant le
│   │                                    Parcours Intermédiaire (Modules 4-5)
│   ├── Spark_explique_simplement_en_schemas.ipynb
│   ├── Notebook_CBC_commente_Orsys.ipynb
│   └── Python_Intermediaire_Reponses_Questions_Orsys.ipynb  (ignoré par git)
│
├── Deroule_Pedagogique_Formation.md  ← planning horaire actualisé, les 3 parcours,
│                                        avec points de contrôle Quiz Wooclap
├── .gitignore
└── README.md                         ← ce fichier
```

## Le dataset — ne pas casser les chemins relatifs

Chaque notebook lit le CSV via un chemin **relatif** du type `pd.read_csv("../DATASET/Clients.csv", sep=";", encoding="cp1252")`.
Deux copies identiques du dataset existent **volontairement**, pour que chaque
notebook retrouve `../DATASET/` sans modification de code :

| Notebooks dans... | `../DATASET/` pointe vers |
|---|---|
| `01_Parcours_Debutants_CBC/*.ipynb` | `DATASET/` (racine de ce dossier) |
| `03_Mini_Module_Debutant_Pandas/*.ipynb` | `DATASET/` (racine de ce dossier) |
| `02_Parcours_Intermediaire/0N_*/*.ipynb` | `02_Parcours_Intermediaire/DATASET/` |

**Ne jamais déplacer un sous-dossier de notebook sans déplacer son `DATASET/` au
même niveau relatif** — sinon `FileNotFoundError` à la première cellule.
`04_Support_Spark_et_FAQ/` n'a besoin d'aucune des deux copies : ses notebooks
utilisent des données fictives autonomes (ex. `objectifs_2026_01.csv`).

## Ce qui est volontairement ignoré par git (`.gitignore`)

- Tous les `Cahier_Corrige_Formateur*.ipynb` (les 3 parcours) — les solutions ne
  doivent pas être accessibles publiquement si ce dépôt est partagé.
- `Python_Intermediaire_Reponses_Questions_Orsys.ipynb` — banque de réponses
  formateur aux questions déjà posées, usage interne uniquement.
- Tous les `*.EXECUTED.ipynb` — notebooks déjà exécutés dont les cellules de
  sortie révèlent les résultats attendus (donc indirectement les réponses).

Ces fichiers restent présents **en local**, sur le poste du formateur — `git`
les ignore seulement au moment du commit/push. Pour les distribuer au besoin
(ex. à un co-formateur), les partager hors git (email, clé, dossier partagé).

## Par où commencer

1. Lire `Deroule_Pedagogique_Formation.md` — c'est le planning de référence,
   actualisé en fonction de ce qui est réellement dans ce dossier.
2. Choisir le parcours adapté au public : `01_` (vrais débutants, 1 jour) ou
   `02_` (public avec un peu d'expérience Python, 2 jours).
3. Envoyer `03_Mini_Module_Debutant_Pandas/` en amont si le public du Parcours
   Intermédiaire n'a jamais touché Pandas.
4. Piocher dans `04_Support_Spark_et_FAQ/` pendant les modules PySpark/CBC.
