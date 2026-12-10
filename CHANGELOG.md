# Changelog

## [2.0.16] — 2026-12-10

### Corrigé
- Fiche produit et autres formulaires : les champs touchaient le trait qui les sépare du champ précédent.
  Le champ suivant reçoit 1,5 rem de rembourrage sous le trait (comme l'écran « Nouvelle commande »).

## [2.0.15] — 2026-12-10

### Corrigé
- Fiche produit : les libellés de champ (Etat, Garantie, Product Owner, Mode d'affichage du prix…) descendaient
  d'une ligne sous leur champ. Le retour à la ligne forcé (`white-space: normal`, section 37) n'est plus appliqué
  qu'aux libellés sans `<span>`, ceux de la fenêtre « Configurer le produit ».

## [2.0.14] — 2026-12-09

### Corrigé
- Cartes qui se repliaient sous leur titre quand le cœur y place des éléments flottants (commentaires et totaux
  des pages Nouvelle livraison, Nouvelle facture, Nouvel avoir) : `display: flow-root` sur `.admin__page-section`,
  `.admin__fieldset-wrapper` et `.admin__collapsible-block-wrapper`.

## [2.0.13] - 2026-12-09 — Onglet Maxcode by eBusiness360.fr

### Modifié
- Onglet de configuration renommé « Maxcode by eBusiness360.fr ».

## [2.0.12] — 2026-12-04

### Modifié
- Indicateur de chargement aux couleurs de la charte (section 39 du CSS, `images/loader.svg`) : le GIF gris à
  12 rayons et le spinner à 8 barres du cœur sont remplacés par un seul dessin animé — le « eB » de la marque
  en filigrane qui respire, un anneau fin et un point orange qui en fait le tour. Couvre la grille, le masque
  de chargement, la fenêtre `popup-loading` et le téléversement de fichier. Animation coupée avec
  `prefers-reduced-motion`. Le dessin repose sur une dalle blanche, à la taille doublée (spinner 80 px, masque 128 px) ;
  le module Pro peut en changer la couleur et le SVG (`--mx-admin-loader-bg`, `--mx-admin-loader-image`).
- Écran « Nouvelle commande » : le titre « Create New Order for … » passe de 28 à 20 px (section 40 du CSS).

## [2.0.11] — 2026-12-04

### Corrigé
- Écran « Nouvelle commande » : traits, espacements et boutons utilitaires (section 38 du CSS, limitée à
  `.page-create-order`).
  - Le trait entre deux champs touchait le libellé du champ suivant (0 px dessous, 30 px dessus) : il est
    recentré (1,5rem de chaque côté).
  - Dans les fieldsets d'adresse et de compte, le trait débordait de 30 px à gauche du contenu, jusque sur le
    bord de la carte : il commence désormais à l'aplomb des libellés.
  - « Email » partage sa ligne avec « Group » : il ne porte plus de trait au-dessus de lui seul.
  - Boutons-liens « Valider le numéro de TVA » et « Obtenir les modes de livraison » : 21 px de haut, texte collé
    au cadre ; ils prennent la taille des boutons secondaires (33 px).
  - Cadre de la colonne latérale : gris du thème (`#e3e3e3`) remplacé par la bordure de la charte, angles arrondis.

## [2.0.10] — 2026-12-04

### Corrigé
- Fenêtre « Configurer le produit » (nouvelle commande, devis) : le trait qui sépare deux champs
  (`.admin__fieldset > .admin__field + .admin__field`) restait collé au champ suivant, le bouton
  « Choisir un fichier » touchait le trait (environ 38 px d'air au-dessus, 1 px en dessous). Le champ
  qui suit un trait reçoit un rembourrage haut de 3,5rem dans cette fenêtre : environ 38 px au-dessus,
  36 px en dessous.

## [2.0.9] — 2026-12-04

### Corrigé
- Fenêtre « Configurer le produit » (nouvelle commande, devis) : le titre d'une option « fichier à
  télécharger » débordait de sa colonne et recouvrait le bouton « Choisir un fichier ». Le gabarit du
  cœur écrit ce titre directement dans le `<label>`, sans `<span>`, alors que le thème pose
  `white-space: nowrap` sur tout `.admin__field-label` et ne rend le retour à la ligne qu'au `<span>`.
  Le libellé revient à la ligne dans sa colonne ; un libellé d'une ligne garde sa hauteur de 32 px.
  Vaut pour tout libellé de champ sans `<span>`.

## [2.0.8] — 2026-12-03

### Corrigé
- « Supprimer » de chaque ligne et « Réinitialiser "Par défaut" » du tableau « Gérer les options »
  d'un attribut (`button.scalable.delete-option`, `button.scalable.reset`) : leur classe `action-`
  (tiret final) n'est celle d'aucun bouton Magento, aucune règle du module ne les atteignait, ils
  restaient gris `#e3e3e3`, angles droits, à côté d'« Ajouter une option » déjà en pilule marine.
  Même style secondaire que les autres boutons : surface crème, texte de la charte, angles arrondis.

## [2.0.7] - 2026-12-02 — Maxcode Core installé avec le module

### Modifié
- `maxcode/module-core` (^1.0.11) est requis par composer et `Maxcode_Core` figure dans la `sequence` du module : Maxcode Core est toujours installé avec lui.

## [2.0.6] — 2026-11-25

### Modifié
- Cinq lots issus d'un audit de l'admin (une quarantaine d'écrans et d'états),
  tous ramenés aux couleurs de la charte, sans variable nouvelle :
  - **Liens** : le thème n'a qu'une règle `a { color: #007bdb }` ; seul
    `a:not([class])` était recoloré. Tous les liens prennent
    `--mx-admin-link` (« View » / « Edit » des grilles, « Details » des
    extensions…), ainsi que les boutons-liens `.action-tertiary` (« Annuler »,
    « Fermer »), le déclencheur « Select » des lignes de grille et l'action de
    pied de liste déroulante. Un lien qui pose sa propre couleur par une
    classe (menu, pied de page) la garde. Point de contact large, voulu : à
    garder en tête avec les extensions d'un projet.
  - **Pagination et sélecteurs** : flèches précédent / suivant (crème au lieu de
    `#e3e3e3`), bordure et bande de flèche du sélecteur « par page » et du
    déclencheur « Actions », survol des listes en `--mx-admin-surface-alt`.
  - **Menus ouverts** (utilisateur, notifications, recherche globale, Colonnes,
    Exporter, « par page », « Actions ») : bordure en accent au lieu du bleu
    `#007bdb`, ombre noire diffuse remplacée par une ombre douce, angles du bas
    arrondis (le haut prolonge le déclencheur).
  - **Tableau de bord** : bouton « Go to Advanced Reporting » (bleu natif) en
    accent et pilule ; onglets `.tabs-horiz` et onglets du panneau Colonnes
    d'Amasty Product Grid en crème, angles du haut arrondis, texte de charte.
  - **Boutons sans classe** (`button:not([class])`) : crème au lieu du gris natif
    (gestionnaire de cache : « Flush Catalog Images Cache »…).
- **Orange de la charte** : `--mx-admin-menu-active` remplace l'orange natif
  `#eb5202` sur le filet de l'onglet actif et du bouton « Filtres » ouvert,
  l'élément actif de la navigation de configuration et les chiffres clés du
  tableau de bord ; `--mx-admin-warning` sur l'icône des alertes. Les titres du
  panneau de notifications passent en texte de charte (teinte foncée de
  l'orange pour une alerte critique), l'orange vif n'y atteignant pas le
  contraste du texte courant. Réglables par Admin Branding PRO.

### Corrigé
- Sous-tableau « Product details » d'Amasty Order Grid, dans la grille des
  commandes : ses en-têtes restaient en chocolat (`.amogrid-table-container
  .amogrid-th`, plus spécifique que nos règles d'en-tête de grille). Ils
  passent en marine comme tous les autres en-têtes de tableau, au repos comme
  au survol. La variante `.-weee` (taxes écologiques, sans fond) est exclue.
- « Annuler » de la modification d'un commentaire de commande, de facture ou
  d'avoir (`.edit-comment-cancel`) : un `<button>` sans aucune classe de bouton
  Magento, resté gris natif (`#e3e3e3`, angles droits) à côté de « Mettre à jour
  le commentaire » déjà crème. Même style secondaire.
- Deux familles de boutons encore en chocolat du thème (`#514943`) :
  - **Boutons qui n'ont que `.action-basic`** (ou `.abs-action-secondary`,
    `button.secondary`), sans classe primaire : ex. « Générateur par IA » du
    module MageWorx SEO AI sur une page catégorie, à côté de ses deux frères
    « Améliorer avec l'IA » (`action-primary action-basic`), déjà marine. Ce
    sont des boutons secondaires : surface crème, texte de la charte, angles
    arrondis, sans ombre de texte. Exclus : classes primaires et variantes
    transparentes voulues (`.action-quaternary`, `.action-tertiary`).
  - **Bouton d'action des fenêtres de dialogue** (« OK » de « Supprimer les
    éléments », etc.) : le thème le pose à `.modal-popup .modal-footer
    .action-primary`, spécificité (0,3,0), qui l'emportait sur notre
    `.action-primary`. Pilule d'accent, comme « Enregistrer ». Les dialogues
    jQuery UI (`.ui-dialog .action-primary`) sont dans le même cas.

## [2.0.5] — 2026-11-09

### Corrigé
- Le chocolat du thème (`#514943`) n'est pas dans la charte ; deux endroits
  y échappaient encore :
  - **Boutons `.action-secondary` hors pied de modale** (ex. « Précédent » de
    l'écran de réception d'une commande fournisseur) : surface crème, texte de
    la charte, angles arrondis, comme les autres boutons secondaires. Aussi
    retirés : l'ombre portée du texte, conçue pour un fond sombre, et la flèche
    blanche des boutons à menu (`.actions-split .action-toggle`), qui aurait
    disparu sur crème. Les boutons qui portent aussi `.action-tertiary` (fond
    transparent voulu) sont exclus.
  - **Pied de tableau des grilles** (`.data-grid tfoot th`, ex. Sous-total,
    TVA, Montant global) : le thème peint tous les `<th>` en chocolat, la
    section « en-têtes » n'atteignait que ceux du `<thead>`. Surface crème,
    cadre et texte de la charte.
- Barre « Annuler / Enregistrer » au-dessus d'une grille en édition (module
  Amasty Product Grid, édition multiple du thème) : le thème donne au panneau
  `margin-bottom: -2rem`, qui remonte la grille sur la barre ; l'en-tête
  marine mordait de 1rem sur le bas du bouton « Save Changes ». Le
  remplissage bas de la barre passe de 1rem à 3.6rem (compensation de 2rem +
  1.6rem d'air). Mesure : bas du bouton de −10 px à +16 px sous l'en-tête. La
  barre est masquée hors édition : rien ne bouge le reste du temps.

Admin Branding PRO n'est pas touché : il ne fait que poser des variables, ces
règles reprennent les siennes (`--mx-admin-surface-muted`, `--mx-admin-text`,
`--mx-admin-border-color`).

## [2.0.4] — 2026-10-07

### Modifié
- `composer.json` : description bilingue anglais / français (affichée telle quelle sur
  Packagist), « Magento 2 » cité dans les deux langues. Aucun code modifié.

### Documentation
- Page de présentation GitHub : `README.md` en anglais et `README.fr.md` en
  français, avec captures avant / après, installation et comparatif avec
  Admin Branding PRO. Le contrat des variables CSS est désormais aussi en
  anglais. Aucun code modifié.
- Installation directe depuis Packagist.
- Captures dans `docs/images/`, exclues de l'archive Composer
  (`.gitattributes`).

## [2.0.3] — 2026-10-01

### Corrigé
- Anciennes grilles (ex. Système > Notifications) : la case de sélection
  globale de l'en-tête était décalée de 2rem vers la droite, débordait sur la
  colonne suivante (qui lui masquait un coin) et remontait. Le thème la
  positionne depuis la barre d'outils, calée sans rembourrage ; nos 1.2rem 2rem
  de rembourrage et la bordure basse de cette barre sont désormais compensés.

## [2.0.2] — 2026-10-01

### Corrigé
- Les volets latéraux (`.modal-slide`) ne défilaient plus : impossible
  d'atteindre le bas de la fenêtre « Ajouter / Mettre à jour l'adresse » de la
  fiche client, ni de tout volet plus haut que l'écran. Le `overflow: hidden`
  posé sur `.modal-inner-wrap` pour rogner l'arrondi écrasait, à spécificité
  égale, le `overflow-y: auto` du thème, qui fait défiler ces volets. Le
  défilement vertical leur est rendu ; l'arrondi reste rogné.
- Multi-sélections désactivées de la configuration (case « Utiliser les valeurs
  système » cochée, ex. « Autoriser les pays ») : les options sélectionnées
  s'affichaient en blanc sur fond quasi blanc. `styles-old.css` du thème leur
  donne un texte blanc sur bande grise, et notre surlignage des options
  sélectionnées recouvrait la bande sans reprendre la couleur du texte. Elles
  passent en texte de marque, gras, sur une bande neutre (contraste 12,4:1) ;
  l'opacité 0,5 du thème est retirée de ces seuls champs, aucun couple de
  couleurs ne pouvant atteindre 4,5:1 à demi-opacité.
- Multi-sélections actives : juste après un clic, l'option choisie
  s'affichait en blanc sur notre bande claire. Chrome peint le texte
  sélectionné d'une liste ayant le focus avec sa couleur système, sans tenir
  compte de `color`. `-webkit-text-fill-color` garde le texte de marque dans
  tous les états. La bande est teintée de la couleur de coche, et le texte est
  en graisse 600, pour que la sélection se voie (contraste 13:1).

## [2.0.1] — 2026-09-29

### Corrigé
- Le logo et le favicon téléversés étaient introuvables. Les modèles du cœur
  `Image\Logo` et `Image\Favicon` écrasent le dossier de téléversement par un
  chemin écrit en dur, ignorent le `upload_dir` du `system.xml` et ajoutent un
  segment de portée : les fichiers partaient dans `pub/media/logo/default/` et
  `pub/media/favicon/default/` alors que le module les servait depuis
  `pub/media/maxcode/adminbranding/`. Deux tests verrouillent désormais ce choix.
- Le téléversement d'un favicon au format ICO échouait sur « File validation
  failed. Check Image Processing Settings in the Store Configuration. »
  L'uploader du cœur fait ouvrir toute image reconnue par l'adaptateur d'image
  configuré, et GD — l'adaptateur par défaut — ne sait pas lire l'ICO. Le champ
  reçoit maintenant son propre uploader, qui vérifie la structure du fichier
  (l'ICONDIR) au lieu de l'ouvrir. Les autres téléversements du site gardent le
  chemin de validation du cœur.

### À faire après la mise à jour
- Re-téléverser le logo et le favicon. Les valeurs déjà enregistrées désignent
  l'ancien emplacement et resteraient cassées : le correctif ne déplace pas les
  fichiers existants.

## [2.0.0] — 2026-09-17

### Ajouté
- Habillage complet de l'administration : boutons, bordures, séparateurs, rayons.
- Favicon de l'administration configurable.
- Logo appliqué à l'en-tête de l'administration, en plus de la page de connexion.
- Crédit de l'éditeur en pied de page.
- Contrat de variables CSS documenté, permettant à un module tiers de reprendre la main.
- Traductions embarquées : `i18n/en_US.csv` et `i18n/fr_FR.csv`. Les chaînes source du module sont en anglais.

### Modifié
- Le logo passe par un ViewModel : plus d'appel à l'ObjectManager dans le template.
- Le texte alternatif du logo devient configurable au lieu d'être écrit en dur.

### Supprimé
- `Block/Admin/LoginLogo.php`, jamais utilisé.
- `view/adminhtml/layout/admin_login.xml` et `view/adminhtml/templates/login/logo.phtml`,
  remplacés par une surcharge unique du bloc `logo` qui couvre la connexion et l'en-tête.

## [1.0.0]
- Logo de la page de connexion, repris du logo du site.
