# 🎨 Portfolio Complet - Identique à medjdoub-karim.fr

Voici le portfolio complet avec **TOUS** les fichiers nécessaires !

## 📁 Structure Complète

```
portfolio-complet/
├── index.html          # Page HTML principale
├── style.css           # Fichier CSS complet
├── app.js              # JavaScript avec toutes les fonctionnalités
├── projects.json       # Vos projets (à personnaliser)
├── README.md          # Ce fichier
└── assets/
    ├── images/
    │   ├── cloud.webp              # Nuages (à télécharger)
    │   ├── me.jpg                  # Votre photo
    │   ├── music_placeholder.webp  # Image musique
    │   ├── spectrum.gif            # Animation spectre
    │   ├── sky_background.webp     # Fond ciel (optionnel)
    │   ├── university1.png         # Logo université 1
    │   └── university2.png         # Logo université 2
    └── documents/
        └── CV.pdf                  # Votre CV
```

## 🚀 Démarrage Rapide (5 minutes)

### 1. Télécharger les images

**Images de nuages** (obligatoire) :
- Allez sur https://unsplash.com/s/photos/clouds
- Téléchargez 2-3 images de nuages
- Renommez en `cloud.webp`

**Votre photo** :
- Ajoutez votre photo → `assets/images/me.jpg`

**Logos universités** :
- Téléchargez depuis les sites officiels
- Renommez en `university1.png` et `university2.png`

### 2. Personnaliser le contenu

#### Dans `index.html` :
Recherchez et remplacez :
- `Votre Nom` → Votre vrai nom
- `votreprofil` → Votre username (LinkedIn, GitHub)
- `Votre Université` → Nom de votre université

#### Dans `projects.json` :
Ajoutez vos vrais projets :
```json
{
  "name": "Nom du Projet",
  "period": "2026",
  "type": "work",  // ou "personnal" ou "academic"
  "text": ["Description..."],
  "pills": [["Tech", "#"]],
  "link": "https://...",
  "github": "https://github.com/...",
  "page": null
}
```

### 3. Tester en local

```bash
# Méthode 1 : Ouvrir directement
Ouvrir index.html dans votre navigateur

# Méthode 2 : Serveur local Python
python -m http.server 8000
# Puis aller sur http://localhost:8000
```

### 4. Déployer

**Sur Netlify (RECOMMANDÉ - 100% GRATUIT)** :
1. Allez sur netlify.com
2. Glissez-déposez le dossier complet
3. ✅ En ligne en 10 secondes !

## ⚙️ Fonctionnalités

✅ Animation des nuages avec parallax au scroll  
✅ Section projets dynamique avec filtres  
✅ Cartes de compétences interactives  
✅ Player musique Spotify (optionnel)  
✅ Formulaire de contact  
✅ 100% Responsive mobile  
✅ Curseur clignotant sur les titres  
✅ Design avec bordures en pointillés  

## 📝 Personnalisation Avancée

### Changer les couleurs

Dans `style.css`, ligne 1-4 :
```css
:root {
    --black: #211F26;  /* Couleur principale */
    --white: #FCFCFC;  /* Couleur fond */
}
```

### Ajouter une compétence

Dans `index.html`, section `#stack`, dupliquez une carte :
```html
<div class="card-box frame">
    <div class="card">
        <svg>...</svg>
        <span class="card-name">Nouvelle Skill</span>
        <div class="card-blur"></div>
    </div>
</div>
```

### Modifier l'éducation

Dans `index.html`, section `#education` :
```html
<div class="education-item">
    <div class="education-img">
        <img src="./assets/images/university1.png" alt="">
    </div>
    <div class="education-infos">
        <p class="education-name">Nom Université</p>
        <p class="education-date">Dates</p>
        <p class="education-spec">Diplôme</p>
    </div>
</div>
```

## 🎵 Intégration Spotify (Optionnel)

Le site original utilise une API personnalisée pour Spotify. Pour l'activer :

1. Créez votre propre API Spotify
2. Remplacez l'URL dans `app.js` ligne 17 :
```javascript
fetch('VOTRE_API_SPOTIFY_ICI')
```

OU désactivez simplement la fonctionnalité en supprimant les lignes 16-38 de `app.js`.

## 📧 Formulaire de Contact

Par défaut, le formulaire affiche juste un message. Pour l'activer :

**Option 1 : EmailJS (gratuit, facile)**
- Suivez le guide dans EMAILJS_SETUP.md

**Option 2 : Formspree**
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

**Option 3 : Votre propre backend**
- Modifiez la fonction `sendMail()` dans `app.js`

## 🐛 Résolution de Problèmes

**Les images ne s'affichent pas**
- Vérifiez que les chemins sont corrects
- Les noms de fichiers sont sensibles à la casse !

**Les projets ne s'affichent pas**
- Vérifiez que `projects.json` est bien formaté
- Ouvrez la console (F12) pour voir les erreurs

**Le formulaire ne marche pas**
- C'est normal ! Suivez la section "Formulaire de Contact"

## 📱 Support Mobile

Le site est 100% responsive ! Testez sur mobile en :
1. Ouvrant les outils dev (F12)
2. Mode appareil mobile (Ctrl+Shift+M)
3. Ou en visitant depuis votre téléphone

## 🎨 Crédits

- Design original : Karim Medjdoub (medjdoub-karim.fr)
- Adaptation : Claude AI
- Font : Open Sans (Google Fonts)
- Icônes : SVG intégrés

## 📄 Licence

Libre d'utilisation pour votre portfolio personnel.
Merci de créditer le design original si possible.

---

## ✅ Checklist Finale

Avant de mettre en ligne :
- [ ] Toutes les informations personnelles modifiées
- [ ] Images ajoutées dans /assets/images/
- [ ] CV ajouté dans /assets/documents/
- [ ] Projets personnalisés dans projects.json
- [ ] Liens sociaux mis à jour
- [ ] Testé sur mobile et desktop
- [ ] Testé sur Chrome, Firefox, Safari

**🎉 Votre portfolio est prêt ! Bon lancement ! 🚀**
