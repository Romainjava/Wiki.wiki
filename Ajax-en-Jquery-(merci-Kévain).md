AJAX

AJAX is not a programming language.

AJAX is a technique for accessing web servers from a web page.

AJAX stands for Asynchronous JavaScript And XML.

```JS
let apiKey = 'qgzdigqd clé bidon exemple de clé'
let urlused='https://api.themoviedb.org/3/discover/movie?api_key='+ apiKey+"&language=fr-FR";
let root = 'https://image.tmdb.org/t/p/w200'; //taille = w200

//document.querySelector('.film').appendChild(img);
//jquery method injection AJAX
 $.ajax({
url:urlused,
success: function(result){
    let array = result.results; //results correspond à l'objet qui contient mon tableau de l'api
    console.log(array[0]);
    array.forEach(function( element, index ){

        //créer une balise container
         let container = document.createElement('article'); //création d'un élément
        container.classList="un-film"; //attribution d'une class

        // créer un  <p>
        let titre = document.createElement('p');
        titre.textContent = element.title;
        titre.className="mes-titres";

        // créer un balise img
        let image = document.createElement('img');
        image.src= root +element.poster_path; //modification de la source de l'img
        image.className="mes-images"

        let regis = document.createElement('div');
        regis.className = "imgP";
        


        // créer dans la balise p le synopsis
        let syno = document.createElement('p');
        syno.className="synopsis";
        syno.textContent = element.overview; // je récupére l'attribut overview de mon element
                                            //et je le met dans le content de ma balise syno

        container.appendChild(titre); //1er position
        container.appendChild(regis);//2eme position
        regis.appendChild(image); //3eme position
        regis.appendChild(syno); 
        document.querySelector('#film').appendChild(container); //itération à chaque éléments 
        //mon container est l'enfant de l'id film et il englobe
    });
}
});
```
Rendre les requêtes synchrones et permettre de communiqué entre elle que quand le chargement est effectué:

```JS
//Une fonction qui return une requête ajax entiere donc qui return les data de success et donnée tierce
function ajax1() {
    return $.ajax({
        url: urlused,
        success: function (unFilm) {
        }
    });
};
function ajax2() {
    return $.ajax({
        url: `https://api.themoviedb.org/3/movie/${name}/credits?api_key=` + apiKey,
        success: function (acteur) {
            console.log(acteur);

        }
    })
};
function ajax3() {
return $.ajax({
    url: `https://api.themoviedb.org/3/movie/${name}/videos?api_key=bbad9d275376358a8c117caf83f0cba0&language=fr-FR`,
    success: function (video) {
        
        
    }
});
};
//ceci me permet d'attendre que le code soit charger pour envoyé le code
//une fonction qui s'occupe de l'affichage grâce à .when  
//Quand les fonction qui contiennent les requêtes ajax sont effectué,
// le .done effectue la fonction d'affichage
//Les requêtes ajax renvoie un tableau de 3 elements, les DATA sont en index0 d'ou les args[0] dans la fonction
$.when(ajax1(), ajax2(), ajax3()).done(function (unFilm, acteur, video) { 

//affichage unFilm[0]
    let img = document.createElement('img');
    img.className = 'img-p2';
    img.src = root + unFilm[0].poster_path;

    let titre = document.createElement('h1');
    titre.className = 'titrep2';
    titre.textContent = unFilm[0].title;

    let syno = document.createElement('p');
    syno.className = "synopsis2";
    syno.textContent = unFilm[0].overview;

 
    acteur[0].cast.forEach(function (element, index) {
        if (index >= 0 && index <= 5) {
            let imgActor = document.createElement('img');
            imgActor.className = "acteurs";
            imgActor.src = 'https://image.tmdb.org/t/p/w200' + element.profile_path;
        }
       
    });
        //container de l'iframe
       divIframe.className ='trailer';
       divdediv.className ='theDiv';
        

        //trailer
        console.log("ICI VIDEO" + video[0].results.key);
        
        trailer.setAttribute('allowFullScreen', '');
        trailer.src = "https://www.youtube.com/embed/" + video[0].results[0].key;
        divIframe.appendChild(trailer);
        divdediv.appendChild(divIframe);


});
```

Simple requête ajax simplifié

```JS
function filtreListe() {
  $.ajax({
    url: "https://api.themoviedb.org/3/genre/movie/list",
    method: 'GET',
    data: {
      api_key: "ttttterezdzd exemple bidon",
      language: "fr-FR"
    },
    success: function (filtres) {
    ICI LES REQUETES A FAIRE
    }
  });
};

