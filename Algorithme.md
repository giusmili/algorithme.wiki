# Algorithme: pour mieux programmer
**Définition** : Un algorithme est une suite finie d’opérations élémentaires, à appliquer dans un ordre déterminé, à des données. 
Sa réalisation permet de résoudre un problème donné. 
### Exemple 
![algo](https://github.com/giusmili/algorithme/blob/master/controle-algo.PNG)
### Faisons simple écrire un programme
Ecrire un programme qui ´echange la valeur de deux variables. Exemple, si
```
  a = 2 et b = 5, 
  le programme affichera 
  5 et 2 par leur variable a et b
```
### Détail
1. Un algorithme doit être lisible de tous. Son intérêt, c’est d’être codé dans un langage informatique
afin qu’une machine (ordinateur, calculatrice, etc.) puisse l’exécuter rapidement et efficacement
2. Les trois phases d’un algorithme sont, dans l’ordre :

* (a) l’entrée des données
* (b) le traitement des données
* (c) la sortie des résultats
### Autrement dit : initialisation, condition et test
### Variable, affectation
**Définition** : Lors de l’exécution d’un algorithme, on va avoir besoin de stocker des données, voire des
résultats. Pour cela, on utilise des variables.
On attribue un nom à chaque variable.
### Remarque
1. Une variable est comme une boîte, repérée par un nom, qui va contenir une information. Pour utiliser
le contenu de cette boîte, il suffit de l’appeler par son nom.
2. Dans l’écriture d’un algorithme, on prendra l’habitude de préciser des le départ le nom des variables
utilisées en indiquant leur type (nombre, chaîne de caractère, liste, etc.). Cette étape est appelée
déclaration des variables.
### Exemple dans un langage de programmation
```
 var nom=String('Javascript');
 var date=Number(1996);
 var table=Array[];
```
Dans cette exemple on a initialisé les variables par leur nom, type et valeur
### On reprend le premier exemple d'algorithme vu au début
```
boissons=[coca,café,eau,sprite]
a=0
b=1
c=2
d=3

prix_total=1
compteur=0;
pièce=0;
choisir une boisson : a
mettre pièce
	si pièce<prix_total alors
	compteur=piece
	 	afficher piece
	tant que compteur<prix_totale
		ajouter une pièce
	compteur=compteur+1
		Afficher compteur
	si pièce>=prix_totale alors
		donner boisson
```
Traduit en langage parlé peut être un peu robotisé l'exemple semble plus claire
## La condition
Une condition est une expression qui peut prendre l’une des deux valeurs suivantes vrai ou faux. On dit également que c’est une valeur de type “logique” ou “booléen”.
Les principaux opérateurs de comparaison que vous rencontrerez sont les suivants :
* ( = ) (affectation)
* ( + ) (addition ou concaténation pour Javascript)
* ( - ) ( soustraire)
* ( += ) (ajouter)
* ( -= ) (déduire)
* ( ++ ) (incrémenter)
* ( -- ) (décrémenter)
* ( != ) (différent de)
* ( == ) (strictement égale à la valeur)
* ( === ) (strictement égale à la valeur et type)
* ( > ) (supérieur)
* ( < ) (inférieur)
* ( >= ) (supérieur égale)
* ( <= ) (inférieur égale)
* ( && ) (ET expression logique)
* ( || ) (OU expression logique)
## Définition
Un test est une instruction qui permet d’effectuer un traitement différent selon qu’une condition est vérifiée ou non
## Première forme
```
 si condition alors
  ...instructions
 fin si
```
## Deuxième forme
```
 si condition alors
...instructions 1
sinon
...instructions 2
fin si
```

**Si la condition est vraie**, l’algorithme effectuera les “instructions 1” puis passera aux instructions situées après le “fin si”.
**Si la condition est fausse**, l’algorithme effectuera les “instructions 2” puis passera aux instructions situées après le “fin si”.
## Exemple
```
 variables
...âge, prix : entier
début algorithme
...afficher "entrez votre âge :"
...lire âge
...si âge < 16 alors
......afficher "vous bénéficiez du tarif réduit"
......prix prend la valeur 10
...sinon
......afficher "vous ne bénéficiez pas du tarif réduit"
......prix prend la valeur 16
...fin si
...afficher "vous devez payer", prix, "euros"
fin algorithme

```
## Explication
Si vous entrez 15 comme âge, vous obtiendrez le résultat suivant :
_…Vous bénéficiez du tarif réduit_
_…Vous devez payer 10 euros_
Si vous entrez 16 comme âge, vous obtiendrez :
_…Vous ne bénéficiez pas du tarif réduit_
_…Vous devez payer 15 euros_