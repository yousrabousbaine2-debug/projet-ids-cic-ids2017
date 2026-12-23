# projet-ids-cic-ids2017 — Système de détection d'intrusions (IDS) sur CIC-IDS2017

Module : Machine Learning pour la sécurité des réseaux  
Sujet 1 : IDS multi-classes (trafic normal et plusieurs familles d'attaques)

Analyse et classification du trafic réseau (`BENIGN`, `XSS`, `Sql Injection`, etc.) avec gestion du déséquilibre, sélection de variables, comparaison de modèles avec validation croisée et évaluation orientée sécurité.

# Source des données
- Dataset : CIC-IDS2017 (échantillon)
- Plateforme : Hugging Face (`c01dsnap/cic-ids-2017`)
- Fichier source utilisé : `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`

# Contenu du dépôt
- `PROJET.ipynb` : notebook complet (exploration, prétraitement, sélection de variables, entraînement et évaluation).
- Rapport complet (sections 1 à 8).
- `confusion_matrix_rf.png` : matrice de confusion.
- `clean_sample.csv` : échantillon nettoyé.
- `class_distribution_audit.csv` : audit de la distribution des classes.
- `top25_features.csv` : sélection des 25 variables principales.
- `feature_selection_impact.csv` : impact de la sélection de variables.
- `models_comparison.csv` : comparaison des modèles évalués.

# Résumé des indicateurs clés
- Modèle mis en avant : `HistGradientBoosting`
- Temps d'inférence / exécution : `181.24 ms`
- FPR : `0.0182`
- PR-AUC : `0.7898`

# Auteurs
- Bousbaine Yousra (Université Abderrahmane Mira de Béjaïa — Master 1 ASR)
- Branis Dellouche (Université Abderrahmane Mira de Béjaïa — Master 1 ASR)

# Références
- Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization (CIC-IDS2017).
- Hugging Face Dataset : `c01dsnap/cic-ids-2017` (`Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`).
- Documentation scikit-learn (`HistGradientBoostingClassifier`, validation croisée, métriques de classification).
