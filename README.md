# SYSCOHADA-PARSER
C'est un projet de recherche sur la BRVM (Bourse Régionale des Valeurs Mobillières). Ce projet a pour but de rendre les fichiers du marché financiers déposer en pdf exploitable pour les investisseurs et produire un article. le modèle va chercher les informations exploitable dans un document financier pour faciliter la tâche aux investisseurs.
# Analyse Sémantique et Extraction d'Indicateurs Financiers — Rapports BRVM

Ce projet analyse des rapports financiers, rapports de commissaires aux comptes et rapports d'activité issus de la **BRVM** (Bourse Régionale des Valeurs Mobilières, zone **SYSCOHADA**) à partir de documents PDF. Il combine :

1. **L'extraction de texte PDF (`pypdf` / `pdfplumber`) avec repli OCR (`Tesseract`)** pour traiter aussi bien les PDF numériques que les pages scannées[cite: 4].
2. **Des embeddings Transformer (`camembert-base`)** par fenêtres glissantes (*chunks*) et *mean pooling* pour le calcul de similarité cosinus et le *clustering* sémantique, comparés à **TF-IDF + SVD**[cite: 4].
3. **L'extraction d'indicateurs investisseurs** (chiffre d'affaires, résultat net, capitaux propres, dettes financières, dividendes, audit, risques) avec estimation de ratios simples, lignes sources et export CSV[cite: 4].
4. **Une interface web interactive (`Gradio`)** permettant de déposer un ou plusieurs PDF, consulter la synthèse et les fiches détaillées, et télécharger les résultats en CSV[cite: 4].

---

## Structure du notebook (`notebookbrvm.ipynb`)

* **Cellule 1 — Vérification / téléchargement de l'archive** : vérifie la présence de `/kaggle/working/resultats_brvm_kaggle.zip` et affiche un lien de téléchargement (`FileLink`)[cite: 4].
* **Cellule 2 — Création d'une archive ZIP** : regroupe les fichiers de résultats (`.csv`, `.npy`, `.joblib`, `.json`, `.xlsx`, `.txt`, `.md`) présents dans `/kaggle/working` vers `resultats_brvm_kaggle.zip`[cite: 4].
* **Cellule 3 — Extraction PDF + OCR vers CSV** : parcourt les PDF de `/kaggle/input`, extrait le texte page par page avec `pypdf` (ou `Tesseract` en français si peu de caractères sont détectés) et sauvegarde `brvm_rapports_textes.csv`[cite: 4].
* **Cellule 4 — Embeddings Transformer vs TF-IDF + SVD** : charge `df_docs` (en mémoire ou depuis `brvm_rapports_textes.csv`), calcule les embeddings `camembert-base` (`max_length=256`, `stride=64`, `max_chunks=16`) normalisés en L2, applique `KMeans` (`n_clusters=3`), calcule les scores de silhouette et la similarité cosinus, puis sauvegarde les résultats[cite: 4].
* **Cellule 5 — Extraction d'indicateurs investisseurs & ratios** : repère les montants à proximité des mots-clés financiers, calcule des estimations de marge nette et d'endettement/capitaux propres, extrait des contextes et exporte `brvm_details_investisseurs.csv` et `brvm_evaluation_details.csv`[cite: 4].
* **Cellule 6 — Interface utilisateur Gradio** : lance une application web autonome basée sur `pdfplumber`, `pytesseract` et `gradio` pour analyser des PDF à la volée, afficher les fiches et exporter `brvm_analyse_interface.csv`[cite: 4].

---

## Prérequis et environnement

* **Python** : 3.13+ (exécuté sous Python 3.13.18 dans un environnement Kaggle)[cite: 4]
* **Dépendances Python** : voir `requirements.txt` (`numpy`, `pandas`, `torch`, `transformers`, `scikit-learn`, `pypdf`, `pdfplumber`, `pdf2image`, `pytesseract`, `gradio`)[cite: 3, 4].
* **Dépendances système (pour l'OCR)** : `tesseract-ocr` (avec le pack de langue français `tesseract-ocr-fra`) et `poppler` (requis par `pdf2image` pour convertir les pages PDF en images)[cite: 4].

---

## Fichiers produits

Selon les cellules exécutées, le notebook génère dans `/kaggle/working` (ou un dossier temporaire pour l'export Gradio)[cite: 4] :

* `brvm_rapports_textes.csv` — textes extraits, nombre de pages et méthode (`pypdf`, `ocr_tesseract`, `mixte_pypdf+ocr(...)`)[cite: 4]
* `embeddings_transformer_brvm.npy` — matrice d'embeddings Transformer (dimension 768 par document valide)[cite: 4]
* `clusters_transformer_brvm.csv` — clusters attribués par `KMeans` sur les embeddings Transformer[cite: 4]
* `evaluation_transformer_vs_tfidf.csv` — comparaison des dimensions et scores de silhouette (`Transformer` vs `TF-IDF + SVD`)[cite: 4]
* `brvm_details_investisseurs.csv` — montants détectés, ratios estimés, lignes sources et extraits[cite: 4]
* `brvm_evaluation_details.csv` — nombre de caractères utiles, couverture des champs (`x/6`, `%`) et statut de lecture[cite: 4]
* `brvm_analyse_interface.csv` — export CSV généré depuis l'interface Gradio[cite: 4]
* `resultats_brvm_kaggle.zip` — archive regroupant les sorties générées[cite: 4]

---

## Limites et points d'attention

* **Ordre d'exécution des cellules** : la cellule 1 vérifie l'archive ZIP avant sa création par la cellule 2, et les cellules 4 et 5 attendent `brvm_rapports_textes.csv` produit par la cellule 3[cite: 4].
* **Configuration OCR (`Tesseract`)** : si le pack `fra` n'est pas installé ou si `TESSDATA_PREFIX` n'est pas configuré, l'OCR peut échouer sur les pages scannées et laisser des documents à `0` caractère utile (`INCOMPLET / SCAN À VÉRIFIER`)[cite: 4].
* **Heuristiques numériques et ratios** : l'extraction automatique par motifs/lignes peut capter des chiffres de tableaux ou d'exercices comparatifs ; les montants et ratios estimés doivent être vérifiés avec la ligne source indiquée[cite: 4].
* **Chemins Kaggle** : `/kaggle/input` et `/kaggle/working` sont utilisés par défaut ; adaptez ces chemins pour une exécution locale[cite: 4].

---

## Auteur

**Yeo Soumahila**
