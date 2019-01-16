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




