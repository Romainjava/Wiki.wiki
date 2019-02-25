source multiple dont openclassroom, ceci est en guise d'information personnel de mot clé, pour plus de renseignement, veuillez vous rendre sur le site source qui est 👍 
 

[Openclassroom](https://openclassrooms.com/fr/courses/918836-concevez-votre-site-web-avec-php-et-mysql/912799-transmettez-des-donnees-avec-lurl):

Former une URL pour envoyer des paramètres
Imaginons que votre site s'appelle`monsite.com`et que vous avez une page PHP intitulée `bonjour.php.` Pour accéder à cette page, vous devez aller à l'URL suivante :

`http://www.monsite.com/bonjour.php`

Jusque-là, rien de bien nouveau. Ce que je vous propose d'apprendre à faire, c'est **d'envoyer** des informations à la `pagebonjour.php.` Pour cela, on va ajouter des informations à la fin de l'URL, comme ceci :

`http://www.monsite.com/bonjour.php?nom=Dupont&prenom=Jean`

Ce que vous voyez après le point d'interrogation, ce sont des **paramètres** que l'on envoie à la page PHP. Celle-ci peut récupérer ces informations dans des variables. Voyez sur la figure suivante comment on peut découper cette URL.


![Graphique php](https://user.oc-static.com/files/215001_216000/215638.png)

Le point d'interrogation sépare le nom de la page PHP des paramètres. Ensuite, ces derniers s'enchaînent selon la forme`nom=valeur`et sont séparés les uns des autres par le symbole`&`.

`On peut écrire autant de paramètres que l'on veut ?`

En théorie, oui. Il suffit de les séparer par des & comme je l'ai fait. On peut donc voir une URL de la forme :

`page.php?param1=valeur1&param2=valeur2&param3=valeur3&param4=valeur4…`

La seule limite est la longueur de l'URL. En général il n'est pas conseillé de dépasser les **256 caractères**, mais les navigateurs arrivent parfois à gérer des URL plus longues. Quoi qu'il en soit, vous aurez compris qu'on ne peut pas non plus écrire un roman dans l'URL.


**Créer un lien avec des paramètres**
Maintenant que nous savons cela, nous pouvons créer des liens en HTML qui transmettent des paramètres d'une page vers une autre.

Imaginons que vous avez deux fichiers sur votre site :

`index.php(l'accueil) ;`

`bonjour.php.`

Nous voulons faire un lien de`index.php`qui mène à`bonjour.php`et qui lui transmet des informations dans l'URL, comme le schématise la figure suivante.

![lien entre index.php et bonjour.php](https://user.oc-static.com/files/215001_216000/215643.png)

Pour cela, ouvrez`index.php`(puisque c'est lui qui contiendra le lien) et insérez-y par exemple le code suivant :

```PHP
<a href="bonjour.php?nom=Dupont&amp;prenom=Jean">Dis-moi bonjour !</a>
```

> Comme vous le voyez, le`&`dans le code a été remplacé par`&amp`;dans le lien. Ça n'a rien à voir avec PHP : simplement, en HTML, on demande à ce que les`&`soient écrits`&amp;`dans le code source. Si vous ne le faites pas, le code ne passera pas la validation W3C.


Ce lien appelle la page`bonjour.php`et lui envoie deux paramètres :

`nom : Dupont ;`

`prenom : Jean.`

Vous avez sûrement deviné ce qu'on essaie de faire ici : on appelle une page`bonjour.php`qui va dire « Bonjour » à la personne dont le nom et le prénom ont été envoyés en paramètres.

Comment faire dans la page`bonjour.php`pour récupérer ces informations ? C'est ce que nous allons voir maintenant. ;-)

**Récupérer les paramètres en PHP**
Nous savons maintenant comment former des liens pour envoyer des paramètres vers une autre page. Nous avons pour cela ajouté des paramètres à la fin de l'URL.

Intéressons-nous maintenant à la page qui réceptionne les paramètres. Dans notre exemple, il s'agit de la page`bonjour.php.` Celle-ci va automatiquement créer un `array` au nom un peu spécial :`$_GET`. Il s'agit d'un `array` **associatif**, dont les clés correspondent aux noms des paramètres envoyés en URL.

Reprenons notre exemple pour mieux voir comment cela fonctionne. Nous avons fait un lien vers `bonjour.php?nom=Dupont&prenom=Jean`, cela signifie que nous aurons accès aux variables suivantes :

[GET](http://prntscr.com/mpyfv7)

Nom :                 Valeur :

`$_GET['nom']`        `Dupont`

`$_GET['prenom'] `    `Jean`


On peut donc récupérer ces informations, les traiter, les afficher, bref faire ce que l'on veut avec.


`<p>Bonjour <?php echo $_GET['prenom']; ?> !</p>`
Ici, nous affichons le prénom qui a été passé dans l'URL. Bien entendu, nous avons aussi accès au nom. Nous pouvons afficher le nom et le prénom sans problème :

`<p>Bonjour <?php echo $_GET['prenom'] . ' ' . $_GET['nom']; ?> !</p>`

Comme vous le voyez, j'en ai profité pour faire une petite concaténation, comme nous avons appris à le faire. Ce code que vous voyez là n'est pas bien complexe : nous affichons le contenu de deux cases de l'array`$_GET`. C'est vraiment très simple et il n'y a rien de nouveau. Tout ce qu'il faut savoir, c'est qu'on peut retrouver les paramètres envoyés dans l'URL grâce à un array nommé`$_GET`.


**En résumé**
Une URL représente l'adresse d'une page web (commençant généralement par`http://`).

Lorsqu'on fait un lien vers une page, il est possible d'ajouter des paramètres sous la forme`bonjour.php?nom=Dupont&prenom=Jean`qui seront transmis à la page.

La page`bonjour.php`dans l'exemple précédent recevra ces paramètres dans un `array` nommé`$_GET` :

`$_GET['nom']`aura pour valeur` « Dupont » `;

`$_GET['prenom']`aura pour valeur `« Jean »`.

Cette technique est très pratique pour transmettre des valeurs à une page, mais il faut prendre garde au fait que le visiteur peut les modifier très facilement. Il ne faut donc pas faire aveuglément confiance à ces informations, et tester prudemment leur valeur avant de les utiliser.

La fonction`isset()`permet de vérifier si une variable est définie ou non.

Le **transtypage** est une technique qui permet de convertir une variable dans le type de données souhaité. Cela permet de s'assurer par exemple qu'une variable est bien un`int`(nombre entier).