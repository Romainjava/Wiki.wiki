### Exo de Sabrina corrigé en rajoutant une fonction pour évité une répétition de switch

```JAVA
  public static boolean isPair(String nbEnString) {
        
        boolean verif = true;
        switch(nbEnString.substring(nbEnString.length()-1)){
        case "0":case "2": case"4": case "6":case "8" : verif = true;
        break;
        default: verif = false;
        }

        return verif;
        
    }

    public static void main(String[] args) {
        int i = 0; // nbr d'essai 
        boolean verif = true;
        while (verif) {
            
            String[] tab= new String[3];
            
            for ( int j=0;j<tab.length;j++) {
                tab [j] = String.valueOf((int) (Math.random()*1001));
            }
            i++;
            
        if (isPair(tab[0])== true && isPair(tab[1])== true && isPair(tab[2])== false) {
                
                System.out.println(tab[0] + " " + tab[1] + " " + tab[2] + " ");
                verif = false;

            }
        }
        System.out.println(" Il en a trouvé " + i +" essais");
        }
    }
    ```

Voici les commentaires de l'ancien code obsolète:

```JAVA
        /*
             * int nb1=(int)Math.floor(Math.random()* 1001); int
             * nb2=(int)Math.floor(Math.random()* 1001); // nombre aleatoire int
             * nb3=(int)Math.floor(Math.random()* 1001);
             */
    /*
             * String nb1s = String.valueOf(nb1); String nb2s = String.valueOf(nb2); //
             * transformation en String String nb3s = String.valueOf(nb3);
             */



            //boolean verif1 = isPair(nb1s) ;
            
            /*
             * switch(nb1s.substring(nb1s.length()-1)){ case "0":case "2": case"4": case
             * "6":case "8" : verif1 = true; break; default: verif1 = false; }
             */
            //boolean verif2 = isPair(nb2s);
            
//            switch(nb2s.substring(nb2s.length()-1)){
//            case "0":case "2": case"4": case "6":case "8" : verif2 = true;
//            break;
//            default: verif2 = false;    
//            }
            //boolean verif3 = isPair(nb3s);
            
//            switch(nb3s.substring(nb3s.length()-1)){
//            case "0":case "2": case"4": case "6":case "8" : verif3 = true;
//            break;
//            default: verif3 = false;
//            }
```