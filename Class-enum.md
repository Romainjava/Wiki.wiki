Une énumération se déclare comme une `classe`, mais en remplaçant le mot-clé class par `enum`. Autre différence : les énumérations héritent de la classe `java.lang.Enum`.

Voici à quoi ressemble une énumération :

```JAVA
public enum Constructeur {
  HONDA,
  FIAT,
  FORD,
  TOYOTA;	
}
```
Rien de difficile ! Avec cela, vous obtenez une structure de données qui encapsule quatre « objets ». En fait, c'est comme si vous aviez un objet `HONDA`, un objet `FIAT`, un objet `FORD `et un objet `TOYOTA` partageant tous les mêmes méthodes issues de la classe `java.lang.Object` comme n'importe quel autre objet : `equals(), toString()`, etc.

Vous constatez aussi qu'il n'y a pas de déclaration de portée, ni de type : les énumérations s'utilisent comme des variables statiques déclarées public : on écrira par exemple `saisie.` De plus, vous pouvez recourir à la méthode `values()` retournant la liste des déclarations de l'énumération dont vous trouverez un exemple à la figure suivante et sur son code :

```JAVA
    public static Constructeur saisie() {
        Scanner scanner = new Scanner(System.in);
        Constructeur reponse = null;
        String saisie = scanner.nextLine().toUpperCase();
        for(Constructeur marque : Constructeur.values()) {
            if(saisie.equals(marque.toString())) {
                reponse = marque;
                break;
            }
            else {
                System.out.println("ICI LE ELSE");
                reponse = Constructeur.PROTOTYPE;
            }
        }
```

EN RÉSUMÉ:

* Une énumération est une classe contenant une liste de sous-objets.

* Une énumération se construit grâce au mot clé enum.

* Les enum héritent de la classe java.lang.Enum.

* Chaque élément d'une énumération est un objet à part entière.

* Vous pouvez compléter les comportements des objets d'une énumération en ajoutant des méthodes.


CF OPENCLASSROOMS