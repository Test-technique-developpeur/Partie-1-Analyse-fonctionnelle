# Partie 1 – Analyse fonctionnelle
## Application de calcul automatisé pour la broderie

---

## 1. Approche globale

L’objectif de l’application est d’automatiser l’analyse d’une image de broderie afin d’estimer les surfaces à broder, les couleurs nécessaires et la longueur de fil requise.  
L’utilisateur fournit uniquement une image. Toutes les informations techniques sont ensuite calculées automatiquement par le système.

Le traitement complet se décompose en quatre grandes étapes.

![Processus](Processus.png)

---

### Étape 1 – Import de l’image

La première étape consiste uniquement à recevoir le fichier fourni par l’utilisateur.

L’utilisateur upload son image, qui est validée pour vérifier le format (PNG ou JPG) et stockée dans la base de données dans la table IMAGE. À ce stade, aucun traitement sur l’image n’est effectué. Toutes les informations détaillées sur les zones, les couleurs ou les surfaces sont calculées dans les étapes suivantes.

---

### Étape 2 – Analyse des couleurs

Après l’import, l’image est analysée pour identifier les couleurs réellement présentes et utiles pour la broderie. L’algorithme réduit le nombre de couleurs pour éviter la multiplication des zones, extrait les surfaces à broder, et associe chaque couleur détectée à un fil du catalogue disponible. Cette étape simplifie le résultat final et limite le nombre de fils similaires.

---

### Étape 3 – Calcul des surfaces

Chaque couleur détectée est traitée séparément. L’application segmente les zones connexes, calcule la surface en pixels, convertit cette surface en centimètres carrés selon la résolution de l’image, et estime la longueur de fil nécessaire en fonction de la densité de points. Ces calculs permettent de produire toutes les métriques nécessaires pour le devis.

---

### Étape 4 – Restitution

Les résultats sont présentés à l’utilisateur sous forme de tableau récapitulatif par couleur. L’application fournit également une visualisation colorisée des zones détectées, un export PDF du devis et un fichier de configuration pour la machine à broder.

---

## Briques fonctionnelles principales

| Brique | Rôle |
|--------|-------------------------------|
| API Upload | Réception des images |
| Service Analyse | Traitement d’image |
| Service Couleurs | Quantification et mapping |
| Service Calcul | Calculs métriques | 
| Base de données | Stockage des projets et catalogues |
| Frontend | Interface utilisateur |

---

# 2. Modèle de données

## Diagramme entités-relations
![MCD](MCD.PNG)

## 3. Difficultés réelles et solutions proposées

---

### Difficulté 1 : Informations de l’image non connues à l’avance

**Problème :**  
L’utilisateur fournit uniquement une image, mais le système a besoin de connaître des informations essentielles pour le calcul : largeur et hauteur en pixels (`width_px`, `height_px`), résolution (`resolution_dpi`) et surface totale estimée (`total_area_cm2`). Sans ces informations, il est impossible de convertir les pixels en dimensions réelles pour estimer la longueur de fil nécessaire.  

**Solutions proposées :**  
1. Créer automatiquement une table `IMAGE` pour stocker les métadonnées à l’import, puis générer un `EMBROIDERY_PROJECT` automatiquement lorsque l’analyse commence.  
2. Intégrer un module de lecture automatique des propriétés de l’image (dimensions, DPI) au moment de l’upload pour remplir directement les champs nécessaires.

---

### Difficulté 2 : Identification des couleurs de fil

**Problème :**  
Pour regrouper les zones à broder par couleur, le système doit identifier quelles couleurs dans l’image correspondent aux fils disponibles (`THREAD_REFERENCE`). Les images contiennent souvent de nombreuses nuances similaires qui ne correspondent pas à un fil exact.  

**Solutions proposées :**  
1. Appliquer un algorithme de clustering de couleurs (k-means, DBSCAN) pour regrouper les pixels proches et réduire les nuances à une palette représentative, puis associer chaque cluster au fil le plus proche dans le catalogue.  
2. Utiliser un algorithme de correspondance couleur-fil basé sur la distance perceptuelle (Delta E) pour trouver le fil le plus proche de chaque couleur détectée et regrouper correctement les zones par fil.  

---

### Difficulté 3 : Distinction fil brodé vs espace vide

**Problème :**  
Une image contient à la fois des zones brodées et des espaces vides (fond ou zones transparentes). Il est essentiel de savoir quelles zones nécessitent réellement du fil pour ne pas surévaluer les surfaces et la longueur de fil.  

**Solutions proposées :**  
1. Appliquer une segmentation par seuil de couleur ou par contraste pour identifier les pixels qui correspondent à une broderie et ignorer le fond ou les zones transparentes.  
2. Utiliser un algorithme de détection de texture (variation de couleur et densité de pixels) : les zones brodées présentent un motif uniforme ou des variations caractéristiques du fil, tandis que les zones vides sont uniformes.
