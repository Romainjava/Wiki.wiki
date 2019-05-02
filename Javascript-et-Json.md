### Introduction:

Petit comparatif entre Javascript et Json:
En javascript un tableau nous allons le parcourir avec un `index` alors que
en JSON on va parcourir un tableau avec une `key`

Notabéné: Une `key` = `une  valeur`

Ex: `titre` est la `key` et en `valeur` il a `titre1`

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


UPDATE SEMAINE JSON AVRIL

```JS
//fetch = tu cible
//response = tu recupere une reponse puis tu la traite avec .json
//

//test de la requête fonctionne
/* fetch("client.json")
    .then(Response => Response.json())
    .then(data => console.log(data));
 */

/**
 * function qui prend en parametre mon url et une function nommé callback avec un parametre qui contient les informations data
 * je traite le cas d'erreur
 * @param {*} url 
 * @param {*} callback 
 */
function request(url, callback) {
    fetch(url || "")
        .then(response => {
            if (response.ok) {
                return response.json();
            }

        })
        .then(data => {
            callback && callback(data);
        })
}

//j'envoie une information qui est mon client.json et je le recupére avec la data qui est contenu dans callback
//si j'utilise l'option fléché => le "this" devient l'objet window est plus le click
request("client.json", function (d) {
    console.log(d.client[0].nom);
})
```

EVOLUTION DU CODE POUR SE RAPPROCHER DE L AJAX JQUERY

```JS
* @param {*} url 
 * @param {*} complete 
 */
function request(datas) {
    fetch(datas.url || "")
        .then(response => {
            if (response.ok) {
                return response.json();
            }

        })
        .then(result => {
            datas.complete && datas.complete(result);
        })
}


let object = {
    url: "client.json",
    complete: function (r) {
        r.client.forEach(element => {
            console.log(element.nom)
        });
    }
}


request(object);
```

POUR FINIR AVEC
```JS
function request(datas) {
    fetch(datas.url || "")
        .then(response => {
            if (response.ok) {
                return response.json();
            }

        })
        .then(result => {
            datas.complete && datas.complete(result);
        })
}


request({
    url: "client.json",
    complete: function (r) {
        r.client.forEach(element => {
            console.log(element.nom)
        });
    }
});
```
