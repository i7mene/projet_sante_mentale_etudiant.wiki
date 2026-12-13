<html>
<body>
<!--StartFragment--><h1><span>Santé mentale et vie étudiante</span></h1><p><span>Bienvenue sur le Wiki du projet </span><strong><span>Santé mentale et vie étudiante on a aussi un pdf ou vous allez retrouver pleins de maquettes</span></strong><span>, réalisé dans le cadre du Master 2 Data Science à l'Université Claude Bernard Lyon 1, pour l'année universitaire 2026–2027.</span></p><h2><span>Présentation</span></h2><p><span>Ce projet porte sur l'exploration des facteurs associés à la santé mentale et au bien-être des étudiants.</span></p><p><span>À travers un tableau de bord interactif développé avec D3.js, nous cherchons à comprendre les relations entre plusieurs dimensions de la vie étudiante : le stress, le sommeil, l'alimentation, la situation financière, l'environnement social et le parcours universitaire.</span></p><p><span>Le projet repose sur deux sources de données complémentaires :</span></p><ul><li><p><span>Un questionnaire anonyme réalisé et diffusé par notre groupe.</span></p></li><li><p><span>Un jeu de données existant provenant de Kaggle.</span></p></li></ul><h2><span>Objectifs du projet</span></h2><p><span>Le tableau de bord vise à permettre aux utilisateurs de :</span></p><ul><li><p><span>Identifier les facteurs de vie les plus fréquemment associés à un stress élevé.</span></p></li><li><p><span>Explorer les relations entre santé mentale, concentration, motivation et parcours universitaire.</span></p></li><li><p><span>Comparer différents profils d'étudiants selon leurs conditions de vie et leur environnement social.</span></p></li></ul><h2><span>Informations générales</span></h2>
Élément | Description
-- | --
Projet | Santé mentale et vie étudiante
Formation | Master 2 Data Science
Établissement | Université Claude Bernard Lyon 1
Année | 2026–2027
Membres | Bouchefa Kheira Dalia et Ikhlef Imene
Technologie principale | D3.js

<h2><span>Sessions de travail</span></h2><p><span>Des sessions régulières sont prévues en dehors des séances de cours :</span></p><ul><li><p><span>Une session hebdomadaire pour faire le point sur l'avancement.</span></p></li><li><p><span>Des sessions supplémentaires dédiées au développement et à la conception.</span></p></li><li><p><span>Des réunions de préparation avant la soutenance.</span></p></li></ul><h2><span>Gestion du projet</span></h2><p><span>GitHub constitue l'espace central de gestion du code et de collaboration.</span></p><p><span>Il permet de partager les modifications, de conserver l'historique du développement et de suivre les différentes étapes du projet.</span></p><div><hr></div><h1><span>Confidentialité et limites</span></h1><h2><span>Protection des données</span></h2><p><span>La santé mentale est un sujet sensible. Les données collectées peuvent contenir des informations personnelles.</span></p><p><span>Nous accordons donc une attention particulière à la confidentialité et à l'anonymat des répondants.</span></p><p><span>Les précautions suivantes sont appliquées :</span></p><ul><li><p><span>Les réponses au questionnaire sont anonymes.</span></p></li><li><p><span>Seuls des résultats agrégés sont présentés.</span></p></li><li><p><span>Les effectifs inférieurs à 5 sont masqués ou regroupés.</span></p></li><li><p><span>Les questions sensibles restent facultatives.</span></p></li><li><p><span>Les résultats ne sont pas utilisés pour établir des diagnostics médicaux.</span></p></li></ul><h2><span>Variables sensibles</span></h2><p><span>Les questions portant notamment sur le harcèlement, la consultation psychologique et les pensées suicidaires nécessitent une attention particulière.</span></p><p><span>Elles restent facultatives et ne sont présentées qu'en résultats agrégés, sans croisements fins.</span></p><p><span>Une note orientant vers des ressources d'aide est également prévue dans l'interface.</span></p><h2><span>Limites de l'échantillon</span></h2><p><span>Notre questionnaire repose sur 55 réponses.</span></p><p><span>Plusieurs limites doivent être prises en compte :</span></p><ul><li><p><span>Une forte représentation des femmes (78,2 %).</span></p></li><li><p><span>Une concentration des répondants dans certains domaines, notamment la santé.</span></p></li><li><p><span>Une population majoritairement âgée de 18 à 25 ans.</span></p></li><li><p><span>Un contexte géographique et institutionnel non enregistré dans le questionnaire.</span></p></li><li><p><span>Certaines catégories sont très peu représentées.</span></p></li></ul><p><span>Ces caractéristiques limitent la possibilité de généraliser les résultats à l'ensemble des étudiants.</span></p><h2><span>Limites méthodologiques</span></h2><p><span>Les réponses sont déclaratives et reposent sur la perception personnelle des participants.</span></p><p><span>Les résultats permettent d'explorer des associations entre les variables, mais ne permettent pas de démontrer qu'un facteur provoque directement une dégradation de la santé mentale.</span></p><p><span>Les comparaisons avec les données Kaggle doivent également tenir compte des différences de population, de période et de méthode de collecte.</span></p><h2><span>Ressources d'aide</span></h2><p><span>Le tableau de bord prévoit une orientation vers des ressources d'accompagnement, notamment :</span></p><ul><li><p><span>Les services de santé universitaire.</span></p></li><li><p><span>Les dispositifs de soutien psychologique.</span></p></li><li><p><span>Le numéro national 3114 en France.</span></p></li></ul><div><hr></div><h1><span>Installation et utilisation</span></h1><h2><span>Prérequis</span></h2><p><span>Pour consulter et exécuter le projet, il est nécessaire de disposer :</span></p><ul><li><p><span>D'un navigateur web récent.</span></p></li><li><p><span>De Visual Studio Code ou d'un éditeur de code équivalent.</span></p></li><li><p><span>De l'extension Live Server de Visual Studio Code, recommandée pour le lancement local.</span></p></li></ul><h2><span>Récupération du projet</span></h2><p><span>Cloner le dépôt GitHub :</span></p><pre><code><span>git clone URL_DU_DEPOT</span></code></pre><p><span>Accéder au répertoire du projet :</span></p><pre><code><span>cd NOM_DU_PROJET</span></code></pre><h2><span>Lancement local</span></h2><p><span>Ouvrir le dossier du projet dans Visual Studio Code.</span></p><p><span>Lancer le fichier </span><code><span>index.html</span></code><span> avec l'extension Live Server.</span></p><p><span>Le tableau de bord s'ouvre alors dans le navigateur.</span></p><p><span>L'utilisation d'un serveur local permet notamment de charger correctement les fichiers CSV utilisés par les visualisations.</span></p><h2><span>Exploration du tableau de bord</span></h2><p><span>L'utilisateur peut explorer les différentes visualisations et utiliser les filtres disponibles pour comparer les réponses selon les profils étudiants.</span></p><p><span>Les graphiques permettent de consulter les répartitions et les relations entre les différentes dimensions étudiées.</span></p><h2><span>Publication en ligne</span></h2><p><span>Le projet étant une application web statique, il peut être publié avec GitHub Pages ou GitLab Pages.</span></p><p><span>La publication permet de rendre le tableau de bord accessible directement depuis un navigateur, sans installation locale.</span></p><!--EndFragment-->
</body>
</html># Santé mentale et vie étudiante

Bienvenue sur le Wiki du projet **Santé mentale et vie étudiante**, réalisé dans le cadre du Master 2 Data Science à l'Université Claude Bernard Lyon 1, pour l'année universitaire 2026–2027.

## Présentation

Ce projet porte sur l'exploration des facteurs associés à la santé mentale et au bien-être des étudiants.

À travers un tableau de bord interactif développé avec D3.js, nous cherchons à comprendre les relations entre plusieurs dimensions de la vie étudiante : le stress, le sommeil, l'alimentation, la situation financière, l'environnement social et le parcours universitaire.

Le projet repose sur deux sources de données complémentaires :

- Un questionnaire anonyme réalisé et diffusé par notre groupe.
- Un jeu de données existant provenant de Kaggle.

## Objectifs du projet

Le tableau de bord vise à permettre aux utilisateurs de :

- Identifier les facteurs de vie les plus fréquemment associés à un stress élevé.
- Explorer les relations entre santé mentale, concentration, motivation et parcours universitaire.
- Comparer différents profils d'étudiants selon leurs conditions de vie et leur environnement social.

## Informations générales

| Élément | Description |
|---|---|
| Projet | Santé mentale et vie étudiante |
| Formation | Master 2 Data Science |
| Établissement | Université Claude Bernard Lyon 1 |
| Année | 2026–2027 |
| Membres | Bouchefa Kheira Dalia et Ikhlef Imene |
| Technologie principale | D3.js |

## Navigation

Les différentes pages du Wiki présentent la problématique, les sources de données, leur analyse, les visualisations, les choix techniques, l'organisation du groupe et les précautions méthodologiques.

---

# Problématique et objectifs

## Problématique

La santé mentale représente aujourd'hui un enjeu important dans la vie étudiante.

Plusieurs facteurs peuvent être associés à une dégradation du bien-être psychologique :

- Le stress lié aux études et aux examens.
- Le manque de sommeil.
- Les difficultés financières.
- L'isolement social.
- Les difficultés liées à la conciliation entre études et activité professionnelle.

Ces facteurs peuvent également avoir des répercussions sur la concentration, la motivation et le parcours universitaire.

Notre problématique est donc la suivante :

**Quels facteurs de la vie étudiante sont associés à la santé mentale et quelles relations peut-on observer avec le parcours universitaire ?**

## Public cible

La visualisation s'adresse principalement :

- Aux étudiants souhaitant mieux comprendre les facteurs associés à leur bien-être.
- Aux établissements d'enseignement supérieur.
- Aux services de santé universitaire.
- Aux personnes intéressées par les conditions de vie et la santé mentale des étudiants.

## Tâches principales

### Identifier les facteurs associés à un stress élevé

L'utilisateur compare les niveaux de stress avec plusieurs facteurs :

- Durée et qualité du sommeil.
- Qualité de l'alimentation.
- Situation financière.
- État de santé mentale déclaré.

Le stress est regroupé en trois classes :

- Faible : 1 à 4.
- Modéré : 5 à 7.
- Élevé : 8 à 10.

### Étudier le lien entre santé mentale et parcours universitaire

L'utilisateur explore les relations entre :

- La santé mentale déclarée.
- Les difficultés de concentration.
- Les difficultés de motivation.
- L'impact perçu sur les résultats académiques.

### Comparer les profils d'étudiants

L'utilisateur peut comparer les réponses selon :

- Le genre.
- Le niveau d'études.
- Le domaine de formation.
- L'activité professionnelle en parallèle.

L'âge n'est volontairement pas retenu comme critère principal, car 53 répondants sur 55 ont entre 18 et 25 ans.

## Justification

Ces trois tâches permettent d'aborder progressivement la problématique :

1. Comprendre les facteurs associés au stress.
2. Explorer les conséquences perçues sur les études.
3. Identifier les profils et les conditions de vie concernés.

---

# Sources de données

Notre projet repose sur deux jeux de données complémentaires, exploités séparément.

## Student Mental Health – Kaggle

**Source :** [[Student Mental Health Dataset](https://www.kaggle.com/datasets/shariful07/student-mental-health)](https://www.kaggle.com/datasets/shariful07/student-mental-health)

Ce jeu de données contient des réponses à une enquête sur la santé mentale des étudiants.

Il comprend notamment des informations sur :

- Le profil des étudiants.
- Leur parcours universitaire.
- Leur état psychologique.

### Intérêt

- Données disponibles au format CSV.
- Présence d'indicateurs liés à la santé mentale.
- Possibilité de comparer certaines tendances avec notre enquête.

### Limites

- Population et contexte géographique différents.
- Données collectées à une autre période.
- Nombre de variables et d'observations limité.
- Variables qui ne correspondent pas toujours à celles de notre questionnaire.
- Représentativité et méthode de collecte à prendre en compte.

## Questionnaire réalisé par notre groupe

Nous avons conçu un questionnaire anonyme intitulé « Santé mentale et vie étudiante », diffusé à l'aide de Google Forms auprès de notre entourage étudiant.

**lien :** (https://docs.google.com/forms/d/e/1FAIpQLScHcduTBhnw4LbeoT8fYrt1exuZGOzcuPsZ2JYkMBK0Fm-B5w/viewform)

Le questionnaire comprend neuf sections, dont une introduction :

1. Profil de l'étudiant.
2. Santé mentale et études.
3. Habitudes de vie et santé physique.
4. Vie sociale et environnement.
5. Impact des grèves universitaires.
6. Travail et pression universitaire.
7. Santé psychologique et accompagnement.
8. Une section facultative sur le bien-être psychologique.

La participation est volontaire. Les réponses sont anonymes et les questions personnelles peuvent être passées.

### Intérêt

- Collecte de données récentes.
- Questions adaptées à notre problématique.
- Possibilité d'étudier plusieurs facteurs simultanément.

### Limites

- Échantillon de taille limitée.
- Diffusion auprès de notre entourage, pouvant entraîner un biais de sélection.
- Réponses déclaratives dépendant de la perception personnelle.
- Résultats non généralisables à l'ensemble des étudiants.

## Stratégie d'exploitation

Les deux fichiers CSV sont nettoyés et analysés séparément.

Nous recherchons ensuite les variables communes, notamment :

- Le genre.
- L'âge.
- Le domaine ou la filière.
- Les indicateurs de dépression, d'anxiété ou de panique, sous réserve de leur disponibilité et de leur exploitabilité.

Nous ne fusionnons pas les deux jeux de données dans un tableau unique. Les comparaisons sont réalisées côte à côte, uniquement lorsque les variables sont réellement comparables.

## Plan de secours

Si certaines variables du jeu Kaggle sont absentes ou inexploitables, nous nous appuyons uniquement sur notre questionnaire.

Si certains croisements sont limités par la taille de l'échantillon, nous envisageons de poursuivre la diffusion du questionnaire et de regrouper les modalités peu représentées.

---

# Analyse des données

## Description de l'échantillon

Notre questionnaire a recueilli **55 réponses**, entre le 30 novembre et le 5 décembre 2026.

### Profil des répondants

| Variable | Répartition |
|---|---|
| Genre | 43 femmes (78,2 %), 12 hommes (21,8 %) |
| Âge | 1 moins de 18 ans, 19 entre 18 et 20 ans, 34 entre 20 et 25 ans, 1 plus de 25 ans |
| Niveau d'études | 19 Master, 12 Licence/BUT, 12 Doctorat, 7 Autres, 3 École préparatoire, 2 Lycée/BTS |
| Domaine | 21 Santé, 15 Autres, 9 Sciences et informatique, 7 Lettres et sciences humaines, 3 Économie et gestion |
| Activité professionnelle | 25 sans activité, 13 à temps partiel, 13 occasionnellement, 4 à temps plein |

Les 15 réponses classées « Autres » pour le domaine correspondent principalement à la traduction et à l'interprétation (9 réponses), puis au génie des procédés (3 réponses), à l'architecture, à la biologie et au génie électrique (1 réponse chacun).

Les 12 répondants de niveau Doctorat appartiennent tous au domaine de la santé.

## Indicateurs principaux

| Indicateur | Résultat |
|---|---:|
| Nombre de répondants | 55 |
| Stress moyen | 7,2/10 |
| Médiane du stress | 7/10 |
| Stress supérieur ou égal à 8 | 26 (47,3 %) |
| Santé mentale mauvaise ou très mauvaise | 20 (36,4 %) |
| Sommeil inférieur à 6 heures | 29 (52,7 %) |
| Difficultés fréquentes ou très fréquentes de concentration ou motivation | 38 (69,1 %) |
| Ne connaissent pas les dispositifs de soutien psychologique de leur établissement | 53 sur 55 |

Ces indicateurs constituent une première base pour orienter les visualisations et faciliter l'exploration des données.

## Préparation des données

Les fichiers CSV doivent être nettoyés et préparés avant leur intégration dans les visualisations.

La démarche comprend :

- La vérification des variables disponibles.
- Le traitement des données manquantes.
- L'harmonisation des modalités lorsque cela est nécessaire.
- La vérification des catégories et des valeurs.
- Le regroupement de certaines modalités pour faciliter les comparaisons.

L'objectif est de disposer de données cohérentes et exploitables par les visualisations D3.js.

## Précautions d'interprétation

Les résultats doivent être interprétés avec prudence, notamment en raison de la taille et de la composition de l'échantillon.

Les observations mettent en évidence des associations possibles, mais ne permettent pas d'établir des relations de causalité.

---

# Conception des visualisations

## Inspirations

Plusieurs travaux ont été étudiés pour orienter la conception du tableau de bord.

### Student Mental Health Dataset – Johnson Isaac

[[Consulter le tableau de bord](https://public.tableau.com/app/profile/johnson.isaac/viz/StudentMentalHealthDataset_17002082300740/Dashboard1)](https://public.tableau.com/app/profile/johnson.isaac/viz/StudentMentalHealthDataset_17002082300740/Dashboard1)

Ce tableau de bord nous inspire pour :

- Le regroupement des informations.
- La lisibilité des graphiques.
- L'exploration de plusieurs dimensions de la santé mentale.

Nous souhaitons aller plus loin en mettant davantage en évidence les relations entre les facteurs de vie.

### Student Mental Health – Regland Onyemeka

[[Consulter le tableau de bord](https://public.tableau.com/app/profile/regland.onyemeka/viz/StudentMentalHealth_16956732305170/StudentMentalHealth)](https://public.tableau.com/app/profile/regland.onyemeka/viz/StudentMentalHealth_16956732305170/StudentMentalHealth)

Cette visualisation nous inspire notamment pour :

- La disposition des graphiques.
- La présentation synthétique des résultats.
- L'organisation des informations.

### Étude scientifique sur le soutien social (2025)

[[Consulter l'étude scientifique](https://pmc.ncbi.nlm.nih.gov/articles/PMC12250717/)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12250717/)

Cette étude nous apporte un éclairage sur le rôle du soutien social dans le bien-être et la santé mentale des étudiants.

### Observatoire national de la vie étudiante

[[Consulter le site de l'OVE](https://www.ove-national.education.fr/)](https://www.ove-national.education.fr/)

Les enquêtes de l'OVE permettent de situer notre travail dans le contexte plus large des conditions de vie des étudiants en France.

## Propositions individuelles

Chaque membre du groupe a réalisé individuellement huit propositions de visualisations.

Cette étape avait pour objectif :

- D'explorer plusieurs types de représentations graphiques.
- De tester différentes possibilités d'analyse.
- D'identifier les visualisations adaptées à nos données.
- De confronter les propositions pour effectuer une sélection commune.

Les propositions ont ensuite servi de base à la conception des maquettes.

## Sélection des visualisations

À la suite de la comparaison des propositions, trois pistes complémentaires ont été retenues :

1. Une vue d'ensemble avec les principaux indicateurs de santé mentale et de vie étudiante.
2. Une exploration des facteurs associés au bien-être.
3. Une analyse du lien entre vie sociale et parcours universitaire.

## Maquette du tableau de bord

Les maquettes du tableau de bord sont regroupées dans un document PDF disponible dans les fichiers du dépôt GitHub. Ce document présente les propositions de conception et permet de visualiser l'organisation envisagée pour les différentes pages du tableau de bord.

La maquette détaillée présente une vue regroupant :

### Indicateurs clés

- Nombre de réponses : 55.
- Stress moyen : 7,2/10.
- Part des répondants déclarant une santé mentale mauvaise ou très mauvaise : environ 36 %.
- Part dormant moins de 6 heures : environ 53 %.
- Difficultés fréquentes de concentration ou de motivation : environ 69 %.

### Panneau de filtres

Des filtres permettent d'explorer les données selon :

- Le genre.
- Le niveau d'études.
- Le domaine.
- L'activité professionnelle.

### Visualisations envisagées

- Répartition du stress sur une échelle de 1 à 10.
- Santé mentale selon la gêne financière.
- Répartition de l'activité professionnelle en parallèle.
- Impact des grèves universitaires.

Les esquisses initiales envisagent également une navigation entre trois pages thématiques, avec des graphiques interactifs et des indicateurs synthétiques.

## Principes de conception

Le tableau de bord doit faciliter la compréhension des résultats.

Nous privilégions :

- Une organisation claire par thématique.
- Des graphiques faciles à interpréter.
- Des filtres interactifs.
- Des infobulles pour apporter des informations complémentaires.
- Des indicateurs synthétiques.
- Une note d'aide visible sur chaque page.

Compte tenu de la sensibilité du sujet, des ressources d'accompagnement seront également indiquées dans l'interface, notamment le service de santé universitaire et le numéro national 3114 en France.

---

# Choix techniques

## Technologies utilisées

| Technologie | Rôle |
|---|---|
| HTML5 | Structure des pages |
| CSS3 | Mise en forme et design |
| JavaScript | Interactions et gestion des filtres |
| D3.js | Création des visualisations interactives |
| CSV | Stockage et échange des données |
| Python / Pandas | Nettoyage et préparation des données |
| Git / GitHub | Gestion du code et collaboration |
| GitHub Pages ou GitLab Pages | Publication du projet |

## D3.js

D3.js est la bibliothèque principale du projet.

Elle permet de :

- Charger les données au format CSV.
- Manipuler les données.
- Créer des graphiques dynamiques.
- Gérer les interactions avec les utilisateurs.
- Mettre à jour les visualisations selon les filtres sélectionnés.

## JavaScript

JavaScript est utilisé pour gérer la logique de l'application et les interactions entre les différentes composantes du tableau de bord.

Il permet notamment de gérer les filtres et d'actualiser les graphiques en fonction des sélections de l'utilisateur.

## HTML et CSS

HTML structure les différentes parties de l'interface.

CSS permet de définir la présentation visuelle, les couleurs, les espacements et la disposition des éléments.

## Python et Pandas

Python et Pandas sont utilisés en amont pour préparer les fichiers de données.

Cette étape facilite l'intégration des données dans les visualisations.

## Architecture générale

Le projet repose sur une architecture web statique :

1. Les données sont préparées à partir des fichiers CSV.
2. Les fichiers sont chargés côté client.
3. JavaScript et D3.js traitent les données.
4. Les graphiques sont affichés dans l'interface HTML.
5. Les interactions permettent d'explorer les résultats.

Le projet ne nécessite pas de serveur applicatif pour afficher les visualisations.

---

# Organisation du groupe

## Membres

Le projet est réalisé en binôme :

- Bouchefa Kheira Dalia.
- Ikhlef Imene.

## Communication et collaboration

Plusieurs outils sont utilisés pour organiser le travail :

| Outil | Utilisation |
|---|---|
| GitHub | Gestion du code source, suivi des tâches et partage des modifications |
| Discord | Communication quotidienne |
| Google Drive | Partage des documents et ressources |
| Boîte mail | Échanges et communication |

## Répartition des rôles

Les tâches sont réparties équitablement entre les deux membres.

Chaque membre participe à la conception, au développement et à la documentation du projet.

Les principaux domaines de travail sont :

| Domaine | Missions |
|---|---|
| Collecte et nettoyage | Récupération et préparation des fichiers CSV |
| Analyse des données | Exploration statistique et identification des tendances |
| Conception et design | Choix des graphiques, couleurs et organisation de l'interface |
| Développement D3.js | Création des visualisations interactives |
| Documentation | Rédaction du Wiki et documentation des choix techniques |

## Sessions de travail

Des sessions régulières sont prévues en dehors des séances de cours :

- Une session hebdomadaire pour faire le point sur l'avancement.
- Des sessions supplémentaires dédiées au développement et à la conception.
- Des réunions de préparation avant la soutenance.

## Gestion du projet

GitHub constitue l'espace central de gestion du code et de collaboration.

Il permet de partager les modifications, de conserver l'historique du développement et de suivre les différentes étapes du projet.

---

# Confidentialité et limites

## Protection des données

La santé mentale est un sujet sensible. Les données collectées peuvent contenir des informations personnelles.

Nous accordons donc une attention particulière à la confidentialité et à l'anonymat des répondants.

Les précautions suivantes sont appliquées :

- Les réponses au questionnaire sont anonymes.
- Seuls des résultats agrégés sont présentés.
- Les effectifs inférieurs à 5 sont masqués ou regroupés.
- Les questions sensibles restent facultatives.
- Les résultats ne sont pas utilisés pour établir des diagnostics médicaux.

## Variables sensibles

Les questions portant notamment sur le harcèlement, la consultation psychologique et les pensées suicidaires nécessitent une attention particulière.

Elles restent facultatives et ne sont présentées qu'en résultats agrégés, sans croisements fins.

Une note orientant vers des ressources d'aide est également prévue dans l'interface.

## Limites de l'échantillon

Notre questionnaire repose sur 55 réponses.

Plusieurs limites doivent être prises en compte :

- Une forte représentation des femmes (78,2 %).
- Une concentration des répondants dans certains domaines, notamment la santé.
- Une population majoritairement âgée de 18 à 25 ans.
- Un contexte géographique et institutionnel non enregistré dans le questionnaire.
- Certaines catégories sont très peu représentées.

Ces caractéristiques limitent la possibilité de généraliser les résultats à l'ensemble des étudiants.

## Limites méthodologiques

Les réponses sont déclaratives et reposent sur la perception personnelle des participants.

Les résultats permettent d'explorer des associations entre les variables, mais ne permettent pas de démontrer qu'un facteur provoque directement une dégradation de la santé mentale.

Les comparaisons avec les données Kaggle doivent également tenir compte des différences de population, de période et de méthode de collecte.

## Ressources d'aide

Le tableau de bord prévoit une orientation vers des ressources d'accompagnement, notamment :

- Les services de santé universitaire.
- Les dispositifs de soutien psychologique.
- Le numéro national 3114 en France.

---

# Installation et utilisation

## Prérequis

Pour consulter et exécuter le projet, il est nécessaire de disposer :

- D'un navigateur web récent.
- De Visual Studio Code ou d'un éditeur de code équivalent.
- De l'extension Live Server de Visual Studio Code, recommandée pour le lancement local.

## Récupération du projet

Cloner le dépôt GitHub :

```bash
git clone URL_DU_DEPOT
```

Accéder au répertoire du projet :

```bash
cd NOM_DU_PROJET
```

## Lancement local

Ouvrir le dossier du projet dans Visual Studio Code.

Lancer le fichier `index.html` avec l'extension Live Server.

Le tableau de bord s'ouvre alors dans le navigateur.

L'utilisation d'un serveur local permet notamment de charger correctement les fichiers CSV utilisés par les visualisations.

## Exploration du tableau de bord

L'utilisateur peut explorer les différentes visualisations et utiliser les filtres disponibles pour comparer les réponses selon les profils étudiants.

Les graphiques permettent de consulter les répartitions et les relations entre les différentes dimensions étudiées.

## Publication en ligne

Le projet étant une application web statique, il peut être publié avec GitHub Pages ou GitLab Pages.

La publication permet de rendre le tableau de bord accessible directement depuis un navigateur, sans installation locale.

![Pied de page du projet](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/footer.jfif)

**Propositions de Bouchefa Kheira Dalia :**

![Propositions de Bouchefa Kheira Dalia](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/Document102_page-0001.jpg)


**Propositions de Ikhlef Imene :**

![Propositions d'Imene](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/propositions_imene.png)

**Maquette :** 

![Maquette de la page 1](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/maquette_page1.png)

**Formulaire :**

![Capture formulaire 1](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/captures_forms_1.png)

![Capture formulaire 2](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/captures_forms_2.png)

![Capture formulaire 3](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/captures_forms_3.png)

![Capture formulaire 4](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/captures_forms_4.png)

![Capture formulaire 5](https://raw.githubusercontent.com/i7mene/projet_sante_mentale_etudiant/main/images/captures_forms_5.png)