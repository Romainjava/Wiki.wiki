Exercice de la voiture et du parking:

Class Voiture:

```JAVA
public class Voiture {
	//attribut
	private String couleur;
	private String marque;
	private int porte=3;

	public Voiture(String marque) {
		System.out.println("creation d'une voiture de marque :" + marque);
		this.marque = marque;
	}

	public String getCouleur() {
		return couleur;
	}
	public void setCouleur(String couleur) {
		this.couleur = couleur;
	}
	public String getMarque() {
		return marque;
	}
	private void setMarque(String marque) { //on a mis en private pour l'exemple
		this.marque = marque;
	}
	public int getPorte() {
		return porte;
	}
	public void setPorte(int porte) {
		this.porte = porte;
	}
	public void affiche() {
		System.out.println(couleur + " "+ marque+ " "+ porte );

	}
	public static void affiche3(Voiture uneVoiture){ // static pas besoin d'instancié comme exemple "Array.toString()
		System.out.println(uneVoiture.couleur + " "+ uneVoiture.marque+ " "+ uneVoiture.porte );

	}
}
```

Main de l'exo Voiture:

```JAVA
public class MainClass{
	
	static Scanner sc = new Scanner(System.in);

	//Ma methode aura comme type de retour l'objet Voiture
        //saisieVoiture correspond au return "maVoiture"
	public  static Voiture saisieVoiture() {
		
		System.out.println("Indiquez la marque");
		String userEntry = sc.nextLine();

		Voiture maVoiture = new Voiture(userEntry);

		System.out.println("indiquez une couleur");
		userEntry = sc.nextLine();
		maVoiture.setCouleur(userEntry);


		System.out.println("Votre voiture à t'elle 5 portieres ? ");
		userEntry = sc.nextLine();
		if(userEntry.equals("oui")) {
			maVoiture.setPorte(5);
		}

		
		return maVoiture;
		
	}

	public static void affiche2(Voiture uneVoiture){
		System.out.println(uneVoiture.getCouleur() + " "+ uneVoiture.getMarque()+ " "+ uneVoiture.getPorte() );
	}

//	public static void essaiBatmobil() {
//		Voiture batmobil = new Voiture("Waynes");
//
//		batmobil.setCouleur("noire");
//	 //ctrl clic gauche pour acceder aux getter and setters */
//
//		//3 type pour afficher
//		batmobil.affiche();
//		affiche2(batmobil);
//		Voiture.affiche3(batmobil);
//	}


	public static void main(String[] args) {
		//essaiBatmobil();

		System.out.println("Combien de voiture voulez-vous ?");
		int usEnt = sc.nextInt();
		sc.nextLine();
		//Creation d'un tableau d'objet
		Voiture[] parking = new Voiture[usEnt];
		
                //ma boucle qui itére sur l'entrée utilisateur
                // et qui ajoute dans mon objet parking saisie voiture
                // qui est le nombre d'objet qui sera crée
		for (int i = 0; i < usEnt; i++) {
			parking[i] = saisieVoiture();
		}
		//System.out.println(Arrays.toString(parking));
		
		//for:each pour afficher un tableau d'objet
                //Il prend un type (en l'occurence l'objet Voiture)
                //On lui assigne un nom et on le fait itéré sur parking[]
		for(Voiture voiture : parking) {
			voiture.affiche();
			
		}
	}
}
```