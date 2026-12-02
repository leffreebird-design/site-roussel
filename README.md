# Site vitrine Fleurs Roussel

Site vitrine de `fleurs-roussel.fr`, mis en ligne en octobre 2026 à partir de la page d'accueil réalisée par l'agence. Les commandes passent par la boutique en ligne, `boutique.fleurs-roussel.fr`.

## Installer

```
npm install
```

## Lancer

```
npm run serve    # sert le site sur http://localhost:8080
```

Le serveur est nécessaire : le navigateur refuse de lire `data/bouquets.json` quand la page est ouverte directement depuis le disque. Il sert aussi les adresses sans extension : `/livraison` affiche `livraison.html`.

Les styles sont déjà compilés dans `dist/output.css`. Après avoir ajouté une classe Tailwind, lancer `npm run dev` dans un second terminal.

## Organisation

| Fichier | Contenu |
|:--|:--|
| `index.html` | Accueil |
| `bouquets.html` | Catalogue des bouquets |
| `livraison.html` | Zones, tarifs et délais de livraison |
| `ateliers.html` | Ateliers de composition florale |
| `contact.html` | Adresse, horaires, téléphone |
| `mentions-legales.html` | Mentions légales |
| `js/catalogue.js` | Affiche le catalogue et le filtre par occasion |
| `data/bouquets.json` | Les bouquets et les occasions |
| `images/` | Logo, icônes, photo d'accueil, visuels des bouquets |
| `robots.txt` | Consignes pour les robots des moteurs de recherche |
| `src/input.css` | Tailwind et le thème Roussel |

## Catalogue

Le catalogue est affiché en JavaScript à partir de `data/bouquets.json`. Les champs `description` et `alt` sont vides : Madame Roussel a donné ses notes dans le champ `notes` de chaque bouquet, les textes restent à rédiger.
