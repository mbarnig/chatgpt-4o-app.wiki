prière d'expliquer vh, dvh, vw, dvw, rem, flex

Avec plaisir ! Voici une explication claire et illustrée de ces propriétés CSS importantes :

📦 1. box-sizing

Détermine comment la largeur et la hauteur d’un élément sont calculées :

🔸 Valeurs possibles :
content-box (valeur par défaut) :
width = largeur du contenu uniquement (les padding et border s’ajoutent en plus).
border-box :
width inclut contenu + padding + border.
🔥 Très pratique, car tu n’as pas à recalculer les tailles totales.
```css
.element {
  width: 200px;
  padding: 20px;
  box-sizing: border-box; /* L'élément fera bien 200px au total */
}
```. 

🖼️ 2. object-fit

Contrôle comment une image ou une vidéo s’ajuste à son conteneur.

🔸 Valeurs fréquentes :
contain : l’image garde ses proportions et rentre entièrement dans le conteneur.
cover : l’image remplit tout le conteneur, quitte à rogner.
fill : l’image est déformée pour remplir complètement.
none : image affichée à sa taille d’origine.

```css
img {
  width: 100%;
  height: 100%;
  object-fit: contain; /* pas de déformation, l’image reste entière */
}
``` 

📏 3. padding

Ajoute de l’espace intérieur entre le contenu et la bordure d’un élément.
Différent de margin, qui est extérieur à l’élément.
```css
.card {
  padding: 20px; /* espace entre le texte et les bords */
}
```

🧭 4. z-index

Contrôle l’ordre d’empilement des éléments (ce qui est au-dessus ou en-dessous).

✅ Exemple :
```css.modal {
  position: absolute;
  z-index: 1000; /* affichée au-dessus des autres éléments */
}
```
Nécessite une propriété position (ex: relative, absolute, fixed).

🌫️ 5. box-shadow

Ajoute une ombre portée autour d’un élément.

Syntaxe :

```css
box-shadow: offsetX offsetY blur-radius spread-radius color;
```
