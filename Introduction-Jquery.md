**JQUERY**
```JS
$(function () { //le $ permet de lancer le document que quand il est ready

$("h1").addClass("blue"); //ajoute une classe en jquery par défault en css blue = bleu

    $("#melon").click(function () {
        let stock = $("#input").val(); //val() cas particulier pour les input ajoutez du texte
        
        //condition qui permet de rien rajoutez quand c'est vide
        if (stock == "") {
            alert("vide");
        } else {
            stock = '<li>' + stock + '</li>';
            $('ul').append(stock);
            $("#input").val("");
        }
        console.log(stock);
    });

    $("#color").click(function(){ //toggle permet
        $("h1").toggleClass("red");
        $("h1").toggleClass("blue");
        $("li:first").fadeToggle("slow","linear"); 
        //fadetoggle = bien, permet de faire disparaite sur le toggle du button
        //li:first prend le 1er li de la liste
    })
	//le faite de mettre une function dans une function fait que la 1er ne s'effectuera pas tant que son enfant n'as pas fini


});
```

**INDEX HTML:**

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" type="text/css" href="css/style.css">
    <title>Document</title>
</head>

<body>

    <main>
        <h1>Tel un abricot</h1>
        <section>
            <ul>

                <li>poire</li>
                <li>fraise</li>
                <li>pomme</li>
            </ul>
            <input id="input">
            <button id="melon">Ajouter</button>
            <button id="color">Couleur</button>

        </section>
    </main>

    <script src="js/jq.js"></script>
    <script src="js/main.js"></script>
</body>

</html>
```

**CSS**

```CSS
.red{
    background-color: red;
}
.blue {
    background-color: blue;
}
```
