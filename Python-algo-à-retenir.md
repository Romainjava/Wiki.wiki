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