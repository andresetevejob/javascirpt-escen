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
Cette méthode fonctionne pour la plupart des champs
* input de type text, password, email;
* textarea
* select


### 2 - utiliser la propriété checked

* Pour la récuperation des valeurs des cases à cocher
```
<input type="checkbox" id="accepter" name="accepter">
```

```
let baliseAccepter = document.getElementById("accepter")
let accepter = baliseAccepter.checked
console.log(accepter); // affiche true ou false
```

* Récuperer les valeurs des boutons radio

```
label>Préférence de couleur :</label>
<input type="radio" id="red" name="couleur" value="red" checked>
<label for="red">Rouge</label>
<input type="radio" id="blue" name="couleur" value="blue">
<label for="blue">Bleu</label>
<input type="radio" id="green" name="couleur" value="green">
<label for="green">Vert</label>
```

```
let baliseCouleur = document.querySelectorAll('input[name="couleur"]')
let couleur = ""
for (let i = 0; i < baliseCouleur.length; i++) {
    if (baliseCouleur[i].checked) {
        couleur = baliseCouleur[i].value
        break
    }
}
console.log(couleur) // affiche la valeur du radio coché
```

## 5 - Soumettre le formulaire

```
<form>
    <!-- champ nom -->
    <label for="nom">Nom</label>
    <input type="text" id="nom" name="nom" placeholder="Votre nom">

    <!-- champ email -->
    <label for="email">Email</label>
    <input type="email" id="email" name="email" placeholder="Votre email">

    <!-- bouton de validation -->
    <button>Envoyer</button>
</form>
````

```
const form = document.querySelector('form');

    // Quand on submit
form.addEventListener("submit", (event) => {
    event.preventDefault();
    console.log("Il n’y a pas eu de rechargement de page");
    // On récupère les deux champs et on affiche leur valeur
    const nom = document.getElementById("nom").value;
    const email = document.getElementById("email").value;
    console.log(nom);
    console.log(email);
});
```

