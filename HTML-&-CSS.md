# Régle à respecter en HTML & CSS:

faire un ratio sur le HTML cela permet de passer du ratio 16px pour 1rem (ratio em) à 1rem = 10px grâce 
au 62.5%
```css
html {
font: 62.5% 'Roboto',
sans-serif;
}
```


Suivre la hiéarchie des balises html pour un meilleur réferencement:

* balise h1:
Une seule par page **!important**

* balise p:
Une balise paragraph qui va à la ligne car c'est un "block" à différencié du "inline"

* balise span:
Cela permet de cibler un élément et être précis pour tag un mot et pouvoir le rappeler dans le CSS
```HTML
A <span> element used to color a part of a text:

<p>My mother has <span style="color:blue">blue</span> eyes.</p>
```

* balise des liens:
On peut ajouter des attributs comme le title="titre de la page" pour un meilleur réferencement 
le alt="description de l'image" permet de transmettre des informations par exemple pour un non-voyant

* Chemin absolue:
C'est le lien qui fonctionne partout et doit être accessible tout le temps
```HTML
exemple: Dans notre exemple, le fichier page.html
sera recherché directement à partir de la racine du domaine : 
http://www.mondomaine.fr/dossier/page.html.
```

* Chemin relatif 
La cible (page.html) va être cherchée par le navigateur à partir de la page html ou de la feuille de style qu'il interprète, dans le sous-répertoire "dossier".
```HTML
exemple : ./dossier/page.html

./
```
* Les Ancres:
permet de descendre ou remonter à un endroit cibler par une "id" grâce à une Ancre
Exemple:
```HTML
<div id="dernieres-nouvelles">...</div>

Il suffira alors de faire un lien vers cet ancre :

<a href="#dernieres-nouvelles">Les dernières nouvelles</a>
```
* Balise image:
Pour le réf il faut attribuer leurs taille directement dans le lien
```CSS
Example
<img src="w3schools.jpg" alt="W3Schools.com" width="104" height="142">
```
### background image permet de faire un arrière plan et écrire par dessus, la centrer.

* Balise button
On peut y mettre un lien et le transformer avec un style button, on peut faire un "on Click" et s'en servir comme un vrai button
Exemple 
```HTML
<button>Click me</button>
```
Petit rappel:
* div id="tuile":
Il est unique sur une page html
* div class="Regis Bleu Petit":
On utilise sur des choses qu'on peut ré-utilisable, tout leurs interêts est sur le fait de classifi
```CSS
EXEMPLE:
<div id="carre" class="taille couleur" </div>
et coté CSS
.taille {
witdh: 100%
}
.couleur {
Color: blue
}

## Les structures HTML:
```CSS
<!DOCTYPE html>
<html>
  <head>
    <title>Page title</title>
  </head>
  <body>
    <h1>This is a heading</h1>
    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>
  </body>
</html>
```
Il faut imaginer un arbre généalogique

![Description html](https://camo.githubusercontent.com/8629a11fef7b8bac62dcec9c6ec89644d47d25ad/68747470733a2f2f6d3564657369676e73747564696f2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30312f48544d4c355f776562736974655f7374727563747572652e6a7067)

```CSS
Les balises à connaitre :
header
<header> != <head> Le haut de page

nav
Barre de navigation

section
il peut en avoir plusieurs

article
Contenu dans une section.

aside
Elements qui se situe sur le coté

footer
En bas de page, contient les données relatives au droit d'auteur
```

Sources :

    MDN Mozilla : https://developer.mozilla.org/fr/docs/Web/HTML/Element
    W3school : https://www.w3schools.com/html/default.asp


* Main:
Il n'a pas les elements qui se répétent: 
```CSS
<article>, <aside>, <footer>, <header>, or <nav> element
```

L’élément HTML `<main>` représente le contenu majoritaire du `<body>` du document. Le contenu principal de la zone est constitué de contenu directement en relation, ou qui étend le sujet principal du document ou de la fonctionnalité principale d'une application.

Un document ne peut pas avoir plus d'un seul élément `<main>` sans attribut hidden.

Ce contenu doit être unique dans le document, excluant tout contenu qui est répété sur plusieurs documents comme des barres latérales, liens de navigation, informations relative au droit d'auteur, logo du site, et champs de recherche (sauf, bien entendu, si la fonctionnalité principale du document est un champ de recherche). `<main> `ne contribue pas au plan du document. Autrement dit, à la différence d'éléments tels que `<body>`, les niveaux de titre comme `<h2>`, etc. `<main>` n'affecte pas la structure même de la page, c'est un élément purement informatif.

Ce contenu doit être unique dans le document, excluant tout contenu qui est répété sur plusieurs documents comme des barres latérales, liens de navigation, informations relative au droit d'auteur, logo du site, et champs de recherche (sauf, bien entendu, si la fonctionnalité principale du document est un champ de recherche).
https://developer.mozilla.org/fr/docs/Web/HTML/Element/main

Toujours vérifier son site sur https://validator.w3.org/


