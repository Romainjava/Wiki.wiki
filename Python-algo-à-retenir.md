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