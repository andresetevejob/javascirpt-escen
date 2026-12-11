# Formulaire et Evenements

## 1 - Definition des formulaires

Les formulaires sont des composants utilisés dans les pages web qui permettent aux utilisateurs, très souvent de soumettre des données vers l'application sur laquelle, ils sont connectés

Ex : 

- Inscription sur la plateforme
- Connexion
- Paiement en ligne

Pour ne citer que ces exemples.

## 2 - Representation du formulaire en HTML

Pour répresenter un formulaire dans une page HTML on utilise la balise `form`

Exple: `<form></form>`

## 3 - Exemple de composition d'un formulaire

```
<form>
 <label for="Name">Nom</label>
 <input type="text" id="name" name="name" placeholder="Votre nom" required/>
 <label for="Name">Email</label>
 <input type="text" id="email" name="email" placeholder="Votre adresse email" required/>
 <label for="message">Message</label>
 <textarea id="message" name="message" placeholder="Votre message" required></textarea>
<input type="submit" value="Envoyer">
</form>
```
### Description du formulaire

##### label
IL sert à définir un libellé pour le champ qui sera rempli par l'utilisateur
##### input
IL sert pour la saisie des données par l'utilisateur

* text : Pour saisir un texte
* password: Saisie de texte avec un contenu caché
* email: Saisie un texte de format email
* number: Saisie de nombre
* checkbox: afficher une case à cocher
* radio: afficher un bouton `radio`qui permet à l'utilisateur de cocher une case
* date: Saisie de date à l'aide d'un calendrier

##### textarea
IL sert pour la saisie de texte qui comporte plusieurs lignes
##### select
IL sert pour la création de liste déroulante où l'utilisateur peut sélectionner une option à partir d'une liste prédéfinie d'options.

## 4 - Récuperation de la valeur d'un champ

### 1 - utiliser la propriété value
```
<input type="text" id="nom" name="nom">
```
En Javascript
```
let baliseNom = document.getElementById("nom")
let nom = baliseNom.value
console.log(nom)
```


