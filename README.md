# Site « ERP sur mesure »

Site statique publié sur [post-erp.fr](https://post-erp.fr/), sans dépendance ni étape de build.

- `index.html`, `contact.html`, `mentions-legales.html`, `politique-de-confidentialite.html`, `404.html`
- `assets/` : polices, images, CSS et scripts
- `.nojekyll` : GitHub Pages sert les fichiers tels quels

## Publication

Le site est servi par GitHub Pages depuis la racine de la branche `main` (Settings → Pages → « Deploy from a branch »), sur le domaine personnalisé `post-erp.fr` (fichier `CNAME`). Tout push sur `main` est mis en ligne.

## Réglages utiles

- **Formulaire de contact** : il ouvre la messagerie du visiteur avec un e-mail pré-rempli (`assets/contact.js`). Le destinataire se règle dans `contact.html`, attribut `data-mailto` du formulaire.
- **Adresse du site** : les balises `canonical`, `og:url` et `og:image` contiennent l'URL absolue `https://post-erp.fr/` ; à modifier dans les 4 pages en cas de changement de domaine (ainsi que le fichier `CNAME`).
- **Page 404** : `404.html` utilise `<base href="/">`, elle suppose donc que le site est servi à la racine du domaine.

Suivi des tâches restantes dans [todo.md](todo.md).

## Aperçu local

    python3 -m http.server 8931
