# Aura Tech — Site vitrine

Site vitrine statique pour Aura Tech, une entreprise informatique basée à Craco. Il présente ses services, ses prestations, ses partenaires et ses moyens de contact.

## Pages

- **Accueil** (`index.html`) : présentation de l'entreprise, de ses produits et de ses services.
- **Prestations** (`prestation.html`) : installation, configuration, maintenance et support informatique.
- **Partenaires** (`partenaire.html`) : logos et liens vers les sites officiels des marques présentées.
- **Contact** (`contact.html`) : coordonnées et formulaire de demande de rendez-vous. Le formulaire est actuellement désactivé et ne transmet pas de demandes.

## Technologies

- HTML5
- CSS3
- Aucune dépendance ni étape de compilation requise

## Lancer le site en local

Vous pouvez ouvrir `index.html` directement dans un navigateur. Pour utiliser un serveur local avec Python :

```bash
python -m http.server 8000
```

Puis ouvrez [http://localhost:8000](http://localhost:8000).

## Structure du projet

```text
.
├── index.html
├── prestation.html
├── partenaire.html
├── contact.html
├── css/
│   ├── index.css
│   ├── prestations.css
│   ├── partenaires.css
│   └── contact.css
└── image/
    ├── logo.png
    ├── Nvidia.jpg
    ├── Microsoft.jpg
    ├── AMD.jpg
    ├── Intel.svg
    ├── Dell.svg
    └── Logitech.svg
```

Les logos Intel, Dell Technologies et Logitech sont des marques de leurs propriétaires respectifs et sont utilisés pour identifier les partenaires présentés.
