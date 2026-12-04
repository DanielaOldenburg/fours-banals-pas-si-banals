# Fours banals — Entremont & Vallée du Trient

Carte interactive inventoriant les fours banals (fours communautaires) actuellement actifs dans l'Entremont et la Vallée du Trient, en Valais (Suisse).

**Carte en ligne :** https://danielaoldenburg.github.io/fours-entremont-trient/

---

## Contexte

Ce projet a été réalisé dans le cadre du Master en géographie, environnement et aménagement (spécialisation gestion durable des régions de montagne) de l'Université de Lausanne, en lien avec le projet de recherche « Les fours banals, pas si banals », mené en collaboration avec le [Centre régional d'étude des populations alpines (CREPA)](https://www.crepa.ch). Les données ont été collectées par quatre étudiantes du Master au moyen d'entretiens auprès des responsables des fours.

---

## Structure du dépôt

| Fichier | Description |
|---|---|
| `index.html` | Page principale — structure HTML de l'application |
| `styles.css` | Mise en forme (desktop et mobile) |
| `script.js` | Logique de la carte (Leaflet, filtres, interactions) et données GeoJSON |
| `inventaire.geojson` | Données des fours au format GeoJSON (fichier de référence) |
| `logos/` | Logos UNIL utilisés dans l'interface |

Les données sont embarquées directement dans `script.js` (variable `FOURS`) pour éviter les problèmes de chargement de fichiers locaux. Le fichier `inventaire.geojson` est le fichier de référence à mettre à jour en cas de modification des données.

---

## Mettre à jour les données

### Modifier les informations d'un four existant

Ouvrir `script.js` et localiser le four concerné par son nom (`"nom": "Nom du four"`). Modifier la valeur du champ souhaité.

Faire la même modification dans `inventaire.geojson` pour garder les deux fichiers synchronisés.

### Ajouter un nouveau four

Ajouter un nouvel objet dans le tableau `features` de la variable `FOURS` dans `script.js`, en respectant la structure suivante :

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [LONGITUDE, LATITUDE]
  },
  "properties": {
    "nom": "Nom du village",
    "commune": "Nom de la commune",
    "statut": "Actif",
    "farine": "Type de farine utilisée",
    "cereales": "Oui / Non / Traçabilité difficile",
    "moulin": "Nom du moulin ou 'Pas de moulin identifié'",
    "produits": "Spécialités produites",
    "dates_fournees": "Description de la fréquence et des dates",
    "gouvernance": "Association / Consortage / Commune / ...",
    "releve": "Assurée / Incertaine / ...",
    "lien_web": "https://... ou chaîne vide",
    "freq_bucket": "1x/an / 2x/an / 3x/an ou plus / Régulier (mensuel+) / chaîne vide"
  }
}
```

Ajouter le même objet dans `inventaire.geojson`.

**Note sur `freq_bucket` :** ce champ alimente le filtre « Fréquence des fournées ». Utiliser l'une des valeurs prédéfinies ci-dessus, ou laisser vide si la fréquence n'est pas connue.

---

## Déploiement

Le site est publié automatiquement via GitHub Pages à chaque push sur la branche `main`. Aucune configuration supplémentaire n'est nécessaire.

---

## Crédits

- **Auteure et développement :** Daniela Oldenburg, Université de Lausanne, 2026
- **Données :** collectées par quatre étudiantes du Master en géographie, environnement et aménagement (UNIL) dans le cadre du projet tutoré « Les fours banals, pas si banals »
- **Partenaire scientifique :** Centre régional d'étude des populations alpines (CREPA)
- **Fond de carte :** [OpenTopoMap](https://opentopomap.org) — © OpenTopoMap contributors, © OpenStreetMap contributors
- **Cartographie interactive :** [Leaflet](https://leafletjs.com) avec le plugin [MarkerCluster](https://github.com/Leaflet/Leaflet.markercluster)
