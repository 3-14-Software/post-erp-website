# Site « ERP sur mesure » — version statique

Copie statique de la maquette Shopify (thème Horizon + sections `erp-*`), sans aucune dépendance à Shopify.

- `index.html`, `contact.html`, `mentions-legales.html`, `politique-de-confidentialite.html`, `404.html`
- `assets/` : polices, images, CSS et les quelques scripts du thème encore utilisés
- `.nojekyll` : GitHub Pages sert les fichiers tels quels

## Publier sur GitHub Pages

1. Créer un dépôt GitHub et y pousser le contenu de ce dossier (à la racine, branche `main`).
2. Dans le dépôt : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

Le site est publié sur le domaine personnalisé `post-erp.fr` (fichier `CNAME`).

## Réglages utiles

- **Formulaire de contact** : il ouvre la messagerie du visiteur avec un e-mail pré-rempli (`assets/contact.js`). Le destinataire se règle dans `contact.html`, attribut `data-mailto` du formulaire.
- **Adresse du site** : les balises `canonical`, `og:url` et `og:image` contiennent l'URL absolue `https://post-erp.fr/` ; à modifier dans les 4 pages en cas de changement de domaine (ainsi que le fichier `CNAME`).
- **Page 404** : `404.html` utilise `<base href="/">`, elle suppose donc que le site est servi à la racine du domaine.

Suivi des tâches restantes dans [todo.md](todo.md).

## Aperçu local

    python3 -m http.server 8931
