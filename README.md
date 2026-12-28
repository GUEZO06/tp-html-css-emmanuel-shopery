# Shopery - Ecobazar

## 1. Présentation du projet

Shopery est un projet de création d'un site web
de commerce électronique spécialisé dans la vente
de fruits, de légumes et de produits biologiques.

Ce projet a été réalisé dans le cadre du TP HTML
et CSS de première année.

Il correspond au sujet 14 : Shopery.

Le site a été développé à partir d'une maquette
disponible sur Figma Community.

Le projet consiste à transformer cette maquette
en un site web multipage et responsive, en utilisant
principalement le HTML et le CSS.

## 2. Aperçu du site

![Page d'accueil de Shopery](images/capture-accueil1.png)
 [Page d'accueil de Shopery](images/capture-accueil2.png)


## 3. Lien du site
https://tp-html-css-emmanuel-shopery.vercel.app/

## 4. Objectifs du projet

Les principaux objectifs de ce projet sont :

- Apprendre à intégrer une maquette Figma.
- Améliorer mes connaissances en HTML et CSS.
- Utiliser les balises HTML sémantiques.
- Organiser correctement les fichiers d'un projet web.
- Créer un site composé de plusieurs pages.
- Adapter le site aux différentes tailles d'écran.
- Apprendre à utiliser Git et GitHub.
- Découvrir de nouvelles propriétés CSS.
- Mettre un site web en ligne avec Vercel.

## 5. Outils et technologies utilisés

- HTML5 : structure des pages web.
- CSS3 : mise en forme et responsive design.
- Figma : consultation de la maquette et exportation des images.
- Visual Studio Code : éditeur de code.
- Git : gestion des versions du projet.
- GitHub : hébergement du code source.
- Font Awesome : utilisation de certaines icônes.
- Live Server : visualisation du site en local.
- DevTools : inspection et vérification du responsive.
- Vercel : plateforme prévue pour le déploiement.

## 6. Les différentes pages du site

Le projet contient 11 pages HTML.

### Pages obligatoires

| Page | Fichier | Description |
| --- | --- | --- |
| Accueil | index.html | Présentation du site et des produits |
| Boutique | 02-boutique.html | Catalogue des produits |
| Produit | 03-produit.html | Informations sur un produit |
| Panier | cart.html | Présentation des produits du panier |
| Contact | 05-contact.html | Informations et formulaire de contact |

### Page bonus

| Page | Fichier |
| --- | --- |
| Paiement | 08-paiement.html |

### Pages supplémentaires

| Page | Fichier |
| --- | --- |
| Connexion | 06-connexion.html |
| Inscription | 07-inscription.html |
| Favoris | 09-favoris.html |
| À propos | 10-about.html |
| Blog | 11-blog.html |

## 7. Organisation du projet

```text
tp-html-css-shopery/
│
├── css/
│   └── style.css
│
├── images/
│   ├── about/
│   ├── blog/
│   ├── client/
│   ├── icones/
│   ├── instagrame/
│   ├── logos/
│   ├── produits/
│   └── capture-accueil.png
│
├── js/
│
├── index.html
├── 02-boutique.html
├── 03-produit.html
├── cart.html
├── 05-contact.html
├── 06-connexion.html
├── 07-inscription.html
├── 08-paiement.html
├── 09-favoris.html
├── 10-about.html
├── 11-blog.html
├── .gitignore
└── README.md
```

Toutes les pages utilisent un fichier CSS commun,
ce qui permet de conserver une présentation cohérente.

Les images sont organisées dans différents dossiers
selon leur utilisation.

## 8. Fonctionnalités réalisées

Le site comporte les éléments suivants :

- Navigation entre les différentes pages.
- Présentation des catégories de produits.
- Affichage des produits et de leurs prix.
- Présentation des promotions.
- Affichage des étoiles de notation.
- Interface du panier.
- Interface de paiement.
- Formulaire de connexion.
- Formulaire d'inscription.
- Formulaire de contact.
- Interface des favoris.
- Présentation de l'équipe.
- Témoignages des clients.
- Présentation des articles du blog.
- Menu déroulant sans JavaScript.
- Adaptation aux différentes tailles d'écran.

Le projet est principalement une intégration
HTML et CSS.

Les paiements réels, l'authentification,
l'enregistrement des utilisateurs, l'ajout
dynamique des produits au panier et certains
filtres ne sont pas implémentés.

## 9. Responsive design

Le site a été conçu pour s'adapter aux ordinateurs,
aux tablettes et aux téléphones.

Les tailles d'écran de référence du projet sont :

- Mobile : 375 pixels.
- Tablette : 768 pixels.
- Ordinateur : 1440 pixels.

Pour réaliser cette adaptation, j'ai utilisé :

- Les media queries.
- Flexbox.
- CSS Grid.
- Les dimensions relatives.
- La propriété clamp().
- Des images adaptatives.

Exemple :

```css
@media (max-width: 576px) {
    .blog-section .blog-news-grid {
        grid-template-columns: 1fr;
    }
}
```

Cette règle permet d'afficher les articles du blog
sur une seule colonne lorsque l'écran est petit.

## 10. Notion obligatoire découverte : clamp()

La fonction clamp() permet de définir une valeur CSS
qui s'adapte automatiquement à la taille de l'écran.

Elle reçoit trois paramètres : une valeur minimale,
une valeur préférée et une valeur maximale.

La valeur minimale empêche un élément de devenir trop petit.
La valeur préférée évolue selon la largeur de l'écran.
La valeur maximale empêche un élément de devenir trop grand.

Cette fonction permet d'améliorer le responsive design
et de réduire le nombre de media queries nécessaires.

Elle peut être utilisée pour les tailles de texte,
les espacements et les dimensions des éléments.

Exemple utilisé dans la page À propos :

```css
.about-text h1,
.about-text h2 {
    font-size: clamp(28px, 4vw, 48px);
}
```

Dans cet exemple :

- 28px représente la taille minimale du texte.
- 4vw représente la taille qui évolue avec l'écran.
- 48px représente la taille maximale du texte.

## 11. Autres notions découvertes en HTML

### 11.1. La balise del

La balise del représente un contenu supprimé
ou qui n'est plus valable.

Dans mon projet, elle est utilisée pour afficher
les anciens prix des produits en promotion.

Exemple :

```html
<span>$14.99</span>
<del>$20.99</del>
```

L'ancien prix apparaît barré.

### 11.2. Les balises details et summary

La balise details permet de créer une zone
de contenu que l'utilisateur peut ouvrir ou fermer.

La balise summary représente le titre visible
de cette zone.

Dans mon projet, ces balises sont utilisées
pour créer le menu déroulant Pages sans JavaScript.

Exemple :

```html
<details class="pages-menu">
    <summary>Pages</summary>

    <div class="pages-dropdown">
        <a href="09-favoris.html">Wishlist</a>
        <a href="cart.html">Shopping Cart</a>
        <a href="08-paiement.html">Checkout</a>
    </div>
</details>
```

### 11.3. La balise blockquote

La balise blockquote permet de représenter
une citation relativement longue.

Elle est utilisée dans la section des témoignages
des clients.

Exemple simplifié :

```html
<blockquote class="testimonial-text">
    <p>Texte du témoignage du client.</p>
</blockquote>
```

### 11.4. L'attribut aria-label

L'attribut aria-label permet de donner un nom
accessible à un élément.

Il est particulièrement utile pour les boutons
et les liens contenant uniquement une icône.

Exemple :

```html
<a href="09-favoris.html" aria-label="Wishlist">
    <img src="images/icones/Heart.svg" alt="Favorites">
</a>
```

### 11.5. L'attribut aria-current

L'attribut aria-current permet d'indiquer
l'élément correspondant à la page actuelle.

Exemple :

```html
<a href="11-blog.html" aria-current="page">
    Blog
</a>
```

### 11.6. L'attribut disabled

L'attribut disabled permet de désactiver
un bouton ou un champ de formulaire.

Dans la page Favoris, il est utilisé pour empêcher
l'utilisation du bouton d'un produit indisponible.

Exemple :

```html
<button type="button" disabled>
    Add to Cart
</button>
```

### 11.7. Les entités HTML

Les entités HTML permettent d'afficher certains
caractères spéciaux dans une page web.

Exemples :

```html
Fruit &amp; Vegetables

Ecobazar &copy; 2021

Shop Now &rarr;
```

- &amp; permet d'afficher le caractère &.
- &copy; permet d'afficher le symbole ©.
- &rarr; permet d'afficher une flèche vers la droite.

## 12. Autres notions découvertes en CSS

### 12.1. Les variables CSS

Les variables CSS permettent de stocker des valeurs
afin de les réutiliser dans plusieurs parties du CSS.

Exemple de principe :

```css
:root {
    --primary-color: #00b207;
}

button {
    background-color: var(--primary-color);
}
```

Cela permet notamment de modifier une couleur
plus facilement dans l'ensemble du site.

### 12.2. La propriété object-fit

La propriété object-fit permet de contrôler
la manière dont une image occupe son espace.

Exemple utilisé dans la page À propos :

```css
.about-team-card img {
    width: 100%;
    height: 280px;
    object-fit: cover;
}
```

La valeur cover permet de remplir l'espace
sans déformer l'image, quitte à la recadrer.

La valeur contain permet de conserver
l'image entièrement visible.

### 12.3. La propriété transition

La propriété transition permet de rendre
un changement de style plus progressif.

Exemple :

```css
.about-shop-button {
    transition: background-color 0.3s;
}

.about-shop-button:hover {
    background-color: #2c742f;
}
```

### 12.4. La pseudo-classe hover

La pseudo-classe :hover permet de modifier
l'apparence d'un élément lorsque la souris
passe dessus.

Exemple :

```css
.wishlist-cart-button:hover {
    background-color: #2c742f;
}
```

### 12.5. La pseudo-classe disabled

La pseudo-classe :disabled permet d'appliquer
un style particulier à un élément désactivé.

Exemple utilisé dans la page Favoris :

```css
.wishlist-cart-button:disabled {
    background-color: #f2f2f2;
    color: #b3b3b3;
    cursor: not-allowed;
}
```

### 12.6. La propriété overflow-x

La propriété overflow-x permet de contrôler
le débordement horizontal d'un élément.

Dans la page Favoris, elle permet de faire
défiler le tableau sur les petits écrans.

Exemple :

```css
.wishlist-table-container {
    overflow-x: auto;
}
```

### 12.7. La propriété white-space

La propriété white-space permet de contrôler
le passage du texte à la ligne.

Exemple :

```css
.wishlist-price {
    white-space: nowrap;
}
```

La valeur nowrap permet de garder les prix
sur une même ligne.

### 12.8. La propriété aspect-ratio

La propriété aspect-ratio permet de définir
le rapport entre la largeur et la hauteur
d'un élément.

Exemple utilisé dans la galerie du blog :

```css
.blog-gallery img {
    aspect-ratio: 1 / 1;
    object-fit: cover;
}
```

Dans cet exemple, les images occupent
un espace carré.

### 12.9. La propriété filter

La propriété filter permet d'appliquer
des effets visuels aux éléments.

Exemple de mise en forme des logos :

```css
.partners-list img {
    filter: grayscale(100%);
}
```

La fonction grayscale permet d'afficher
une image en niveaux de gris.

### 12.10. Le sélecteur d'attribut [open]

Ce sélecteur permet de cibler un élément
qui possède l'attribut open.

Il est utilisé dans le menu déroulant Pages.

Exemple :

```css
.pages-menu[open] summary i {
    transform: rotate(180deg);
}
```

Cette règle permet de faire tourner
la flèche lorsque le menu est ouvert.

## 13. Difficultés rencontrées

Pendant la réalisation de ce projet,
j'ai rencontré plusieurs difficultés :

- La récupération des images depuis Figma.
- L'organisation et le renommage des images.
- Les erreurs dans les chemins des fichiers.
- Le positionnement des éléments du header.
- La gestion des espacements avec padding et margin.
- L'utilisation de Flexbox et de CSS Grid.
- La mise en forme des tableaux.
- L'adaptation du site aux petits écrans.
- La création des liens entre les différentes pages.
- La correction des erreurs HTML et CSS.
- L'utilisation des commandes Git.

Pour résoudre ces difficultés, j'ai effectué
plusieurs vérifications et corrigé progressivement
mon code.

J'ai également utilisé les outils de développement
du navigateur pour observer le comportement
des différents éléments.

## 14. Comment lancer le projet

Pour consulter le projet en local :

1. Télécharger ou cloner le dépôt GitHub.
2. Ouvrir le dossier dans Visual Studio Code.
3. Ouvrir le fichier index.html.
4. Lancer le site avec Live Server.

Il est également possible d'ouvrir directement
index.html dans un navigateur.

Aucune installation de framework CSS
n'est nécessaire.

## 15. Gestion des versions

Git a été utilisé tout au long du développement
pour enregistrer les différentes étapes du projet.

Le développement a été organisé progressivement :

- Création des pages HTML.
- Intégration des images.
- Mise en forme CSS.
- Adaptation responsive.
- Correction des erreurs.
- Ajout des pages supplémentaires.
- Rédaction du README.md.

L'historique Git contient plus de 25 commits permettant
de suivre les différentes étapes du développement.

## 16. Améliorations possibles

Le site pourrait être amélioré avec :

- L'ajout de JavaScript.
- Un panier dynamique.
- Une gestion réelle des favoris.
- Un système d'authentification.
- Une recherche dynamique des produits.
- Un système de paiement sécurisé.
- Une base de données.
- Des filtres fonctionnels.
- Des pages détaillées pour les articles du blog.

## 17. Auteur

Nom et prénom : Emmanuel Guezo

Niveau : Première année

Projet : TP HTML et CSS

Sujet 14 : Shopery

## Vérification de la qualité du site

### Analyse Lighthouse

Une analyse Lighthouse a été réalisée sur la page
d'accueil du site déployé sur Vercel.

| Critère | Score |
| --- | --- |
| Performance | 95/100 |
| Accessibilité | 96/100 |
| Bonnes pratiques | 96/100 |
| SEO | 54/100 |

Le score d'accessibilité de la page d'accueil dépasse
le minimum de 90/100 demandé pour le projet.

Ces résultats correspondent à l'analyse effectuée
le 28 décembre 2026, avant les améliorations SEO.

### Validation W3C

La validation HTML n'a pas pu être réalisée,
car le validateur W3C était temporairement
indisponible le 28 décembre 2026.

Une nouvelle vérification devra être effectuée
lorsque le service sera de nouveau accessible.

### Gestion des branches Git

Deux branches de travail ont été utilisées
pour apporter des améliorations au projet :

- amelioration-seo : amélioration des descriptions des pages.
- documentation : mise à jour du README et des résultats
  de vérification.

Ces branches ont ensuite été fusionnées
dans la branche principale main.

## 18. Conclusion

Ce projet m'a permis de mettre en pratique
mes connaissances en développement web.

Il m'a également permis de découvrir de nouvelles
notions en HTML et CSS, de mieux comprendre
l'organisation d'un projet web et d'apprendre
à créer un site responsive composé de plusieurs pages.

Grâce à ce projet, j'ai amélioré mes compétences
en intégration web, en résolution de problèmes
et en gestion des versions avec Git.