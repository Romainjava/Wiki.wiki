### Example effectué en cours: 
```JAVA
		public static void main(String[] args) {
		int[] tab; //declaration
		tab = new int[5]; //instanciation
		tab[0] = 2; // [0] est l'index(position) et 2 est la valeur attribué à cette case


		System.out.println(tab[0] +"ceci sera supprimé"); //[I@7852e922 adresse mémoire
														  
                                                                 //I pour int @ qui pointe vers la mémoire 7852e922

		for(int i = 0; i<tab.length; i++) {
			tab[i] = (int)(Math.random()*1000);
			System.out.println(tab[i]); // le ; dit "fin d'instruction 
		} 
```


```JAVA
 public static void affichage(int tab[]) { //1er version
		for (int i = 0; i < tab.length; i++) {
			System.out.println(tab[i]);
		}
	}
	
	public static int[] randomMath() {  //1er version
		int tab[] = new int[5];
		for (int i = 0; i < tab.length; i++) {
			tab[i] = (int)(Math.random()*1000);
		}
		return tab;
	} 


	public static void main(String[] args) {
			int[] tabTest= randomMath(5); 1er version  
                       //fonction qui a un retour = on stock dans une variable

			affichage(tabTest); lié au 1er essai  
                      //fonction sans retour + en argument tabTest


```


