# Suivi de la mise en ligne

## Fait

- [x] **Formulaire de contact** : destinataire `post-erp@314software.com` (attribut `data-mailto` de `contact.html`), adresse rappelée en clair sous le formulaire.
- [x] **Mentions légales** : éditeur (EURL 3.14 Software), directeur de la publication, hébergeur (GitHub Pages).
- [x] **Politique de confidentialité** : réécrite pour un site vitrine sans cookie ni traceur.
- [x] **Protection par mot de passe** : `assets/gate.js` et le `noindex` retirés.
- [x] **Image de partage** : `og:image` et `twitter:image` déclarés sur les 4 pages.
- [x] **URL canonique** : `<link rel="canonical">` et `og:url` sur chaque page (`https://post-erp.fr/…`).
- [x] **Page 404** : `404.html`.
- [x] **`theme-color`** : `#141517` sur l'accueil (bandeau sombre), `#F2F2F1` sur les autres pages.
- [x] **Pied de page** : lien mort « Préférences en matière de cookies » retiré (le site ne dépose aucun cookie).

## À faire après la mise en ligne

- [ ] **Tester l'envoi réel** du formulaire depuis un poste équipé d'un client mail, et vérifier la réception sur `post-erp@314software.com`.
- [ ] **Aperçu de partage** : contrôler l'image et le titre (LinkedIn Post Inspector, par exemple).
- [ ] **Référencement** : déclarer `https://post-erp.fr/` dans Google Search Console.

## Améliorations

- [ ] **Formulaire sans client mail** : le `mailto:` ne fonctionne pas pour un visiteur sans messagerie configurée ; envisager un service de formulaire (Formspree, Web3Forms…) ou un petit backend. Dans ce cas, ajouter le sous-traitant à la politique de confidentialité.
- [ ] **Poids du CSS** : `assets/theme/compiled-styles.css` (400 Ko) est la feuille complète du thème Horizon, dont la majorité sert à la boutique ; à élaguer.
- [ ] **Scripts du thème** : `assets/theme/*.js` ne servent qu'au pied de page (accordéon, infobulle des politiques) ; à remplacer par du HTML/CSS simple.
