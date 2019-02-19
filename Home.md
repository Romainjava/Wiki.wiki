Welcome to the Wiki wiki!

Mot-clé: 

MARKDOWN => https://fr.wikipedia.org/wiki/Markdown

github promo2 : https://github.com/SimplonSt-Gaudens/programme-web-dev-promo-2/wiki

github promo1: https://github.com/SimplonSt-Gaudens/programme-web-dev-promo-1/wiki/Ressources

### CSS:

Un element qui n'a pas de hauteur `height` ne peux pas être affiché, à part si il a du **contenu**

`::before` crée un pseudo-élément qui sera le premier enfant de l'élément ciblé. Généralement utilisé pour ajouter du contenu esthétique à un élément via la propriété CSS content. Par défaut, l'élément créé est de type en-ligne (inline).
```CSS
/* On ajoute un coeur avant les liens */
a:before {
  content: "♥";
}
```

### Flex:
La propriété flex est une propriété raccourcie qui définit la capacité d'un élément flexible à modifier ses dimensions afin de remplir l'espace disponible de son conteneur. Les éléments flexibles peuvent être étirés ou réduits pour utiliser un espace proportionnel à leur coefficient de grossissement ou de rétrécissement afin de ne pas dépasser d'un conteneur. Les propriétés détaillées correspondantes à cette propriété raccourcie sont flex-shrink, flex-grow et flex-basis.

**!Important:** toujours appliquer les `display flex;` ou `display grid;` au `container` qui englobe les `class` ou `id`

`flex-direction `: par default il est en `row`

### Java:
**String:**

le `.equals` est différent du `==` ; `equals` vérifie l'intégralité du contenu de la variable alors que le `==`
verifie l'adresse mémoire ou les `int`


**CSS truc à retenir:**

line-height: de l'espace entre les lignes en colonnes

**astuce ruben:**
 ```CSS
pour centrer correctement
width: 50%;
margin; auto
deja les bloc prennent une autre dimension
apres ducou flex-end
ou float: left , right
sa place les element au extremité
```

faire des ronds en css et permettre des logos en absolute et les ronds en relative

```CSS
.circle {
    background: #222326;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    position: relative;
    margin-left: 20px;
   
}
.circle:hover i {
    color:#1DB954;
}
.circle i {
    position: absolute;
    top: 12px;
    left: 14px;
    font-size: 25px;

/* 
apres le rond en position: relative , le logo en position absolute
et t'as plus qu'à régler, cela permet à l'absolut, sinon le relative c'est body */

```

**Mettre une opacity** sur un background sans affecter les enfants de la section/div/autres... (merci KEVAIN)

```CSS
background:rgba(255, 255, 255,0.7);
/* 255 255 255 represente la couleur blanche */
/* 0.7 represente l'opacité et elle est de 0(invisible) à 1(valeur par défault) */
```

