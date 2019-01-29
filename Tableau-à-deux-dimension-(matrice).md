### Exercice réalisé en cours:

Petit logo représentant les matrices

![Matrice](https://cdn.discordapp.com/attachments/527860097788149761/539721964009422848/wikiromain.png)

```JAVA
import java.util.Arrays;

public class ExoMatrice {
	/**
	 * fonction qui a pour parametre  un entier T qui genere
	 *  une matrice aleatoire (compris entre 0 et 100)
	 *  
	 *  une fonction qui a pour parametre une matrice et qui affiche cette matrice
	 * @param args
	 */

	public static int[][] matriceAlea(int ligne, int colonne, int aleaMax) {
		//j'ai rentré en argument ma ligne, ma colonne que je peux passer en para
		//j'ai crée un argument pour modifier ma fonction "nbAlea" qui se nomme aleaMax

		int[][] tab = new int[ligne][colonne];
		for (int i = 0; i < ligne; i++) {
			for (int j = 0; j < colonne; j++) {

		//tab[i][j] += nbAlea(aleaMax); 1er façon procédés

		tab[i][j] += (int)(Math.random()*aleaMax);
		//ma deuxieme façon qui me permet de supprimer la fonction supperflu qui est "nombre alea"

		/*System.out.println("i = "+ i + " j = "+ j);
		System.out.println("table de i"  + Arrays.toString(tab[i]));
		System.out.println("element i j " + tab[i][j]); */
		// les syso sont la pour detailler tour par tour leurs valeurs
			}

		}

		return tab;
	}

	public static void affiche(int[][] tab) {
		for(int i=0; i <tab.length; i++) {
			int[] ligne = tab[i];
			//je décompose mon code ou j'aurai pû faire j < tab[i] dans ma boucle
			//je dis que j doit parcourir la longueur de tab [i]

			for(int j=0; j<ligne.length; j++) {
				System.out.print(tab[i][j]+ " ");
			}
			System.out.println();
		}

	}
	/**
	 * Fonction qui me retourne le nombre aleatoire entre 0 et max
	 * 
	 * @param max
	 * @return
	 *
	public static int nbAlea(int max) {
		return (int)(Math.random()*max);
		// on peut directement return sans avoir besoin de crée une nouvelle variable
		// et le renvoyé dans nbAlea en argument "Max"
	 * 
	 * Ma fonction devient obsoléte vu que je déclare Math random dans ma fonction
	 * matriceAlea
	}
	 */
	public static void main(String[] args) {
		int[][] tab = matriceAlea(3, 5, 10);
		//le 3 correspond à l'argument ligne
		// le 5 correspond à l'argument colonne
		// le 10 correspond à l'argument aleaMax
		affiche(tab);

	}

}
```