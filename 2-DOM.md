# DOM

## Introduction

DOCUMENT OBJECT MODEL, c'est la modélisation en objet d'un document htlml. IL faut savoir qu'une page web est un document html

## Structure d'un document html

```
<!DOCTYPE html>
  <html lang="en">
    <head>
      <title>Document Object Model</title>
    </head>
    <body>

     <h1 class='title' id='first-title'>First Title</h1>
     <h1 class='title' id='second-title'>Second Title</h1>
     <h1 class='title' id='third-title'>Third Title</h1>
     <h1></h1>

    </body>
  </html>
```

Les différents objets dans la page

- html
- head
- body
   - h1


## Les attributs des objets

* id : possède une valeur unique

* className

* textContent

* innerHTML


## Manipuler les objets

* Selectionner un objet à partir de son nom

```
document.getElementsByTagName("h1")
```

Cette page retourner une liste d'element HTML

* Selectionner des objets à partir de leur classe

```
document.getElementsByClassName("hello")
```
Cette page retourner une liste d'element HTML

* Selectionner un élément à partir son id

```
document.getElementById('id')
```
retourne un seul élément HTML

* Selectionner à partir dun selecteur

 querySelector :  selectionne le premier element de la liste
```
let firstTitle = document.querySelector('h1') // select the first available h1 element
let firstTitle = document.querySelector('#first-title') // select id with first-title
let firstTitle = document.querySelector('.title') // select the first available element with class title
```
 querySelectorAll : selectionne tous les éléments qui correspondent aux critères

```
const allTitles = document.querySelectorAll('h1') 
console.log(allTitles.length) // 4
for (let i = 0; i < allTitles.length; i++) {
  console.log(allTitles[i])
}
allTitles.forEach(title => console.log(title))
const allTitles = document.querySelectorAll('.title')
```

* Mettre à jour le style (couleur et taille de police)

```
const titles = document.querySelectorAll('h1')
titles.forEach((title, i) => {
  title.style.fontSize = '24px' // all titles will have 24px font size
  if (i % 2 === 0) {
    title.style.color = 'green'
  } else {
    title.style.color = 'red'
  }
})

````


