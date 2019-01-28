# Régle à respecter en HTML & CSS:

Suivre la hiéarchie des balises html pour un meilleur réferencement:

* balise h1:
Une seule par page ### !important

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



