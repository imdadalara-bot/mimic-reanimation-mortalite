<p align="center">
  <img src="images/00_banniere.png" alt="Mortalité et durée de séjour en réanimation" width="100%">
</p>

# Mortalité et durée de séjour en réanimation (USI)

Analyse statistique et modèles prédictifs sur une base clinique de soins intensifs au format **MIMIC-III**. On y cherche ce qui explique, et ce qui permet de prédire, le décès d'un patient et la durée de son séjour en unité de soins intensifs.

> Projet du module SIE-C1-Data 1 à SCITI (Seme City Institute of Technology and Innovation), Bachelor en Digitalisation et Science des Données, année 2025-2026.
> **Auteurs :** Souraka HAMIDA & Imdad ALARA

📄 **[Lire le rapport complet (PDF, 20 pages)](rapport/Rapport_Mortalite_DDS_USI.pdf)**

---

## Problématique

> *Quels sont les déterminants démographiques, cliniques et biologiques de la mortalité et de la durée de séjour en USI, et dans quelle mesure permettent-ils une prédiction fiable de l'évolution clinique ?*

| Objectif | Contenu |
|---|---|
| **Descriptif** | Caractériser la cohorte aux trois niveaux d'analyse |
| **Analytique** | Mesurer les liens entre les prédicteurs et les résultats (décès, durée de séjour) |
| **Prédictif** | Comparer la capacité de plusieurs modèles à prédire le décès |

## Données et méthode

La base `Clinic.sql` reprend la structure de MIMIC-III, sur **trois niveaux imbriqués**. Il faut les distinguer pour ne pas compter deux fois le même patient :

| Niveau | Identifiant | Effectif |
|---|---|---|
| Patient | `subject_id` | 100 |
| Hospitalisation | `hadm_id` | 129 |
| Séjour en USI | `icustay_id` | **136** (niveau principal d'analyse) |

Le pipeline suivi :
1. **Extraction SQL** : jointures `icustays`, `patients` et `admissions`, puis calcul de l'âge et des durées de séjour
2. **Contrôle qualité** : unicité des identifiants, doublons, cohérence entre le flag de décès et la date de décès
3. **Valeurs manquantes** : imputation par la médiane, avec une variable indicatrice pour le lactate et les constantes vitales (jusqu'à 59 % de manquants)
4. **Analyse exploratoire et bivariée** : tests de Mann-Whitney, chi², corrélations de Spearman
5. **Modélisation** : régression logistique (décès), régression linéaire sur log(durée de séjour), courbes de survie de Kaplan-Meier
6. **Machine learning** : régression logistique, Random Forest et XGBoost, sur un découpage 70/30 stratifié avec validation croisée en 5 plis

> Les données patients ne sont pas incluses dans ce dépôt : leur usage est soumis à une licence d'accès. Seuls les résultats agrégés sont présentés.

## Résultats clés

### Profil de la cohorte
- Patients âgés : **69,6 ans** en moyenne, et 66 % ont 66 ans ou plus
- **92,6 %** des admissions se font en urgence
- **Mortalité hospitalière de 33,8 %** et mortalité en USI de 21,3 %
- Durée médiane de séjour en USI : **2,1 jours**
- Diagnostics les plus fréquents : **sepsis** et **pneumonie**

<img src="images/03_top_diagnostics.png" alt="Top 10 des diagnostics d'admission" width="80%">

### L'âge, un gradient de mortalité net
La mortalité passe de **16 %** chez les 41-65 ans à **50 %** après 80 ans (chi², p = 0,008).

<img src="images/01_mortalite_age.png" alt="Mortalité hospitalière par groupe d'âge" width="80%">

### Biomarqueurs et constantes vitales
La **saturation en oxygène (SpO2)** est nettement plus basse chez les patients décédés (Mann-Whitney, p = 0,006). C'est la seule variable qui reste significative dans le modèle logistique multivarié (OR = 0,52 par point de SpO2, p = 0,036).

<img src="images/02_biomarqueurs.png" alt="Biomarqueurs selon le statut vital" width="100%">

<p>
  <img src="images/05_forest_plot.png" alt="Forest plot des odds ratios" width="49%">
  <img src="images/04_correlations_spearman.png" alt="Matrice de corrélation de Spearman" width="49%">
</p>

### Survie selon l'âge (Kaplan-Meier)

<img src="images/06_kaplan_meier.png" alt="Courbes de Kaplan-Meier par groupe d'âge" width="80%">

### Comparaison des modèles prédictifs
Sur ce petit échantillon, les **méthodes d'ensemble font nettement mieux** que la régression logistique, qui souffre de séparation quasi parfaite.

| Modèle | AUC-ROC (test) | Accuracy | Sensibilité | Spécificité |
|---|---|---|---|---|
| Régression logistique | 0,441 | 63,6 % | 0 % | 87,5 % |
| Random Forest | 0,740 | ~72 % | ~55 % | ~82 % |
| **XGBoost** | **0,849** | ~78 % | ~65 % | ~85 % |

<img src="images/07_comparaison_modeles.png" alt="Comparaison des AUC des trois modèles" width="80%">

## Limites
- **Petit échantillon** (136 séjours, 46 décès) : la puissance statistique est insuffisante pour un modèle multivarié stable, et le jeu de test ne compte que 22 séjours
- **Patients avec plusieurs séjours** (19 %) : la corrélation intra-patient n'est pas modélisée (piste : un modèle mixte avec `subject_id` en effet aléatoire)
- **Biomarqueurs moyennés** sur le séjour, ce qui masque leur évolution dans le temps
- **Pas de score de gravité** (SOFA, APACHE II)

Pistes d'amélioration : élargir la cohorte, utiliser une régression pénalisée (Firth, Ridge), intégrer des scores de gravité et valider les modèles sur des données externes.

## Autres figures

<details>
<summary>Afficher les distributions, la transformation logarithmique et la courbe ROC</summary>

<img src="images/08_distributions.png" alt="Distributions des variables principales" width="100%">
<img src="images/09_log_transformation.png" alt="Transformation logarithmique de la durée de séjour" width="100%">
<img src="images/10_courbe_roc.png" alt="Courbe ROC du modèle logistique" width="60%">

</details>

## Structure du dépôt

```
mimic-reanimation-mortalite/
├── rapport/
│   └── Rapport_Mortalite_DDS_USI.pdf   # rapport statistique complet
└── images/                             # figures du rapport (générées sous R)
```

## Outils et compétences

`R 4.5` · `SQL` · `Biostatistique` · `Régression logistique et linéaire` · `Analyse de survie (Kaplan-Meier)` · `Random Forest` · `XGBoost` · `Validation croisée` · `Gestion des données manquantes`

---

**Contact :** Imdad ALARA · [LinkedIn](https://www.linkedin.com/in/imdad-alara-530a97380) · imdadalara@gmail.com
