# Outil de gestion des pauses

Outil web qui répartit les pauses des conseillers d'un centre d'appels en tenant compte des heures de forte affluence.

> Les données de ce dépôt sont des données de démonstration. Aucune donnée réelle d'entreprise ou de salarié n'est publiée.

## Contexte

Dans le centre d'appels où je travaille, les superviseurs organisaient les pauses à la main. Si trop de conseillers partent en pause au moment où les appels sont nombreux, l'attente des clients augmente. J'ai créé cet outil pour proposer une répartition plus équitable. Je l'ai présenté à la direction, et il est utilisé par les superviseurs.

## Fonctionnalités

- Import des prévisions d'appels depuis un fichier Excel.
- Répartition des pauses par créneaux de 15 minutes, en évitant les heures de forte affluence.
- Heure maximale de pause selon l'horaire de début du conseiller (par exemple : début à 08H00, pause avant 14H30).
- Choix de l'horaire de travail dans une liste ou saisie libre.
- Alerte quand un créneau dépasse le nombre minimal ou maximal de conseillers en pause.
- Un seul fichier HTML, sans serveur : il fonctionne directement dans le navigateur.

## Technologies

HTML, CSS, JavaScript, lecture de fichiers Excel dans le navigateur.

## Captures d'écran

**Pics d'appels importés depuis Excel**

![Pics d'appels](captures/pics-d%27appels.png)

**Créneaux de pause**

![Créneaux de pause](captures/Cr%C3%A9neaux-de-pause.png)

**Planning des pauses généré**

![Planning des pauses](captures/pauses.png)

## Utilisation

1. Ouvrir `index.html` dans un navigateur (ou la démo en ligne : `https://mohamed-idris-djebiri.github.io/gestion-pauses`).
2. Importer le fichier d'exemple `exemple/previsions-demo.xlsx`.
3. Choisir les horaires des conseillers, puis lancer la répartition.
