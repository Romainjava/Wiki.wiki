### bouton thomas rodes


```css
.btn {
  position: relative;
  margin: 10px;
  border: 1px solid rebeccapurple;
  padding: 10px;
  min-width: 100px;
  border-radius: 3px;
  font: 1em arial, sans-serif;
  color: white;
  background: rebeccapurple;
  cursor: pointer;
  overflow: hidden;
}
.btn::before,
.btn::after {
  content: '';
  position: absolute;
  top: 0;
  height: 100%;
  width: 50%;
  background: black;
  opacity: .2;
  transition: all ease-in .2s;
}
.btn::before {
  left: -50%;
}
.btn::after {
  right: -50%;
}
.btn:hover::before {
  left: 50%;
}
.btn:hover::after {
  right: 50%;
}
```



Ici pour l'intégration de keyframe en css voici l'exemple un peu de quelques effets possible:

ici je fais switch mon titre de plusieurs couleurs :+1: 

```CSS
@keyframes pulse {
    0% {
        opacity: 0;
    } 50% {
        color: red;
    } 75% {
        color: blue;
    } 100% {
        color: green;
    }
}

.titre {
    animation: pulse 3s;
    color: black;
}

```

Mais la le problem c'est que `titre` revient à sa valeur d'origine qui est la couleur black (ici on met bien `color : black` pour illustrer que par default c'est justement la couleur black) à la fin de l'animation.

Donc pour palier le problem nous pouvons rajouter une valeur à notre animation qui restera sur la derniere couleur qui est le green

```CSS
.titre {
    animation: pulse 3s forwards;
    color: black;
}
```

Mais nous pouvons ajouter un effet de pulse comme ceci

```CSS
 
.titre {
    animation: pulse 3s infinite;
}

```

Ou jouer avec l'opacity comme ceci

```CSS
@keyframes pulse {
    from {
        opacity: 0%;
    } to {
        opacity: 1;
    }
}

.titre {
    animation: pulse 2S;
}
```

Pour un effet vraiment fluide vous pouvez structurer le code  comme ceci:
(Il faut que l'element qui commence soit le même que la fin)

```CSS
@keyframes pulse {
    0%, 100%{
        color: white;
    }50%{
        color: black;
    }
}

.titre {
    animation: pulse 3s infinite;
    color: white;
}
```

Pour toutes autres information aller voir le site :

[@KeyFrames](https://css-tricks.com/snippets/css/keyframe-animation-syntax/)


