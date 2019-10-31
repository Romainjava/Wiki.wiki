### Inversion de chaine
```Python
"""
Concevoir un algorithme qui saisit
 un nombre entier positif et qui le convertit en base 2, le résultat étant donné sous forme d'une chaîne de caractères.
"""

entier = int(input('afficher un entier positif'))
reste = 0
chaine=""
chaine_inverse = ""
longueur = 0
while(entier > 0):
    reste = entier%2
    chaine += str(reste)
    entier = entier//2
    longueur +=1

for i in range(longueur): #Inversion d'une chaine de caractère    
    indice = longueur -1 -i
    chaine_inverse += chaine[indice]
    
print(chaine_inverse)
```

## Calculer au demi point suppérieur
```Python
nbr1 = input("Veuillez saisir la 1er moyenne")
nbr2 = input("Veuillez saisir la 2eme moyenne")
nbr3 = input("Veuillez saisir la 3eme moyenne")
calcul = (float(nbr1) + float(nbr2) + float(nbr3)) / 3
moyenne = round(calcul*2)/2
print("Voici votre moyenne " + str(moyenne))
```

## Écrire un programme qui saisit une somme d'argent (on se limitera à 10 e) et qui détermine comment la constituer avec des pièces de 2; 1; 0,5; 0,2; 0,1; 0,05; 0,02 et 0,01 e... en utilisant le moins de pièces possibles !
```Python
def DIV(argent,piece):
    return argent//piece

def MOD(argent,piece):
    return argent%piece
        

n=float(input("entrez une somme d'argent")) #8.53
n=n*100 #pour pouvoir convertir en centimes
#piece de 2€
p=DIV(n,200) #4 pieces de 2euros donc 8€
print("il y'a ",int(p)," de pieces de 2€")
#reste de la division apres avoir enlever les pieces de 2€
n=MOD(n,200) #n = 53centimes

#piece de 1€
p=DIV(n,100)#p = 0
print("il y a ",int(p)," de piece de 1€")
#il reste a calculer
n=MOD(n,100) #n = 53 centimes

 #piece de 0.5€
p=DIV(n,50)#p = 1
print("il y a ",int(p)," de piece de 0.5€")
#il reste a calculer
n=MOD(n,50) #n = 3 centimes = 0.03 €

 #piece de 0.2€
p=DIV(n,20)#p = 0
print("il y a ",int(p)," de piece de 0.2€")
#il reste a calculer
n=MOD(n,20) #n = 3 centimes

 #piece de 0.1€
p=DIV(n,10)#p = 0
print("il y a ",int(p)," de piece de 0.1€")
#il reste a calculer
n=MOD(n,10) #n = 3 centimes

 #piece de 0.05€
p=DIV(n,5)#p = 0
print("il y a ",int(p)," de piece de 0.05€")
#il reste a calculer
n=MOD(n,5) #n = 3 centimes

#piece de 0.02€
p=DIV(n,2)#p = 1
print("il y a ",int(p)," de piece de 0.02€")
#il reste a calculer
n=MOD(n,2) #n = 1 centimes

 #piece de 0.01€
p = round(n,0)
print("il y a ",int(p)," de piece de 0.01€")
#il reste a calculer
n=MOD(n,1) #n = 0 centimes
```

## Concevoir un algorithme qui saisit une chaîne de caractères uniquement
composées de 1 et de 0, considérée comme l'écriture d'un nombre en base 2,
et qui donne l'écriture décimale de ce nombre.

```Python
chaine = "11010010"
longueur = len(chaine)
chaine_inverse=""
indice = 0
calcul=0
for i in range(longueur):
    indice = longueur - i -1
    chaine_inverse += chaine[indice]
    

for i in range(longueur):
    print("valeur de i ",i)
    calcul += int(chaine_inverse[i]) *2**i
    print("valeur de la somme ",calcul)
```

## Conversion en chiffre Romain

```Python
un = "I"
cinq = "V"
dix = "X"
cinquante = "L"
cent = "C"
result = ""
for nbr in range(101):    
    dizaine = nbr//10
    unite = nbr - dizaine *10
    # Unité de 0 jusqu'à 9
    if unite < 4 :
        result = un*unite
    elif unite == 4:
        result = un + cinq
    elif unite < 9 :
        result = cinq + un * (unite-5)
    elif unite == 9:
        result = un + dix        
    #les dizaines
    if dizaine < 4 :
        result = dix * dizaine + result
    elif dizaine == 4:
        result = dix + cinquante + result
    elif dizaine < 9:
        result = cinquante + (dix * (dizaine - 5)) + result
    elif dizaine == 9:
        result = dix + cent + result
    elif dizaine == 10:
        result = cent
    print(nbr,result)
```
## Matrice tableau

```Python
"""
Matrice
Réaliser un algorithme qui permet de saisir une matrice. 

L'algorithme doit dans un premier lieu demander le nombre de ligne et le nombre de colonne.

Puis il demande la saisie pour chaque élément de la matrice.

Enfin il affiche la matrice.
"""
nb_ligne = int(input("Saisir le nombre de ligne"))
nb_colonne = int(input("Saisir le nombre de colonne"))
matrice = []

for i in range(nb_ligne):
    print("début de la boucle i:",i,"matrice", matrice)
    tab = []
    for j in range(nb_colonne):
        tab.append(int(input("entrez une valeur en entier")))
      #  print("j:",j, "tab", tab)
     #   input()
    matrice.append(tab)
    #print("fin de la boucle i:",i, "mtrice", matrice)
   # input()
    
for ligne in matrice:
    print(ligne)


algo: matrice
role: utilisateur saisie le nombre de ligne et de colonne et doit les remplir
variable:
nb_ligne:entier
nb_colonne:entier
matrice: tableau à vide
tab: tableau à vide

DEBUT
    POUR i DE 0 à nb_ligne FAIRE
        tab<-[]
        POUR J DE 0 à nb_colonne FAIRE
            tab.étendre(entier(saisir("entrez une valeur en entier")))
        FIN POUR
        matrice.étendre(tab)
    FIN POUR
    
    POUR ligne PARCOURANT matrice FAIRE
        afficher(ligne)
    FIN POUR
FIN
```
## tri à bulle
```Python
"""
Faire une recherche sur le tri à bulle, comprendre ce que fais cet algorithme.

Réaliser une trace sur l'application du tri à bulle sur le tableau suivant : 
    
"""
tab = [100,57,86,39,92,34]
long = len(tab)
for i in range(long):
    print("etape i",i)
    for j in range(0, long-i-1):
        print("etape j",j, long-i-1)
        print("je test",tab[j],">", tab[j+1])
        if tab[j] > tab[j+1] :
            tab[j], tab[j+1] = tab[j+1], tab[j]
            print("je permute",tab[j], tab[j+1])
        print("voici tab",tab)
        input()
```
### Exercice 4 : Repérage des tokens dans une chaîne de caractères
```Python
sep = "*;:'."
chaine = "Le printemps;est pour bientôt mais : il faut attendre l’hiver"
def indexOfStep(chaine,sep):
    indice = 0
    valeur = -1
    while indice < len(chaine):        
        for lettre in sep:
            if valeur == -1:
                #astuce pour pas être out du tableau car le for fini toujours ses tours contrairement au while
                if chaine[indice] == lettre:
                    valeur = indice
                    indice = len(chaine)   
        indice += 1        
    return valeur   
print(indexOfStep(chaine,sep))
```