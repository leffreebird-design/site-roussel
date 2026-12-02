# Audit SEO – Site Fleurs Roussel

## 1. Requêtes cibles

Pour attirer les clients de Madame Roussel (habitants de Blois et des communes voisines), j'ai ciblé 5 recherches locales liées à ses services et aux occasions d'achat :

| Requête | Page cible | Pourquoi ce choix ? |
| :--- | :--- | :--- |
| **fleuriste Blois** | `index.html` | Requête principale de proximité pour faire connaître la boutique. |
| **livraison de fleurs à Blois** | `livraison.html` | Recherche citée par la cliente comme source directe d'appels. |
| **bouquet mariage anniversaire deuil Blois** | `bouquets.html` | Cible les grandes occasions du catalogue (mariage, anniversaire, naissance, obsèques). |
| **atelier art floral Blois** | `ateliers.html` | Permet de remplir les ateliers de composition du samedi. |
| **fleuriste rue du Commerce Blois** | `contact.html` | Aide les clients locaux à trouver l'adresse et les horaires. |

---

## 2. Relevés Lighthouse (Avant / Après)

Tests réalisés sur Chrome en navigation privée (profil mobile) sur les 6 pages du site.

| Page | Perf. (Avant) | Perf. (Après) | Access. (Avant) | Access. (Après) | Bonnes prat. | SEO (Avant) | SEO (Après) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `index.html` | 75 | 71 | 91 | **100** | 96 | 61 | **100** |
| `bouquets.html` | 74 | **91** | 98 | **100** | 96 | 66 | **100** |
| `ateliers.html` | 100 | **100** | 100 | **100** | 96 | 66 | **100** |
| `livraison.html` | 95 | **100** | 98 | **100** | 96 | 66 | **100** |
| `contact.html` | 100 | **100** | 100 | **100** | 96 | 66 | **100** |
| `mentions-legales.html` | 99 | **100** | 100 | **100** | 96 | 66 | **100** |

*(Les rapports complets avant/après et la capture du test des résultats enrichis Google sont enregistrés dans le dossier `audit/`).*

---

## 3. Constats techniques et preuves

J'ai inspecté le code source (`Ctrl+U`), testé la navigation sans JavaScript et vérifié les fichiers à la racine. Voici les anomalies relevées, classées par ordre d'urgence.

### Niveau 1 : Ce qui bloque l'indexation (Critique)

**1. Le site entier est bloqué dans `robots.txt`**
Le fichier de préproduction a été laissé en place : il interdit à tous les moteurs de recherche d'explorer le site.
> **Preuve :** Fichier `robots.txt` (`User-agent: *` suivi de `Disallow: /`).

**2. La page d'accueil interdit son indexation et pointe vers la préprod**
Une balise `noindex` empêche Google d'afficher l'accueil, et l'URL canonique renvoie vers l'adresse de test.
> **Preuve :** `index.html` (lignes 8-9) : `<meta name="robots" content="noindex, nofollow">` et `<link rel="canonical" href="https://preprod.fleurs-roussel.fr/">`.

**3. Aucun fichier `sitemap.xml` à la racine**
Les robots n'ont pas de plan du site pour découvrir facilement l'ensemble des 6 pages.
> **Preuve :** Absence du fichier `sitemap.xml` dans le dépôt (erreur 404 sur `/sitemap.xml`).

**4. Le catalogue des bouquets est vide sans JavaScript**
Sur `bouquets.html`, la liste des produits est injectée uniquement via `js/catalogue.js`. Un robot qui lit le HTML brut ne voit aucun bouquet.
> **Preuve :** `<ul id="liste-bouquets"></ul>` vide dans le source de `bouquets.html` + capture d'écran avec JavaScript désactivé.

---

### Niveau 2 : Ce qui freine le classement et la lecture (Majeur)

**5. Des balises `<title>` génériques ou en doublon**
Les titres d'onglets ne contiennent ni le métier ni la ville, et plusieurs pages ont exactement le même titre.
> **Preuve :** `<title>Accueil</title>` sur `index.html`, et `<title>Fleurs Roussel</title>` répété sur `bouquets.html`, `ateliers.html` et `livraison.html`.

**6. Une `<meta name="description">` identique partout**
Toutes les pages affichent la même phrase passe-partout, peu incitative dans les résultats Google.
> **Preuve :** `<meta name="description" content="Bienvenue sur le site de Fleurs Roussel.">` sur les 6 pages.

**7. Une hiérarchie des titres (`<h1>` à `<h4>`) incohérente**
* Le logo dans l'en-tête est balisé en `<h1>Fleurs Roussel</h1>` sur toutes les pages, ce qui crée 2 à 3 `<h1>` par page.
* Sur `livraison.html`, on passe directement du `<h1>` à des `<h4>` sans `<h2>` ni `<h3>`.
* Sur `bouquets.html`, les cartes générées en JS utilisent des `<h3>` directement sous le `<h1>`.
> **Preuve :** Code du `<header>` (toutes pages), `livraison.html` (lignes 36-49) et `js/catalogue.js` (ligne 17).

**8. Des liens non explicites**
Certains liens utilisent des formulations vagues qui n'indiquent pas leur destination.
> **Preuve :** `index.html` (`en savoir plus`, `cliquez ici`) et `livraison.html` (`cliquez ici`).

---

### Niveau 3 : Ce qui manque pour la visibilité locale et les réseaux (Optimisation)

**9. Image principale sans attribut `alt` ni dimensions**
La photo d'accueil n'a pas de description textuelle pour l'accessibilité et manque d'attributs `width`/`height`.
> **Preuve :** `index.html` (ligne 47) : `<img src="images/accueil.jpg" class="w-full rounded-3xl">`.

**10. Pas de données structurées locales (`Florist`)**
Le site ne fournit pas de fiche d'identité JSON-LD à Google (adresse, horaires, téléphone à Blois).
> **Preuve :** Aucune balise `<script type="application/ld+json">` dans le code.

**11. Pas de balises Open Graph pour les réseaux sociaux**
Lors d'un partage sur Facebook, aucun visuel ni texte de présentation n'apparaît.
> **Preuve :** Absence des balises `<meta property="og:...">` dans le `<head>`.

**12. Catalogue sans descriptions ni textes alternatifs**
Les notes de Madame Roussel dans `data/bouquets.json` n'ont pas encore été rédigées pour le site.
> **Preuve :** Champs `"description": ""` et `"alt": ""` vides pour les 12 bouquets dans `data/bouquets.json`.

**13. Deux numéros de téléphone différents sur le site**
La page Contact affiche un numéro différent de celui du pied de page et de la page Ateliers.
> **Preuve :** `02 54 78 12 30` dans `contact.html` (ligne 49) contre `02 54 00 00 00` partout ailleurs.

---

## 4. Suivi des corrections apportées

* **Constat 1 (`robots.txt`) :** J'ai autorisé l'exploration du site (`Allow: /`) et ajouté le lien vers `sitemap.xml`.
* **Constat 2 (`noindex` & `canonical`) :** J'ai retiré la balise `noindex, nofollow` sur l'accueil et corrigé l'URL canonique vers `https://fleurs-roussel.fr/` (ainsi que sur les 5 autres pages).
* **Constat 3 (`sitemap.xml`) :** J'ai créé le fichier `sitemap.xml` à la racine pour lister les 6 pages du site.
* **Constat 4 (Catalogue sans JS) :** J'ai intégré les 12 fiches bouquets directement dans le code HTML de `bouquets.html` pour que les robots les lisent même sans JavaScript, tout en gardant le filtrage dynamique avec `js/catalogue.js`.
* **Constat 5 (Balises `<title>`) :** J'ai rédigé un titre unique et ciblé sur Blois pour chacune des 6 pages.
* **Constat 6 (Balises `<meta description>`) :** J'ai écrit une description propre et incitative pour chaque page.
* **Constat 7 (Hiérarchie des titres) :** J'ai remplacé le `<h1>` du logo dans l'en-tête par un `<span>`, passé le second `<h1>` de l'accueil en `<h2>`, et corrigé les sauts de niveaux (`<h4>` remplacés par `<h2>` sur `livraison.html` et `<h3>` passés en `<h2>` dans le catalogue).
* **Constat 8 (Liens explicites) :** J'ai reformulé les liens vagues (*« en savoir plus »*, *« cliquez ici »*) pour que leur destination soit claire.
* **Constat 9 (Image d'accueil) :** J'ai ajouté un texte alternatif `alt` descriptif et les dimensions (`width="600" height="600"`) sur `images/accueil.jpg`.
* **Constat 10 (Données structurées) :** J'ai ajouté un bloc JSON-LD `Florist` sur `index.html` avec l'adresse, les horaires, le téléphone et les communes livrées (validé sans erreur sur l'outil Test des résultats enrichis de Google).
* **Constat 11 (Réseaux sociaux) :** J'ai ajouté les balises Open Graph (`og:title`, `og:description`, `og:image`, `og:url`) sur les 6 pages.
* **Constat 12 (Catalogue produits) :** J'ai rédigé et vérifié les descriptions et textes alternatifs des 12 bouquets dans `data/bouquets.json` en retirant les infos personnelles, notes internes et offres expirées.
* **Constat 13 (Numéro de téléphone) :** J'ai aligné le numéro de la boutique (`02 54 00 00 00`) sur `contact.html` avec celui du reste du site.