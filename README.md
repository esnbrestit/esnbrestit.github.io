# ESN Brest — esn-brest.fr

Site statique du site d'ESN Brest, généré avec [Hugo](https://gohugo.io/) (FR à la racine, EN sous `/en/`).
Identité visuelle conforme au *Visual Identity Manual* ESN 2023 (couleurs ESN, Kelson Sans → Oswald en web, Lato, logos officiels fournis dans `assets/`).

## Modifier le site (aucun HTML/CSS requis)

| Je veux changer… | Je modifie… |
|---|---|
| Email, adresse, réseaux sociaux, liens utiles, hashtags | `data/fr/site.toml` (français) et `data/en/site.toml` (anglais) |
| Le texte d'une page (Accueil, ESN, Vivre à Brest, Contact…) | `content/fr/<page>.md` et `content/en/<page>.md` |
| Ajouter / modifier une activité (Cafés Langues, Dance With ESN…) | un fichier `content/fr/activites/<nom>.md` (+ version `content/en/activites/<nom>.md`) |
| Le menu de navigation | `hugo.toml` (blocs `[[languages.fr.menus.main]]` / `[[languages.en.menus.main]]`) |
| Les libellés d'interface (boutons, "Quand", "Où"…) | `i18n/fr.toml` et `i18n/en.toml` |
| Les logos | remplacer les SVG dans `static/images/` (originaux dans `assets/`) |

Un fichier d'activité ressemble à ça (front matter en haut, texte en dessous) :

```markdown
---
title: "Cafés Langues"
quand: "Chaque mardi, 18h45 – 20h15"
lieu: "Beaj Kafé, Brest"
couleur: "#00aeef"        # une des 5 couleurs ESN
lien: "https://www.helloasso.com/associations/erasmus-student-network-brest"
weight: 1                   # ordre d'affichage
---

Description de l'activité en Markdown…
```

## Développer en local

```bash
hugo server          # prévisualise sur http://localhost:1313
```

## Publier

```bash
hugo                 # génère le site dans public/
```

### GitHub Pages (esn-brest.fr)

Le déploiement est automatisé par `.github/workflows/deploy-pages.yml` : à chaque push sur `master`, GitHub Actions compile le site avec Hugo et le publie sur GitHub Pages.

Configuration côté GitHub (à faire une fois) :

1. Créer le dépôt sur GitHub, puis pousser : `git remote add origin git@github.com:<user>/<repo>.git && git push -u origin master`
2. Settings → Pages → Build and deployment → Source : **GitHub Actions**
3. Le premier run du workflow publie le site sur `https://<user>.github.io/<repo>/`
4. Domaine personnalisé : Settings → Pages → Custom domain = `esn-brest.fr` (le fichier `static/CNAME` est déjà embarqué), puis chez le registrar du domaine, pointer les enregistrements A vers les IP de GitHub Pages (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) ou un CNAME vers `<user>.github.io` pour `www`. Cocher **Enforce HTTPS**.

Pour prévisualiser localement : `hugo server`.

## Structure

```
hugo.toml               configuration (langues, menus, titre)
content/fr|en/          pages en Markdown (une arborescence par langue)
data/fr|en/site.toml     coordonnées, réseaux sociaux, liens utiles
i18n/fr|en.toml         libellés d'interface
layouts/                templates Hugo (aucun HTML à éditer pour du contenu)
static/css/main.css     feuille de style (palette ESN)
static/images/          logos ESN Brest officiels + favicon + image OG
assets/                 package de marque ESN (référence, ne pas modifier)
public/                 site généré (ne pas éditer à la main)
```
