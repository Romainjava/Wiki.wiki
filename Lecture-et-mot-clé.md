# Execution d'une application Java
## 1. Squelette d’une application

 Une application est composée au minimum d’un fichier .class qui doit lui-même contenir au minimum le point d’entrée de l’application, la méthode main().

Les classes qui ne contiennent pas la méthode main() sont nommées classes auxiliaires.

La méthode main() est le premier élément appelé par la machine virtuelle Java au lancement de l’application.

Idéalement, la méthode main() peut ne contenir qu’une seule instruction.

### public

Modificateur d’accès utilisé pour rendre la méthode accessible à l’ensemble des autres classes et objets de l’application, et également pour que l’interpréteur Java puisse y accéder de l’extérieur au lancement de l’application.

### static

Modificateur d’accès utilisé pour définir la méthode main() comme étant une méthode de classe. La machine virtuelle Java peut donc appeler cette méthode sans avoir à créer une instance de la classe dans laquelle elle est définie.

### void

Mot clé utilisé pour indiquer que la méthode est une procédure qui ne retourne pas de valeur.

### main

Nom de la méthode principale. C'est un mot réservé.

### Boucle for:
Le rôle des boucles est de répéter un certain nombre de fois les mêmes opérations. Tous les programmes, ou presque, ont besoin de ce type de fonctionnalité. Nous utiliserons les boucles pour permettre à un programme de recommencer depuis le début, pour attendre une action précise de l'utilisateur, parcourir une série de données, etc.

Une boucle s'exécute tant qu'une condition est remplie. Nous réutiliserons donc des notions du chapitre précédent !
### intialisation, condition, incrémentation https://www.supinfo.com/articles/single/3615-boucles-java
