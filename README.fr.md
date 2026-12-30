<div align="center">

[English](README.md) · **Français**

# Maxcode Admin Branding pour Magento 2

**Une administration Magento 2 propre et moderne : gratuite, sans surcharge de template, et qui se désinstalle sans laisser de trace.**

![Licence : CLUF gratuit](https://img.shields.io/badge/licence-CLUF%20gratuit-1E4FA3)
![Magento 2.4](https://img.shields.io/badge/Magento-2.4.x-F26322)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777BB4)
![Packagist](https://img.shields.io/packagist/v/maxcode/module-admin-branding?color=0F1E4D)

![Grille produits avec Maxcode Admin Branding](docs/images/admin-products.png)

</div>

## Avant / après

La même grille de produits, dans l'administration Magento d'origine et avec le module.

| Magento d'origine | Avec Maxcode Admin Branding |
|---|---|
| ![Magento d'origine](docs/images/before-magento.png) | ![Avec le module](docs/images/admin-products.png) |

## Ce que fait le module

- **Un thème complet pour le back-office :** en-tête, menu, grilles, formulaires, boutons, messages et panneaux latéraux, sur une palette sobre (bleu nuit, orange, fond crème).
- **Une page de connexion soignée :** carte centrée avec un liseré, votre logo, fond sombre.
- **Votre logo et votre favicon** dans l'administration, réglés depuis la configuration (le favicon accepte les fichiers ICO, que Magento refuse normalement).
- **Aucune surcharge de template, aucune `preference`, aucun plugin :** une feuille de style et trois petits blocs de layout. Désactivez le module et vous retrouvez l'administration Magento d'origine.
- **Une lisibilité soignée,** jusque dans les cas limites : options sélectionnées, champs désactivés, cases à cocher.
- **Traduit** en anglais et en français.

| Page de connexion | Tableau de bord |
|---|---|
| ![Page de connexion](docs/images/admin-login.png) | ![Tableau de bord](docs/images/admin-dashboard.png) |

| Fiche produit | Logo et favicon |
|---|---|
| ![Fiche produit](docs/images/admin-product-form.png) | ![Réglages du logo et du favicon](docs/images/config-logo-favicon.png) |

Réglages : **Stores > Configuration > Maxcode by eBusiness360.fr > Thème Administration**.

## Installation

```bash
bin/magento maintenance:enable
composer require "maxcode/module-admin-branding:*"
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy fr_FR en_US
bin/magento cache:flush
bin/magento maintenance:disable
```

- **Mise à jour** : les mêmes commandes, avec `composer update "maxcode/*"` à la place de la ligne `composer require`.
- Remplacez `fr_FR en_US` par les langues de votre boutique et de son administration.
- Mode développeur : sautez `setup:di:compile` et `setup:static-content:deploy`.

Prérequis : Magento Open Source ou Adobe Commerce 2.4.x, PHP 8.2 ou supérieur.

---

## Aller plus loin avec Admin Branding **PRO**

Le module gratuit donne à votre administration le thème Maxcode. **PRO** le rend **vôtre**, depuis l'écran de configuration, sans écrire une ligne de code.

| Fonction | Gratuit | PRO |
|---|:---:|:---:|
| Thème Maxcode du back-office | ✓ | ✓ |
| Page de connexion stylée, logo et favicon | ✓ | ✓ |
| **Vos couleurs** : 13 réglages, de l'en-tête aux messages d'erreur | | ✓ |
| **Formes** : style Maxcode, Magento d'origine, ou rayons et bordures personnalisés | | ✓ |
| **Police Google Fonts** choisie avec aperçu en direct | | ✓ |
| **Page de maintenance** à vos couleurs, dans la langue de chaque vue de magasin | | ✓ |
| Masquer la mention de l'éditeur en pied de page | | ✓ |

### Vos couleurs, votre police, vos formes

Le même back-office, avec une palette, une police et des formes réglées en quelques clics :

| Grille produits | Page de connexion |
|---|---|
| ![Administration aux couleurs de la marque](docs/images/pro-products.png) | ![Page de connexion aux couleurs de la marque](docs/images/pro-login.png) |

| Couleurs | Formes | Police avec aperçu |
|---|---|---|
| ![Réglages des couleurs](docs/images/pro-config-colors.png) | ![Réglages des formes](docs/images/pro-config-shapes.png) | ![Choix de la police](docs/images/pro-config-typography.png) |

### Une page de maintenance qui rassure vos clients

Pendant `bin/magento maintenance:enable`, Magento affiche une page nue. PRO la remplace par une page aux couleurs de votre administration :
- votre logo ;
- un message dans la langue de la vue de magasin, modifiable par vue ;
- vos coordonnées ;
- une mise en page propre sur mobile.

La page est générée à l'avance. En maintenance, rien ne dépend de Magento.

| Ordinateur | Mobile |
|---|---|
| ![Page de maintenance sur ordinateur](docs/images/pro-maintenance-desktop.png) | <img src="docs/images/pro-maintenance-mobile.png" alt="Page de maintenance sur mobile" width="260"> |

![Réglages de la page de maintenance](docs/images/pro-config-maintenance.png)

<div align="center">

### [→ Obtenir Admin Branding PRO](https://www.ebusiness360.fr/contact/)

S'installe par-dessus le module gratuit, avec Composer. Contactez-nous pour un devis.

</div>

---

## Pour les développeurs : le contrat des variables CSS

Ce module n'écrit **jamais** `:root { --mx-admin-*: … }`. Chaque règle de
`view/adminhtml/web/css/admin-theme.css` lit sa variable avec une valeur de repli :

```css
background: var(--mx-admin-accent, #0F1E4D);
```

Un module tiers — `Maxcode_AdminBrandingPro` ou un autre — prend la main en définissant ces
variables dans le `<head>` de l'administration. Une variable définie l'emporte toujours sur
un repli, quel que soit l'ordre de chargement.

Ces noms forment une interface publique : ils ne changent pas sans changement de version majeure.

### Couleurs

| Variable | Repli | Rôle |
|---|---|---|
| `--mx-admin-accent` | `#0F1E4D` | fond des boutons principaux |
| `--mx-admin-accent-hover` | `#0B1426` | survol de l'accent |
| `--mx-admin-on-accent` | *(voir plus bas)* | texte sur le fond d'accent : libellés des boutons principaux. **Non définie par défaut** : retombe sur `--mx-admin-header-text`, puis `#FFFFFF`. |
| `--mx-admin-header-bg` | `#0B1426` | fond de la barre d'en-tête, des panneaux du menu latéral et des **en-têtes de grille** |
| `--mx-admin-header-text` | `#FFFFFF` | texte sur `--mx-admin-header-bg` : en-tête, menu, en-têtes de grille. Sert aussi de repli à `--mx-admin-on-accent` et `--mx-admin-on-check`. |
| `--mx-admin-menu-bg` | `#0F1E4D` | menu latéral |
| `--mx-admin-menu-active` | `#F26322` | entrée de menu active |
| `--mx-admin-page-bg` | `#FAF8F4` | fond de page |
| `--mx-admin-login-bg` | `#0B1426` | fond de la page de connexion, derrière la carte |
| `--mx-admin-login-frame` | `#F26322` | liseré de la carte de connexion et titre « Bienvenue… » |
| `--mx-admin-surface-muted` | `#F4F0E8` | surfaces secondaires (navigation de la configuration, barres d'outils des grilles, en-têtes de fenêtres modales) |
| `--mx-admin-surface-alt` | `#F3F6FC` | lignes alternées des grilles (bleu très clair) |
| `--mx-admin-menu-label` | `#8891A8` | titres des groupes de sous-menu |
| `--mx-admin-submenu-link` | `#D7DCE8` | entrées de sous-menu |
| `--mx-admin-text` | `#0F1E4D` | couleur de texte générale, posée sur `body` et héritée par tout ce qui n'a pas la sienne |
| `--mx-admin-check` | `#1E4FA3` | fond d'une case cochée |
| `--mx-admin-on-check` | *(voir plus bas)* | coche sur `--mx-admin-check`. **Non définie par défaut** : retombe sur `--mx-admin-header-text`, puis `#FFFFFF`. |
| `--mx-admin-link` | `#1E4FA3` | liens |
| `--mx-admin-success` | `#79A22E` | succès |
| `--mx-admin-success-bg` | `#EDF7EC` | fond d'un message de succès |
| `--mx-admin-success-border` | `#CFE6C2` | bordure d'un message de succès |
| `--mx-admin-success-text` | `#3F6B12` | texte d'un badge de succès |
| `--mx-admin-warning` | `#F26322` | avertissement |
| `--mx-admin-warning-bg` | `#FDF4E7` | fond d'un message d'avertissement |
| `--mx-admin-warning-border` | `#F0DCC0` | bordure d'un message d'avertissement |
| `--mx-admin-warning-text` | `#8A3410` | texte sur un fond d'avertissement |
| `--mx-admin-error` | `#E22626` | erreur |
| `--mx-admin-error-bg` | `#FBEDED` | fond d'un message d'erreur |
| `--mx-admin-error-border` | `#EFC9C9` | bordure d'un message d'erreur |
| `--mx-admin-error-text` | `#A31A1A` | texte d'un badge d'erreur |

#### Les deux variables « on » : `--mx-admin-on-accent` et `--mx-admin-on-check`

Ce sont les deux seules du tableau **sans** repli littéral : elles retombent sur une autre variable.

```css
color: var(--mx-admin-on-accent, var(--mx-admin-header-text, #FFFFFF));
```

Aucune règle de ce module ne les définit. Tant qu'un module tiers ne les pose pas, elles se comportent
exactement comme `--mx-admin-header-text` — volontairement, c'est pourquoi leur ajout n'a rien changé à l'écran.

Elles existent parce que ces deux textes ne reposent **pas** sur le fond de l'en-tête : le libellé d'un
bouton principal repose sur `--mx-admin-accent`, la coche d'une case sur `--mx-admin-check`. Qui repeint
l'un de ces fonds peut maintenant corriger le texte correspondant sans toucher à l'en-tête, et éclaircir
l'en-tête n'assombrit plus tous les libellés de boutons principaux de l'administration.

### Formes

| Variable | Repli | Rôle |
|---|---|---|
| `--mx-admin-radius-control` | `10px` | boutons, champs, listes |
| `--mx-admin-radius-surface` | `12px` | conteneurs, cartes |
| `--mx-admin-radius-pill` | `999px` | boutons d'action principaux |
| `--mx-admin-border-width` | `1px` | bordures des conteneurs |
| `--mx-admin-border-width-field` | `1.5px` | bordures des champs |
| `--mx-admin-border-color` | `#E5E2DC` | bordures |
| `--mx-admin-border-color-soft` | `#F0EDE7` | séparateurs |
| `--mx-admin-surface` | `#FFFFFF` | fond des conteneurs |
| `--mx-admin-shadow` | `none` | ombres |
| `--mx-admin-grid-head-pad` | `1.4rem` | marge verticale des en-têtes de grille. La position de la case « tout sélectionner » des anciennes grilles en est calculée : la modifier déplace les deux ensemble. |

### Typographie

Ces trois variables sont les leviers les plus globaux du module : elles s'appliquent à `body`, donc par
héritage à **tout** le back-office, écrans des extensions tierces compris.

| Variable | Repli | Rôle |
|---|---|---|
| `--mx-admin-font` | `'Open Sans', 'Helvetica Neue', Helvetica, Arial, sans-serif` | famille de police. Le repli est la pile du thème d'administration lui-même : rien ne change tant qu'on ne la redéfinit pas. |
| `--mx-admin-font-weight` | `600` | graisse du texte courant |
| `--mx-admin-font-weight-strong` | `700` | graisse des libellés et des titres |

**Magento ne livre Open Sans qu'en 300, 400, 600 et 700.** Toute autre valeur fait retomber le navigateur
sur la graisse la plus proche, sans effet visible.

---

## Licence et éditeur

Module gratuit distribué sous le [contrat de licence utilisateur final](LICENSE) de Maxcode
(gratuit, propriétaire). Édité par [eBusiness360](https://www.ebusiness360.fr/) — Maxime Lesguillier
aka Maxcode.

*Les captures d'écran viennent d'une boutique réelle : logos, noms de produits, prix et coordonnées
sont volontairement masqués.*
