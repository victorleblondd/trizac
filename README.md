# Trizac — proposition de nouveau site pour la commune

Proposition de nouveau site pour la commune de Trizac (Cantal, 15400), sur le modèle du site de
[Saint-Bonnet-de-Condat](https://saint-bonnet-de-condat.fr/), publiée avec GitHub Pages :
https://victorleblondd.github.io/trizac/

La commune a déjà un site officiel, [trizac.fr](https://www.trizac.fr/). Tant que la mairie n'a pas adopté
la proposition (`proposition: true` dans `_config.yml`), chaque page affiche un bandeau « Proposition de nouveau
site » qui renvoie vers le site officiel actuel (`site_officiel_actuel`), le site n'est pas référencé par les
moteurs de recherche et les mentions légales sont au nom de l'auteur de la proposition.

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Sources des contenus

- Les informations publiées par la mairie (relevées les 29 et 30 décembre 2026) : avis, affichage légal, convocations et procès-verbaux du conseil, coordonnées, services de santé, commerces, producteurs, entreprises ; l'annuaire de l'administration Service-Public (fiche modifiée le 27 octobre 2026) : coordonnées et horaires.
- Le site actuel de la commune (trizac.fr) : services de la mairie, agence postale, bois de chauffage, déchets, commerces et artisans, productions locales, associations, salle polyvalente, sapeurs-pompiers, gîtes communaux, fiches des sept randonnées, géocaching, histoire, légendes, flore et faune, arrêtés de 2023. La devise « Terre vivante & terre de légendes » est celle de la commune.
- Le Répertoire national des élus (consulté le 29 décembre 2026) : le conseil municipal élu le 15 mars 2026 et les délégués au conseil communautaire ; la base nationale des intercommunalités (Banatic) : les groupements dont la commune est membre ; le Journal officiel : les associations.
- L'Insee (population municipale 2025 et recensements depuis 1968), l'API Découpage administratif (superficie), l'IGN (altitudes : 625 à 1 281 m d'après la commune, recoupées avec le modèle numérique de terrain) et Wikipédia (communes voisines, nom occitan).
- Le ministère de la Culture : église Saint-Beauzire (Mérimée, PA00093706), site de Cotteughes (PA00093705), vitraux, retables et chapelles (base Palissy).
- Émile Amé, *Dictionnaire topographique du département du Cantal*, 1897, article « Trizac ».
- Le contrôle sanitaire de l'eau (ministère de la Santé, base Hub'Eau) et VigiEau (sécheresse), consultés le 29 décembre 2026.
- La communauté de communes du Pays Gentiane (France Services, déchetterie, transport à la demande), la Région Auvergne-Rhône-Alpes (car C33), l'annuaire de l'éducation (école et collège), Service-Public (gendarmerie), Auvergne Numérique (fibre), l'office de tourisme Destination Haut Cantal (bureau de Riom-ès-Montagnes), le camping Le Pioulat (dates d'ouverture) et *Réussir – Agriculture Massif central* (la Fromagerie).

## À confirmer avec la mairie

- **Adresse de la mairie** : 1 place de la Mairie d'après la mairie, Service-Public et trizac.fr ; l'avis de vente d'herbe du 18 novembre 2026 indique « 15, place de la mairie ». Son texte est repris tel quel.
- **Téléphone du maire** : le site reprend le numéro de l'avis du 22 décembre 2026 (06 30 85 41 56) ; la page « Les services de la mairie » de trizac.fr en affiche un autre.
- **Conteneurs de tri** : parking du nouveau cimetière et rue des Tiolets d'après les informations de la mairie ; rue du Forail et rue du Champcourt d'après trizac.fr.
- **France Services** : la permanence du troisième vendredi, à l'agence postale, a été annulée en décembre 2026 ; sa reprise en janvier n'était pas annoncée le 29 décembre.
- **Date d'un avis** : le repas des aînés est daté du 26 novembre, jour où son affiche a été mise en ligne.
- **Défibrillateurs** : indiquer leur mise en service, prévue en janvier 2027 (`vie-pratique.html`, `#defibrillateurs`).
- **Église** : « pour la plus grande partie » du XII<sup>e</sup> siècle d'après le ministère de la Culture, commencée à la fin du XI<sup>e</sup> d'après trizac.fr ; les retables latéraux sont datés de 1738 par trizac.fr, du deuxième quart ou du courant du XVIII<sup>e</sup> siècle par la base Palissy : le site écrit « XVIII<sup>e</sup> siècle ».
- **Associations** : l'Association trizacoise pour la promotion du Cantal Salers, encore citée par trizac.fr, a été dissoute (Journal officiel du 27 janvier 2026) ; elle ne figure pas ici.
- **Syndicat de cylindrage** : le conseil du 18 novembre 2026 devait se prononcer sur sa poursuite ou sa dissolution.
- **Arrêté AR_031_2026** : à l'article 6, le nom de l'application mobile est remplacé par « [de la commune] » ; le reste du texte est repris tel quel.
- **Commerces, artisans, producteurs** : horaires et téléphones, à faire relire par chacun.
- **Gîtes communaux** : tarifs et dates 2027.
- **Photos** : elles datent de 2011 ; des vues récentes prises par la commune les remplaceraient avantageusement.

## Ajouter un avis « Infos & Alertes »

1. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème (`eau`, `travaux` ou `vie`), titre, résumé, et le texte de l'avis.
2. Si l'avis est une affiche : déposer le PDF dans le dossier `documents/infos-alertes/`, nommé
   `AAAA-MM-JJ-sujet-court.pdf` (sans accents ni espaces), indiquer son nom dans le champ `pdf`
   et recopier toutes ses informations dans le champ `texte`.
3. Si l'avis n'est plus utile après une date (réunion, fermeture), l'indiquer dans le champ `fin`.

L'avis apparaît alors sur la page Infos & Alertes. L'accueil montre les trois plus récents, sans ceux dont
la date `fin` est passée. Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`).

**Affiche ou photo disponible en ligne :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`). Le mode d'emploi complet (plusieurs pages, zone masquée, photo
réduite, plaque d'immatriculation rendue illisible) est en tête du fichier.
Les affiches où figurent des personnes restent en texte, sans PDF.

## Ajouter une séance du conseil municipal

Ouvrir `_data/elus.yml` et ajouter la séance **en tête de la liste `seances`** (modèle dans le fichier) : date,
date affichée et points de l'ordre du jour. Les points qui concernent une situation individuelle (un agent,
un habitant) ne sont pas repris. Les séances apparaissent sur la page Conseil municipal
(`/conseil-municipal/#seances`).

## Ajouter un rendez-vous à l'agenda

Ouvrir `_data/agenda.yml` et ajouter le rendez-vous à sa place, dans l'ordre chronologique : date, date de fin
(facultative), date affichée, heure, titre, détail, lieu et lien (facultatifs). Quand il n'y en a plus aucun,
remplacer toute la liste par `[]`. Les six prochains rendez-vous s'affichent sur l'accueil (la rubrique n'apparaît
que s'il y en a), tous sur la page Vie locale ; un rendez-vous passé disparaît tout seul le lendemain.

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (ou ajouter son adresse dans `outils/fichiers-a-recuperer.txt`). Le PDF est facultatif si le texte est complet.
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date du document, type (`compte-rendu`, `deliberation`, `proces-verbal`, `convocation`, `arrete-municipal`,
   `arrete-prefectoral`, `avis` ou `divers`), numéro (facultatif), titre, résumé, nom du PDF, et le texte.

Les années proposées dans le filtre se règlent dans le même fichier (`annees`). Un document numéroté a son
adresse directe : `/affichage-legal/#ar-037-2026` ; sinon, le champ `ancre` en donne une.
Un arrêté temporaire se retire de la liste quand il n'est plus en vigueur.

## Commerces

Les commerces de la page Vie locale sont dans `_data/commerces.yml` : type, nom, adresse, téléphone, horaires,
précision et site internet. Les producteurs, les artisans et les associations sont dans `vie-locale.html`.

## Photos de l'accueil

L'accueil fait défiler trois photos (`index.html`, section `heros`) : la place de la Mairie, l'église
Saint-Beauzire et une maison ancienne. La légende affichée est dans le champ `data-legende` de chaque photo ;
le cadrage se règle dans `assets/css/site.css` (`.heros-diapo--…`).
Le défilement s'arrête avec le bouton pause, au survol, et d'office si le visiteur a demandé moins d'animations.

## Sécheresse

Les encadrés « Sécheresse » (pages Infos & Alertes et Vie pratique) se règlent dans `_data/secheresse.yml` :
`actif: true` avec le niveau et l'arrêté en vigueur (d'après vigieau.gouv.fr), `actif: false` quand il n'y a pas de
restriction (situation au 29 décembre 2026).

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.0.0.md`) : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, courriel, horaires de la mairie, agence postale | `_data/mairie.yml` |
| Maire, adjoints, conseillers, commissions, séances du conseil | `_data/elus.yml` |
| Rendez-vous | `_data/agenda.yml` |
| Commerces | `_data/commerces.yml` |
| Menu principal | `_data/navigation.yml` |
| Bandeau d'annonce temporaire de l'accueil et de la page Mairie (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Encadrés « Sécheresse » (afficher ou masquer, niveau, arrêté) | `_data/secheresse.yml` |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` (augmenter le numéro `?v=` dans `_includes/head.html` à chaque changement) |
| Proposition / site adopté par la commune | `_config.yml` (`proposition`) |

Après les fêtes, deux notes datées sont à retirer : la fermeture de l'agence postale (`mairie.html`) et celle de la
salle des fêtes (`vie-locale.html` et `vie-pratique.html`).

## Le jour où la mairie adopte le site

1. Dans `_config.yml`, passer `proposition` à `false` (le bandeau disparaît, le site devient référençable
   et les mentions légales passent au nom de la commune).
2. Avec le nom de domaine de la commune (trizac.fr) ou un autre : ajouter un fichier `CNAME` contenant le domaine,
   mettre `url` sur `https://le-domaine.fr` et `baseurl` sur `""`, puis configurer la zone DNS (comme pour
   Saint-Bonnet-de-Condat).
3. Les fiches des randonnées, le géocaching et la réservation des gîtes sont encore des liens vers trizac.fr :
   reprendre ces fichiers avant de fermer l'ancien site.

## Organisation

- `_layouts/` : gabarits communs des pages
- `_includes/` : éléments réutilisés (avis, agenda, horaires, icônes, liens, dates en français)
- `assets/images/` : photos (place de la Mairie, église Saint-Beauzire), blason du Cantal
- `documents/infos-alertes/` : avis en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF

## Crédits

- Photographies de Trizac : Morio60, 2 août 2011, Flickr, via Wikimedia Commons, licence CC BY-SA 2.0, images réduites ; sur les trois vues de la place, les plaques d'immatriculation et les visages ont été rendus illisibles :
  [place de la Mairie](https://commons.wikimedia.org/wiki/File:Trizac_(Cantal)_-_7168281807.jpg),
  [église Saint-Beauzire](https://commons.wikimedia.org/wiki/File:Trizac_(Cantal)_-_L%27%C3%A9glise_Saint-Beauzire.jpg),
  [maison ancienne et fontaine](https://commons.wikimedia.org/wiki/File:Trizac_(Cantal)_-_7168281027.jpg),
  [église et fontaine](https://commons.wikimedia.org/wiki/File:Trizac_(Cantal).jpg),
  [retables](https://commons.wikimedia.org/wiki/File:Trizac_(Cantal)_-_L%27%C3%A9glise_Saint-Beauzire_-_7353495132.jpg).
- Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.
