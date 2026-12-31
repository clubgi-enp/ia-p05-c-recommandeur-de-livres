# Recommandeur de livres techniques

Quand on veut reprendre un cours mal compris, on trouve des dizaines de livres et on ne sait pas lequel ouvrir. Beaucoup sont trop difficiles, d'autres ne sont pas dans la bonne langue.

Nous construisons un outil qui aide à choisir. L'étudiant indique sa filière, son niveau, sa langue et le sujet à réviser. L'outil lui propose trois livres et explique chaque choix. Il s'appuie sur un catalogue d'au moins trente titres, que nous décrivons nous-mêmes.

Ce projet est mené par le groupe C de la section IA & Data du [Club Génie Informatique](https://github.com/clubgi-enp), à l'ENP Campus Lomé. Les groupes [A](https://github.com/clubgi-enp/ia-p05-a-recommandeur-de-livres) et [B](https://github.com/clubgi-enp/ia-p05-b-recommandeur-de-livres) travaillent sur le même sujet, chacun à sa manière. Nous avons commencé le 19 décembre 2026 et nous présentons le projet au jury le samedi 9 janvier 2027.

## Comment nous travaillons

Le catalogue se construit dans un tableur, et les premières recommandations suivent des règles simples : même sujet, même niveau, même langue. La suite se fait en Python pour ceux qui le souhaitent. Nous décrivons les livres avec nos propres mots, sans en publier aucun, et les profils qui servent aux essais sont inventés.

Le jour de la présentation, un membre du jury donnera son profil et recevra trois livres, avec la raison de chaque choix.

## Mise en ligne

La version web se publie avec GitHub Pages, et la version Python avec Streamlit. Dans les deux cas, l'adresse est au nom du club et ne change pas d'une équipe à l'autre. Les étapes sont dans le [guide de mise en ligne](https://github.com/clubgi-enp/.github/blob/main/guides/mise-en-ligne.md).

## L'équipe

| Partie du projet | Membre | Pour le | Fichiers |
|:--|:--|:--|:--|
| Catalogue des livres | | | |
| Profils d'essai | | | |
| Règles de recommandation | | | |
| Rapport d'analyse et présentation | | | |

Chacun signe avec son prénom ou un pseudo. Les membres qui débutent confient leur travail au chef de projet ou au tuteur, qui le dépose à leur nom.

## Dans ce dépôt

- `recherche` : ce que nous avons lu et compris
- `travail` : ce que nous fabriquons
- `livrables` : ce que nous présentons au jury
- [`context.md`](context.md) : nos décisions et la suite, pour ceux qui reprendront le projet

## Récupérer le projet

```bash
git clone https://github.com/clubgi-enp/ia-p05-c-recommandeur-de-livres.git
```

Pour déposer un travail, avec ou sans Git, tout est dans le [guide des membres](https://github.com/clubgi-enp/.github/blob/main/guides/membres.md).
