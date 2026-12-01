# Consignes des exercices

Des exercices pour apprendre les bases d'Astro. Ils se suivent : chaque exercice reprend le code du précédent. Le projet de départ est le modèle minimal d'Astro 7 (`npm create astro@latest -- --template minimal`).

Les consignes ont été rédigées avec Claude, l'IA qui me sert de tuteur. Le code et les réponses aux questions sont les miens.

## Comment vérifier mon travail

- Chaque exercice correspond à un commit dont le message commence par son numéro, par exemple `Exercice 3 : ...`.
- `git log --oneline` liste les exercices dans l'ordre.
- `git show <commit>` montre ce que j'ai changé pour un exercice.
- Pour voir le site à une étape donnée : `git checkout <commit>`, puis `npm install` et `npm run dev`.
- Chaque exercice a une section « C'est réussi quand » : ce sont les critères à vérifier.
- Mes réponses aux questions sont écrites sous chaque exercice, dans ce fichier.

---

## Exercice 1 : ce que produit le build

**Objectif :** comprendre qu'Astro fabrique des fichiers HTML à l'avance, au lieu de les générer à chaque visite comme PHP.

**Consigne**

1. Lance `npm run build`.
2. Ouvre `dist/index.html` et compare-le avec `src/pages/index.astro`.

**C'est réussi quand**

- Les deux questions ci-dessous ont une réponse.

**Questions**

1. Que reste-t-il, dans `dist/index.html`, du code écrit entre les deux lignes `---` de `src/pages/index.astro` ?
2. Pourquoi le dossier `dist/` n'est-il pas envoyé sur GitHub ?

**Ma réponse**

1. Le code écrit entre les `---` de `src/pages/index.astro` a disparu. Dans `dist/index.html` on a également la version d'Astro utilisée qui apparait à la place des accolades. (content={Astro.generator} -> content="Astro v7.4.13").
Cela montre que le code d'un fichier `.astro` est exécuté au moment du build, et non dans le navigateur du visiteur. Seul le code à l'intérieur de balises `<script>` sera exécuté côté client.
2. Le dossier `dist/` n'est pas envoyé sur GitHub car il est exclu depuis le `.gitignore`. On le regénère à chaque `npm run build` donc c'est inutile de le garder.

---

## Exercice 2 : les deux parties d'un fichier .astro

**Objectif :** distinguer la partie qui prépare les données (entre les `---`) de la partie qui affiche le HTML.

**Consigne**

1. Dans `src/pages/index.astro`, déclare deux variables entre les `---` : un texte et un nombre.
2. Affiche-les dans la page, dans un ou plusieurs paragraphes.

**C'est réussi quand**

- La page affiche les valeurs des deux variables.
- Le code source de la page dans le navigateur ne contient pas les mots `const` ni `let`.

**Question**

À quel moment, et sur quelle machine, s'exécute le code écrit entre les `---` ?

**Ma réponse**

Le code écrit entre les `---` s'exécute sur ma machine lors du build ou lorsqu'on lance `npm run dev`.

---

## Exercice 3 : créer et réutiliser un composant

**Objectif :** écrire un morceau de HTML une seule fois et l'utiliser plusieurs fois.

**Consigne**

1. Crée un composant `src/components/Encadre.astro` qui affiche une `<section>` contenant un court paragraphe.
2. Importe-le dans `src/pages/index.astro`.
3. Affiche-le deux fois dans la page.

**C'est réussi quand**

- Le paragraphe de l'encadré apparaît deux fois sur la page.
- Le texte du paragraphe n'est écrit qu'une seule fois dans tout le projet.

**Question**

Essaie d'écrire le nom du composant en minuscules dans la page. Que se passe-t-il, et pourquoi ?

**Ma réponse**

Si on écrit `<encadre />` Astro pense que c'est une balise HTML inconnue et n'affiche pas le composant. On peut le voir en inspectant le code de la page : il y a une balise ouvrante et une balise fermante `<encadre></encadre>` vide.

---

## Exercice 4 : passer des données à un composant (props)

**Objectif :** rendre un composant paramétrable, comme une fonction qui reçoit des arguments.

**Consigne**

1. Modifie `Encadre.astro` pour qu'il affiche un titre reçu de la page qui l'utilise.
2. Dans `index.astro`, donne un titre différent à chacun des deux encadrés.

**C'est réussi quand**

- Les deux encadrés affichent deux titres différents.
- Le titre n'est écrit nulle part dans `Encadre.astro` : il vient uniquement de la page.

**Question**

Essaie d'afficher la variable du titre directement dans `index.astro`. Que se passe-t-il, et pourquoi ?

**Ma réponse**

Une page d'erreur s'affiche avec le message `titre is not defined` et me montre la ligne. La variable `titre` n'existe que dans `Encadre.astro`. Le seul moyen de faire passer une valeur de la page vers le composant, ce sont les props. Et c'est toujours le composant qui reçoit qui lit `Astro.props`, jamais la page qui envoie.

---

## Exercice 5 : passer du HTML à un composant (slot)

**Objectif :** permettre à une page de placer n'importe quel contenu HTML à l'intérieur d'un composant.

**Consigne**

1. Modifie `Encadre.astro` pour qu'il affiche, sous son titre, le contenu placé entre ses balises ouvrante et fermante.
2. Dans `index.astro`, mets une liste différente dans chacun des deux encadrés.

**C'est réussi quand**

- Chaque encadré affiche son titre puis sa propre liste.
- Dans le code source de la page, chaque liste se trouve à l'intérieur de la bonne `<section>`.

**Question**

Pour un titre, on utilise une prop. Pour une liste, on utilise le slot. Quand choisir l'un ou l'autre ?

**Ma réponse**

On utilise `<slot />` quand on veut mettre un morceau de HTML et pas juste un titre pour ce cas là on utiliserait une prop.

---

## Exercice 6 : un layout commun

**Objectif :** écrire le squelette HTML de toutes les pages une seule fois, comme un `base.html.twig` en Symfony.

**Consigne**

1. Crée un layout dans `src/layouts/`. Il contient le squelette complet : `<html lang="fr">`, un `<head>` avec `charset` et `viewport`, et un `<body>`.
2. Le `<title>` de la page vient d'une valeur transmise par la page.
3. Le contenu de chaque page s'affiche dans le `<body>`.
4. Fais utiliser ce layout par `index.astro`, avec son propre titre et un `<h1>`. Garde les encadrés des exercices précédents.

**C'est réussi quand**

- `src/pages/index.astro` ne contient plus aucune balise `<html>`, `<head>` ni `<body>`.
- Le code source de la page contient un seul `<html lang="fr">`, un `<title>` rempli et le `<h1>` dans le `<body>`.
- `npm run build` se termine sans erreur.

**Question**

Pourquoi le `<h1>` est-il écrit dans la page et pas dans le layout ?

**Ma réponse**

Car le `<h1>` change entre chaque page alors que le layout contient seulement ce qui est commun.

---

## Exercice 7 : plusieurs pages et des liens

**Objectif :** comprendre que le nom d'un fichier dans `src/pages/` donne l'adresse de la page.

**Consigne**

1. Crée une deuxième page `src/pages/a-propos.astro`, qui utilise le layout avec un autre titre et un autre `<h1>`.
2. Ajoute un lien de l'accueil vers cette page, et un lien de cette page vers l'accueil.

**C'est réussi quand**

- La page s'affiche à l'adresse `/a-propos`.
- Les deux pages ont un `<title>` et un `<h1>` différents.
- Les liens fonctionnent au clavier : touche Tab jusqu'au lien, puis Entrée.

**Question**

À quelle adresse s'afficherait un fichier `src/pages/blog/index.astro` ? Et un fichier `src/pages/blog/premier-article.astro` ?

**Ma réponse**

Ces fichiers apparaîtront à l'adresse `localhost:4321/blog/` et `localhost:4321/blog/premier-article`.

---

## Exercice 8 : des tokens de design en variables CSS

**Objectif :** écrire une valeur de design (couleur, espacement) une seule fois et la réutiliser partout, grâce aux variables CSS.

**Consigne**

1. Crée un fichier `src/styles/global.css`.
2. Déclares-y deux variables CSS sur `:root` : une couleur et un espacement. Donne-leur des noms en anglais qui décrivent leur rôle.
3. Importe ce fichier dans le layout.
4. Ajoute une balise `<style>` dans `Encadre.astro` qui utilise les deux variables.

**C'est réussi quand**

- Les deux encadrés utilisent la couleur et l'espacement définis dans `global.css`.
- Si on change la valeur de la couleur dans `global.css`, les deux encadrés changent ensemble.
- Les valeurs de la couleur et de l'espacement ne sont écrites nulle part ailleurs que dans `global.css`.

**Question**

Une variable déclarée sur `:root` est utilisable dans tout le site. Que se passe-t-il si on déclare une variable du même nom sur `.encadre` ? Essaie, puis explique.

**Ma réponse**

Si on déclare une variable du même nom sur `.encadre`, la nouvelle valeur ne sera valable qu'à l'intérieur de l'élément `.encadre` et de ses enfants, y compris le contenu passé par le slot. Le reste de la page garde la valeur déclarée sur `:root`.

---

## Exercice 9 : une police servie par le site lui-même

**Objectif :** utiliser une police Google sans que le navigateur du visiteur contacte les serveurs de Google, grâce à l'API de polices d'Astro.

**Consigne**

1. Dans `astro.config.mjs`, déclare une police Google de ton choix avec l'API de polices d'Astro (`fonts` et `fontProviders`).
2. Insère-la dans le `<head>` du layout avec le composant `<Font />`.
3. Applique-la au `body` dans `global.css`, avec la variable CSS créée par Astro.

**C'est réussi quand**

- Le texte du site s'affiche dans la police choisie.
- Dans l'onglet Réseau des outils de développement (F12), après un rechargement, aucune requête ne part vers `fonts.googleapis.com` ni `fonts.gstatic.com`.
- `npm run build` se termine sans erreur.

**Question**

Par défaut, quelles graisses de la police Astro télécharge-t-il ? Que se passe-t-il à l'écran si la page utilise du gras alors que cette graisse n'a pas été déclarée ?

**Ma réponse**

Par défaut, Astro ne télécharge que la graisse 400. Si la page utilise du gras alors que cette graisse n'est pas déclarée, le navigateur simule le gras en épaississant artificiellement les lettres (faux gras), ce qui donne un rendu moins net. Il faut ajouter la graisse dans l'option `weights` de la configuration.
