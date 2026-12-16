# SYSCOHADA-PARSER
C'est un projet de recherche sur la BRVM (Bourse Régionale des Valeurs Mobillières). Ce projet a pour but de rendre les fichiers du marché financiers déposer en pdf exploitable pour les investisseurs et produire un article. le modèle va chercher les informations exploitable dans un document financier pour faciliter la tâche aux investisseurs.
# Analyse Sémantique et Extraction d'Indicateurs Financiers — Rapports BRVM

Ce projet analyse des rapports financiers et documents d'audit issus de la **BRVM** (Bourse Régionale des Valeurs Mobilières, zone **SYSCOHADA**) à partir de textes extraits de PDF (natifs ou OCR). Il combine :
1. **Des embeddings Transformer (`camembert-base`)** par fenêtres glissantes (`chunks`) et *mean pooling* pour le calcul de similarité cosinus et le *clustering* sémantique, comparés à une approche **TF-IDF + SVD**.
2. **Une extraction basée sur des expressions régulières (`regex`)** pour repérer des indicateurs investisseurs (chiffre d'affaires, résultat net, capitaux propres, dettes, dividendes, audit, risques) et estimer des ratios simples.

---

## Structure du notebook

* **Section 1 — Installation & chargement Transformer** : vérifie `torch` et `transformers`, charge `df_docs` depuis la mémoire ou `/kaggle/working/brvm_rapports_textes.csv`, sélectionne `cuda` ou `cpu` et charge `camembert-base` (avec repli sur `distilbert-base-multilingual-cased`).
* **Section 2 — Embeddings par fenêtres + *mean pooling*** : découpe chaque texte en segments (`max_length=256`, `stride=64`, `max_chunks=16`), calcule la moyenne des représentations cachées normalisées en L2, puis agrège au niveau document.
* **Section 3 — Clustering & évaluation (`Transformer` vs `TF-IDF + SVD`)** : applique `KMeans` (`n_clusters=3`), évalue avec le **score de silhouette**, calcule la matrice de similarité cosinus et sauvegarde les résultats.
* **Section 4 — Extraction d'informations investisseur** : recherche les montants proches des mots-clés financiers, calcule une estimation de marge nette et d'endettement/capitaux propres, extrait des contextes (dividendes, audit, risques) et mesure la couverture sur 6 champs.

---

## Prérequis et environnement

* **Python** : 3.13+ (testé sous Python 3.13.18 dans un environnement Kaggle)
* **Dépendances principales** :
  * `numpy`, `pandas`
  * `torch`, `transformers`
  * `scikit-learn`
* **Entrée attendue** : un fichier `brvm_rapports_textes.csv` (dans `/kaggle/working` ou adapté selon votre chemin local) contenant au minimum les colonnes `texte`, `source_file`, `nb_pages` et `methode_extraction`.

---

## Fichiers générés

Lors de l'exécution, le script sauvegarde dans `working_dir` :

* `embeddings_transformer_brvm.npy` — matrice d'embeddings `(8, 768)`
* `clusters_transformer_brvm.csv` — affectation de cluster par document (`cluster_transformer`)
* `evaluation_transformer_vs_tfidf.csv` — comparaison des dimensions et scores de silhouette
* `brvm_details_investisseurs.csv` — montants détectés, ratios estimés et extraits textuels
* `brvm_evaluation_details.csv` — couverture des champs investisseur (`x/6`, `%`) et statut de lecture

---

## Aperçu des résultats obtenus

### 1. Clustering : Transformer vs TF-IDF + SVD (8 documents, 3 clusters)

| Approche | Dimension | Nb clusters | Score de silhouette |
| :--- | :---: | :---: | :---: |
| Transformer (`camembert-base`) | 768 | 3 | 0.4687 |
| TF-IDF + SVD (4 comp.) | 4 | 3 | 0.6162 |

### 2. Couverture de l'extraction investisseur

* **Couverture moyenne** : **52.1 %** sur l'ensemble des 8 documents analysés.
* Les états financiers structurés (`bernabe_ci`, `cie_ci`) atteignent **100.0 %** (`6/6`), tandis que les rapports d'activité, d'examen limité ou issus d'OCR présentent une couverture plus faible (`16.7 %` à `66.7 %`).

---

## Limites et pistes d'amélioration

* **Limitation des fenêtres (`max_chunks=16`)** : seuls les premiers segments de tokens sont encodés, ce qui peut omettre des tableaux ou notes situés plus loin dans les rapports longs.
* **Bruit des expressions régulières et de l'OCR** : la détection numérique à proximité de motifs textuels peut capturer des totaux intermédiaires, des lignes de flux ou des chiffres mal reconnus par OCR, faussant parfois les ratios estimés.
* **Portabilité des chemins** : le chemin `/kaggle/working` est codé en dur dans le script et peut être paramétré via une variable d'environnement ou `argparse` pour une exécution locale.

---

## Auteur

**Yeo Soumahila**
