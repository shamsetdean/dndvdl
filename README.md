<div align="center">

<img src="assets/readme-banner.svg" alt="DNDVDL-MAP - La baie informatique, lisible" width="100%" />

<p>
  <a href="https://shamsetdean.github.io/dndvdl-presentation/"><img src="https://img.shields.io/badge/Pr%C3%A9sentation-voir_la_page-2c5cc5?style=flat-square" alt="Page de présentation" /></a>
  <img src="https://img.shields.io/badge/Acc%C3%A8s-sur_validation-0f1c2e?style=flat-square" alt="Accès sur validation" />
  <img src="https://img.shields.io/badge/Usage-interne-0f1c2e?style=flat-square" alt="Usage interne" />
</p>

**La baie informatique, lisible par ceux qui y ont droit. Les données, gardées par vous.**

</div>

## Présentation

Un câble débranché, et personne ne sait où il menait. DNDVDL-MAP dessine chaque port, chaque câble et chaque bureau d'une baie informatique, pour qu'elle se lise d'un coup d'œil.

C'est un outil privé : l'accès se fait sur demande, après validation par un administrateur.

## Le principe : le contenant est en ligne, le contenu jamais

| Où | Rôle | Ce qui s'y trouve |
|:--|:--|:--|
| GitHub Pages | Le contenant | Le code de l'application, identique pour tous. Aucune donnée d'infrastructure |
| Supabase | Les comptes | E-mail, statut et rôle. Aucune baie, aucun port |
| L'appareil | Le contenu | Le fichier de la baie, importé et exporté à la main. Jamais envoyé en ligne |

## Fonctionnalités

- **Lire** la baie telle qu'elle est câblée : bandeaux de brassage, switchs, tiroirs, NAS, onduleur.
- **Suivre** un câble d'un clic, du port jusqu'au switch, avec sa fiche (bureau, prise murale, ports).
- **Valider** chaque demande d'accès avant toute ouverture.
- **Consulter** en lecture seule, sous un filigrane nominatif horodaté.

## Moyens utilisés

- **Frontend** : HTML, CSS et JavaScript, sans dépendance de build.
- **Authentification** : Supabase Auth (e-mail et mot de passe), table `profiles` avec statut (`pending`, `approved`, `refused`) et rôle (`admin`, `editeur`, `lecteur`), RLS activée.
- **Données métier** : fichier JSON local, importé et exporté manuellement, jamais stocké en base.
- **Icônes** : Lucide, intégrées en SVG.
- **QR code** : généré sur l'appareil, sans appel réseau.
- **Hébergement** : GitHub Pages.

## Licence

© 2026 Anthropotech Lab — Tous droits réservés. Voir [LICENSE](LICENSE) et [DISCLAIMER.md](DISCLAIMER.md).

Application développée pour un usage interne et privé. Toute reproduction, diffusion ou réutilisation, en tout ou partie, est interdite sans autorisation écrite préalable.

---

<p align="center"><sub>Un projet <a href="https://shamsetdean.github.io/anthropotechlab/">Anthropotech Lab</a> · Si DNDVDL-MAP vous plaît, une étoile sur ce dépôt aide à le faire connaître.</sub></p>
