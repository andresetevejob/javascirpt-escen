# Fondamentaux

### 1 - Environnement de travail

* Installation de Vscode
* Installation de liveserver plugin

### 2  - Hello world

* créer un dossier tp0
* créer un fichier index.html dans vscode
* créer un fichier script.js dans le projet
* contenu du fichier script.js
```
 console.log("Hello world");
```
* Les pièges

```
 - oublier de renseigner le lien du fichier script dans la page index.html, cela ne fera pas apparaître le texte
 - oublier de mentionner l'extension .js, le programme ne saura quel fichier charger
 - Mauvaise saisie du nom de la nom fonction : Console.log, console.Log,  etc...
```

* Explication du programme

L'instruction console.log : permet d'afficher du texte dans la console du navigateur. Elle est très souvent utiliser pour le debogage des programmes en javascript.

### 3 - Les variables

Elles permettent de stocker le contenu de différents types de valeurs dans un programme en javascript

#### - Déclaration des variables

##### Pour déclarer une variable, nous avons les différents mots clés :

- let : portée locale
- const : lorsque la variable ne pas changer durant toute l'execution du programme
- var : portée globale dans tout le programme

##### Nommage de la variable

- let produit;
- const REMISE;

##### Affectation de la valeur avec `=`

exemple : 
- let produit = 'apple';
- const REMISE = 0.2;
- let prix = 20;

##### Règles de nommage

* Premier caractère : uniquement une lettre (a-z, A-Z, y compris certains caractères Unicode), _ ou $. Jamais un chiffre.
* Caractères suivants : lettres, chiffres (0-9), _ ou $. Les espaces, tirets (-) et points (.) sont interdits.
* Sensibilité à la casse : score et Score sont deux variables différentes.
* Mots réservés interdits : tu ne peux pas utiliser les mots clés du langage comme let, const, var, function, return ou class.

###### Bonnes pratiques

* camelCase : pour les nom des variables, des fonctions
* UPPER_SNAKE_CASE : utilisé pour les constantes exple : REMISE
* Nom clairs, explicites et qui tiennent en un mot 

#### - Les types simples

* booleén (boolean) : true, false
* nombre (number): 999, 0.12, -9.99
* chaîne de caractères (string): 'T-shirt'
* undefined
* null

##### Exerice-1 :
```
Ecrire la déclaration des variables suivantes :
 * nom de type chaîne de caractères avec la valeur Julien
 * age de type number avec la valeur 18
```
 

#### - Les operateurs

* Affectation `=`
* Arithmetique 
```
Addition : +
Soustraction: - 
Multiplication : *
Division : /
```
* Logique
```
&& : ET
|| : OU
!  : NON
```

* Comparaison
```
>   : "inférieur"
<   : "supérieur"
==  : "egalité laxiste"
=== : "égalité stricte"
```


#### - Les conditions

ILs permettent au programme de prendre des décisions en fonction des données qui sont fournies
```
si prix > 150 alors
 faire une remise de 15%
sinon
  appliquer le tarif normal
```
Les conditions : if, else

```
if(expression){
    // instruction
}else{
    // instruction
}
```

* Conditions avec multiples alternatives
```
Exple : 
if(prix>120){
    remise = 10
}else if{
    remise = 5
}else{
    remise = 0
}
remise;
```
##### Exerice-2 :

Scénario d'envoi d'email (marketing automation)

* Objectif: Envoyer un e-mail promotionnel à un client en fonction de 
son comportement

* Ennoncé :
Vous parametrez un outil de marketing automation.ecrivez un script qui determine
si un utilisateur doit recevoir un code promo de relance

Pré-requis:

- Créer un dossier exercice-2
- A l'intérieur du dossier exercice-2, créer un fichier index.html et un fichier script.js
- Lier le fichier script.js au fichier index.html

1 . Déclarez les variables du profil client:

*  prenomClient (chaîne de caractères) : "Julien"
*  estAbonneNewsLetter (booléen): true
* panierAbandonne (booléen): true
*  montantPanier (nombre): 85
*  nombreAchatsPasses (nombre): 0

2 . Appliquez les règles de ciblage avec les conditions et les opérateurs

* Règle 1: Le client n'est pas abonné à la newsletter

	* Règle 1 : Si le client n'est pas abonné à la newsletter (!estAbonneNewsletter), affichez "Envoi impossible : [prenomClient] n'a pas accepté les e-mails marketing (RGPD)."
	* Règle 2 : Sinon, si le client a un panierAbandonne ET que le montantPanier est supérieur ou égal à 50, affichez "Envoyer l'e-mail 'Votre panier vous attend' avec un code promo de 10 % à [prenomClient]."
	* Règle 3 : Sinon, si le nombreAchatsPasses est égal à 0 OU que le montantPanier est inférieur à 50, affichez "Envoyer l'e-mail de bienvenue avec livraison offerte à [prenomClient]."
	* Règle 4 : Dans tous les autres cas, affichez "Aucune action requise pour [prenomClient]."

3 . Utiliser l'instruction console.log pour l'affichage des resultats



#### - Les tableaux

Précédement, nous avons manipulé les types de données scalaire, c'est à dire des types qui ne peuvent prendre qu'une seule valeur. Les tableaux quant à eux, sont des types de données non scalaire. IL peuvent prendre plusiseurs valeurs

##### Caracteristiques d'un tableau:

- Stocker plusieurs valeurs
- Des valeurs de différents type
- Le tableau possède une taille

##### Declaration d'un tableau

```
let products = ["apple","pc", "playstation"]
```

##### Accéder aux éléments d'un tableau
```
console.log(products[0])
```


##### Ajouter un élément dans le tableau
```
products.push("casque")
```

##### Retirer un élément du tableau
```
let p = produits.pop();
```
##### Afficher la taille des éléments d'un tableau
```
console.log(produits.length)
```

##### Modifier un élément du tableau
```
produits[1] = "Books"
```


##### TP Manipulation des données tableaux

let emailClients = ["j@test.fr","f@essai.fr","007","pl@test.fr"]

- Retirer la valeur "007" du tableau
- Afficher la taille du tableau
- Afficher la deuxième valeur du tableau


#### - Les boucles

* for :

Qu'est-ce qu'une boucle ?
Une boucle permet de répeter plusieurs fois une séquence d'instuctions.

Pour afficher les nombres de 1 à 3 dans la console JavaScript, on pourrait utiliser les instructions suivantes:

```
console.log(1);
console.log(2);
console.log(3);
```
Et ça fonctionne très bien !

Par contre, le code deviendrait très fastidieux à écrire (et à lire) dans le cas où on voudrait afficher les nombres de 1 à 10000 !

Pour ce genre de répétition, le mot-clé for permet de définir une seule fois les instructions qui doivent êtres répétées, puis de spécifier combien de fois on souhaite qu'elles soient répétées.

Pour afficher les nombres de 1 à 10000, il suffit donc d'écrire le code suivant:


```
for ( var monNombre = 1; monNombre <= 10000; monNombre++ ) {
  console.log( monNombre );
}

```

* Syntaxe:
```
for( /* initialisation */ ; /* condition */ ; /* incrémentation */ ) {
  /* instructions à répeter */
}
```

#### - Fonctions

* Introduction
Comme en mathématiques, une fonction transforme des paramètres (en "entrée") en une valeur de résultat (la "sortie"), lorsqu'elle est appelée. Avant de pouvoir l'appeler, on la définit par une suite d'instructions qui déterminera cette valeur de résultat, en fonction des paramètres qui lui seront passés.

* Syntaxe

```
  nomFonction(param1,param2){
    // instruction
    return value;
  }
```
