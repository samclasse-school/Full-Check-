# Bilan journées et dépenses

Application web gratuite pour faire le bilan des journées de travail et des dépenses d'une entreprise.

## Fonctionnalités

- Saisie des journées : journée ou demi-journée travaillée, congé, arrêt maladie, absence, heures, client ou projet.
- Saisie des dépenses : catégorie, montant TTC, taux de TVA, justificatif.
- Bilan par mois et par employé, avec totaux, répartition par catégorie et TVA.
- Nom de l'entreprise affiché dans le bilan.
- Impression ou export PDF, export CSV, installation sur l'écran d'accueil (PWA).

## Utilisation

Ouvrez `index.html` dans un navigateur, ou visitez la page GitHub Pages du dépôt.

Les données sont enregistrées uniquement dans le navigateur (localStorage) de l'appareil utilisé. Exportez régulièrement le CSV pour les conserver.

## Publier sur GitHub Pages

1. Créez un dépôt public sur GitHub, par exemple `bilan-entreprise`.
2. Ajoutez les fichiers `index.html`, `.nojekyll` et `README.md`, puis faites un commit.
3. Dans **Settings → Pages**, choisissez la branche `main` et le dossier `/ (root)`.
4. Après quelques minutes, l'application est disponible à l'adresse `https://<votre-pseudo>.github.io/bilan-entreprise/`.

## Licence

Libre d'utilisation. Ajoutez une licence (par exemple MIT) si vous souhaitez encadrer la réutilisation.
