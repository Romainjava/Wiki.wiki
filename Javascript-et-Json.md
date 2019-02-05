### Introduction:

Petit comparatif entre Javascript et Json:
En javascript un tableau nous allons le parcourir avec un `index` alors que
en JSON on va parcourir un tableau avec une `key`

Notabéné: Une `key` = `une  valeur`

**ex ** `titre` est la `key` et en `valeur` il a `titre1`

```JS
let films = [
    {
    titre:"un titre 1",
    auteur:"le réel",
    dateDeSortie:"Date de sortie",
    synopsis:" un synopsis",
    nombreEntree: 1500,  // un int
    },{
    titre:"un titre 2",
    auteur:"le réel 2",
    dateDeSortie:"Date de sortie 2",
    synopsis:" un synopsis 2",
    nombreEntree:2000,
    },{
    titre:"un titre 3",
    auteur:"le réel 3",
    dateDeSortie:"Date de sortie 3",
    synopsis:" un synopsis 3",
    nombreEntree:3000
    }
];
```