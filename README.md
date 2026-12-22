# Quand l'explication devient une défense

**Détection d'intrusion fédérée, explicable et robuste aux attaques adversariales dans les réseaux 5G, avec une ouverture vers la 6G**

Projet de recherche, Master 2 IMDS, année 2026–2027
Auteures : Thilelli Hamdouni, Marieme Mbengue, Yasmine Mejrissi
Encadrant : Pascal Lorenz

Ce dépôt contient le notebook Google Colab avec tout le code et les résultats affichés, les fichiers de résultats bruts et le rapport (français et anglais).

---

## L'idée en bref

Un IDS (système de détection d'intrusion) fondé sur l'IA est entraîné par **apprentissage fédéré** entre 10 sites MEC : chaque site garde son trafic et n'envoie que son modèle au serveur. Le problème, c'est qu'un site malveillant peut **empoisonner** le modèle commun.

Notre défense utilise les **explications SHAP** :

- **Côté serveur** : le serveur calcule la signature SHAP de chaque modèle reçu et exclut les clients dont la signature s'éloigne de celle des autres. Un **score hybride** ajoute la direction de la mise à jour.
- **Côté client (MEC)** : pour chaque flux classé « bénin », on calcule sa signature SHAP. Si elle ne ressemble pas à celle du vrai trafic bénin, on lève une alerte. Cela permet de repérer les **attaques d'évasion**.

Nous testons aussi un **attaquant furtif** qui connaît la défense et essaie d'imiter les explications des clients honnêtes.

## Contenu du dépôt

| Fichier | Contenu |
| --- | --- |
| `IDS_federe_explicable_5G.ipynb` | Notebook Colab complet : code et résultats affichés sous chaque cellule |
| `resultats_serveur.csv` | 190 simulations côté serveur (19 configurations × 10 graines : sans attaque, puis 10, 20 et 30 % de clients malveillants) |
| `resultats_furtif.csv` | 80 simulations avec attaquant furtif (4 valeurs de λ × 2 méthodes × 10 graines) |
| `resultats_client.csv` | 50 expériences côté client (5 configurations × 10 graines) |
| `Rapport_IDS_federe_5G.pdf` | Rapport en français |
| `Report_IDS_federated_5G_EN.pdf` | Rapport en anglais |
| `*.tex` | Sources LaTeX des deux rapports |

Au total, le projet compte **320 exécutions** (190 + 80 + 50), toutes enregistrées dans ces trois fichiers.

## Étapes du notebook

1. **Chargement des données** : montage de Google Drive et lecture de `Combined_1.csv` (5G-NIDD).
2. **Nettoyage** : retrait des colonnes Seq et Offset (fuite de données) et des 632 391 enregistrements contradictoires.
3. **Préparation** : au plus 25 000 flux par classe, encodage, log(1 + x), découpage 70/30, jeu de référence du serveur (1 %), sélection de 10 caractéristiques.
4. **Modèle et apprentissage fédéré** : MLP 10-64-32-9, répartition de Dirichlet (β = 0,5) entre 10 clients, FedAvg sur 20 tours.
5. **Défenses** : FedAvg, médiane, Krum, FLTrust, filtrage SHAP et score hybride.
6. **SHAP exact** : valeurs de Shapley exactes (1 024 coalitions), avec une vérification de leur exactitude.
7. **Expériences côté serveur** : 10 graines, attaque par inversion d'étiquettes avec 10, 20 et 30 % de clients malveillants.
8. **Attaquant furtif** : camouflage des attributions, λ ∈ {0,03 ; 0,1 ; 0,3 ; 1}, 10 graines, 30 % de clients malveillants.
9. **Volet client** : attaque d'évasion PGD et détecteur kNN sur les signatures SHAP, comparé à un détecteur sur les caractéristiques brutes.
10. **Analyses complémentaires** : fuite de données (forêt aléatoire avec et sans Seq/Offset) et signatures SHAP des clients honnêtes et malveillants.

## Principaux résultats

### Côté serveur : 30 % de clients malveillants, 10 graines

| Méthode | F1 macro (%) | Attaques non détectées (%) | Malveillants exclus (%) | Honnêtes exclus (%) |
| --- | --- | --- | --- | --- |
| FedAvg sans attaque (référence) | 96,50 ± 0,38 | 0,44 ± 0,16 | – | – |
| FedAvg | 92,81 ± 2,23 | 6,62 ± 3,95 | – | – |
| Médiane | 95,24 ± 1,45 | 2,17 ± 1,69 | – | – |
| Krum | 73,09 ± 20,05 | 13,73 ± 22,23 | – | – |
| FLTrust | 86,86 ± 1,43 | 0,09 ± 0,12 | – | – |
| SHAP seul | 94,94 ± 1,47 | 0,92 ± 1,11 | 59,83 ± 16,45 | 7,50 ± 7,39 |
| **Score hybride** | **95,27 ± 1,34** | **0,78 ± 0,81** | **78,33 ± 16,65** | **1,21 ± 1,43** |

Valeurs : moyenne ± demi-largeur de l'intervalle de confiance à 95 %.

### Effet de la proportion d'attaquants : 10 graines

| Méthode | Part d'attaquants | F1 macro (%) | Attaques non détectées (%) | Malveillants exclus (%) | Honnêtes exclus (%) |
| --- | --- | --- | --- | --- | --- |
| FedAvg | 10 % | 96,42 ± 0,27 | 0,85 ± 0,24 | – | – |
| FedAvg | 20 % | 94,00 ± 3,43 | 2,81 ± 3,33 | – | – |
| Médiane | 10 % | 96,40 ± 0,31 | 0,53 ± 0,12 | – | – |
| Médiane | 20 % | 96,58 ± 0,14 | 0,65 ± 0,12 | – | – |
| Krum | 10 % | 94,43 ± 2,37 | 0,53 ± 0,37 | – | – |
| Krum | 20 % | 93,55 ± 2,92 | 0,55 ± 0,39 | – | – |
| FLTrust | 10 % | 86,20 ± 1,38 | 0,12 ± 0,18 | – | – |
| FLTrust | 20 % | 87,82 ± 2,02 | 0,03 ± 0,02 | – | – |
| SHAP seul | 10 % | 96,33 ± 0,47 | 0,45 ± 0,16 | 90,00 ± 3,37 | 5,00 ± 2,89 |
| SHAP seul | 20 % | 95,03 ± 3,01 | 0,39 ± 0,19 | 86,50 ± 2,94 | 3,44 ± 1,80 |
| Score hybride | 10 % | 96,44 ± 0,44 | 0,45 ± 0,16 | 97,00 ± 1,85 | 2,28 ± 1,72 |
| Score hybride | 20 % | 95,16 ± 2,95 | 0,44 ± 0,16 | 96,50 ± 1,73 | 1,06 ± 0,92 |

Jusqu'à 20 % d'attaquants, les filtres SHAP restent au niveau de la référence sans attaque. Krum ne s'effondre qu'à 30 %.

### Attaquant furtif : 30 % de clients malveillants, 10 graines

| λ | Malveillants exclus, SHAP (%) | Malveillants exclus, hybride (%) | Non détectées, SHAP (%) | Non détectées, hybride (%) |
| --- | --- | --- | --- | --- |
| 0 (naïf) | 59,83 | 78,33 | 0,92 | 0,78 |
| 0,03 | 57,50 | 76,00 | 0,89 | 0,50 |
| 0,1 | 55,17 | 69,50 | 1,18 | 1,43 |
| 0,3 | 27,67 | 46,34 | 0,96 | 0,74 |
| 1 | 10,17 | 24,00 | 0,45 | 0,52 |

Le camouflage trompe les filtres, mais l'attaque perd alors presque tout son effet. L'attaquant doit choisir entre être discret et être nuisible.

### Côté client : attaque d'évasion, 10 graines

| Configuration | Évasion (%) | Détection SHAP (%) | Détection brute (%) |
| --- | --- | --- | --- |
| ε = 0,5 | 52,86 ± 14,54 | 99,03 ± 2,20 | 90,95 ± 8,94 |
| ε = 1 | 80,96 ± 5,72 | 100,00 ± 0,00 | 98,67 ± 3,01 |
| ε = 2 | 97,33 ± 2,27 | 99,40 ± 1,01 | 100,00 ± 0,00 |
| ε = 1, adaptatif λ = 1 | 79,98 ± 6,10 | 99,72 ± 0,63 | 96,92 ± 2,95 |
| ε = 1, adaptatif λ = 10 | 2,98 ± 2,27 | 88,62 ± 17,01 | 72,00 ± 22,73 |

Les fausses alertes sont d'environ 5 % pour les deux détecteurs.

### Fuite de données dans 5G-NIDD

Une forêt aléatoire atteint **99,84 %** d'exactitude avec les colonnes Seq et Offset, mais **90,52 %** sans elles : ces colonnes révèlent le moment de la capture, pas le comportement du trafic.

## Relancer le code

1. Télécharger le jeu de données **5G-NIDD** (fichier `Combined.csv`) depuis sa page officielle sur IEEE DataPort (<http://ieee-dataport.org/10203>, DOI 10.21227/xtep-hv36) ou sur Fairdata (<https://etsin.fairdata.fi/dataset/9d13ef28-2ca7-44b0-9950-225359afac65>). Le fichier n'est pas inclus dans ce dépôt : il est trop volumineux et appartient à ses auteurs.
2. Le déposer dans votre Google Drive. Ne l'ouvrez pas et ne l'enregistrez pas avec Excel : Excel tronque le fichier au-delà de 1 048 576 lignes.
3. Ouvrir `IDS_federe_explicable_5G.ipynb` dans Google Colab et adapter le chemin du fichier dans la première cellule.
4. Exécuter les cellules dans l'ordre, de haut en bas. Les résultats sont enregistrés au fur et à mesure dans des fichiers CSV sur le Drive. Si la session est coupée, relancer la cellule reprend là où elle s'était arrêtée.

Si les trois fichiers CSV de ce dépôt sont placés dans le même dossier que le notebook, celui-ci reprend à partir d'eux : comme les 320 exécutions y sont déjà, il n'en refait aucune et affiche directement les tableaux et les figures. Pour tout recalculer, lancer le notebook sans ces fichiers.

Temps indicatifs sur Colab (processeur seul) : environ 1 h 45 pour les 190 simulations côté serveur, 2 heures pour l'attaquant furtif et 7 minutes pour le volet client, soit environ quatre heures au total.

## Référence du jeu de données

- S. Samarakoon et al., « 5G-NIDD: A Comprehensive Network Intrusion Detection Dataset Generated over 5G Wireless Network », arXiv:2212.01298, 2022.
- Y. Siriwardhana et al., « Descriptor: 5G Wireless Network Intrusion Detection Dataset (5G-NIDD) », IEEE Data Descriptions, 2025.
