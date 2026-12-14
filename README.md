# Fitstart — Étude de cas UI/UX d'une application de fitness

Conception de **Fitstart**, une application de fitness pour les débutants qui ne savent pas par où commencer :
recherche, parcours, prototype interactif, système de design et identité visuelle.

**[Voir l'étude de cas et le prototype interactif](https://fahd2001.github.io/fitstart-design/)** : le téléphone de
la page fonctionne (choix de l'objectif, séance guidée avec minuteur de repos, suivi des repas).

![Adobe Illustrator](https://img.shields.io/badge/Adobe%20Illustrator-logo-FF9A00?logo=adobeillustrator&logoColor=white)
![Adobe XD](https://img.shields.io/badge/Adobe%20XD-maquette-FF61F6?logo=adobexd&logoColor=white)
![HTML/CSS](https://img.shields.io/badge/HTML%2FCSS-prototype-E34F26?logo=html5&logoColor=white)

![Étude de cas Fitstart](assets/case-study-hero.webp)

> Projet individuel. Version 1 : cours de design d'interface, automne 2025. Version 2 : refonte, décembre 2026.

## Le problème

Les débutants en fitness sont noyés sous l'information. Ils copient des programmes trop durs, mangent sans lien avec
leur objectif, exécutent mal les mouvements, se blessent ou se découragent.

Fitstart part d'un constat : un débutant n'a pas besoin de plus de contenu, mais de savoir **quoi faire aujourd'hui**,
et comment le faire correctement.

## Trois principes de conception

- **Une seule chose à faire** : l'accueil montre la séance du jour, pas un catalogue d'exercices.
- **Montrer le geste** : chaque exercice donne trois repères de posture, lisibles entre deux séries.
- **Encourager, jamais culpabiliser** : une séance manquée ne remet pas le compteur à zéro.

## Les écrans

![Accueil, séance guidée, nutrition et progrès](assets/screens.webp)

| Écran | Décision de conception |
|---|---|
| Questionnaire | Deux questions par écran au maximum ; poids et mensurations demandés plus tard |
| Accueil | La séance du jour en carte sombre : l'action à faire est l'élément le plus contrasté |
| Séance guidée | Boutons de 48 px minimum, repos lancé automatiquement, bouton bloqué pendant le repos |
| Nutrition | Les protéines d'abord, le seul chiffre décisif pour l'objectif « muscle » |
| Progrès | La force qui augmente, plus motivante que le poids sur la balance |

## Système de design

- **Couleurs à rôle unique** : noir « fonte » pour l'action, orange « effort » pour l'entraînement, vert « feuille »
  pour la nutrition, bleu « élan » pour les progrès. Tous les contrastes sont vérifiés (WCAG) : l'orange ne porte
  jamais de texte blanc (3,1 : 1), seulement du noir (5,9 : 1).
- **Une seule police, Archivo**, aux largeurs variables : étroite pour les titres (comme le lettrage du logo
  d'origine), normale pour la lecture.
- **Composants** : boutons, suivi des séries, minuteur de repos, anneau de régularité.

## Le logo, avant et après

| Version 1 (2025) | Version 2 (2026) |
|---|---|
| <img src="assets/logo-fitstart.png" width="200" alt="Logo d'origine : kettlebell avec feuille et bodybuilder"> | <img src="case-study/logo-v2.svg" width="170" alt="Nouveau symbole : kettlebell et feuille orange"> |

La version 1 réunissait déjà la nutrition (la feuille) et l'entraînement (l'athlète) dans un kettlebell. La version 2
garde l'idée et retire le bodybuilder : il disparaissait sous 32 px, et sa silhouette très musclée pouvait intimider
des débutants. Deux formes suffisent maintenant, lisibles jusqu'à 16 px en icône d'application.

## Importer dans Figma

La page [`figma.html`](https://fahd2001.github.io/fitstart-design/figma.html) présente les cinq écrans en cadres de
390 × 844, avec le système de design et le logo. Pour l'ouvrir dans Figma en calques modifiables : plugin
**html.to.design** → onglet « URL » → coller `https://fahd2001.github.io/fitstart-design/figma.html` → largeur 2400 px.

Une fois importé, le fichier Figma a été organisé comme un vrai fichier de travail :

- **Composants et variantes** : Bouton (principal, secondaire), Série (faite, en cours, à faire), Anneau de progression,
  Barre de navigation (une variante par onglet actif). Les écrans utilisent des instances de ces composants.
- **Styles** : la palette nommée (Fonte, Papier, Effort, Feuille, Élan…) et une échelle de 13 styles de texte.
- **Prototype** : flux « Parcours débutant » au format iPhone 14, du questionnaire à l'accueil, à la séance et aux
  progrès, avec navigation par la barre d'onglets.
- **Calques nommés** selon leur rôle (Carte, Surtitre, Valeur…), et non selon le HTML d'origine.

Le rangement du fichier Figma a été fait avec l'aide de Claude (IA), par l'API de plugins de Figma.

## Fichiers

- `case-study/` : l'étude de cas et le prototype (HTML, CSS et JavaScript, sans dépendance)
- `case-study/logo-v2.svg`, `case-study/logo-icon.svg` : le nouveau symbole et l'icône d'application
- `sources/fitstart-logo.ai` : le logo d'origine (Illustrator)

## Crédits

Version 1 : recherche, logo dans Illustrator et maquette dans Adobe XD, par Fahd Mammou. Version 2 : refonte de
l'interface, système de design et prototype en HTML/CSS, réalisés avec l'assistance de l'IA (Claude, d'Anthropic).
Police Archivo sous licence SIL Open Font.
