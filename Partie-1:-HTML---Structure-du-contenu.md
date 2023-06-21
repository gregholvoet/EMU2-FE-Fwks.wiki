# 1. Introduction à HTML et à la structure du contenu

Le HTML (HyperText Markup Language) est le principal langage de balisage utilisé pour structurer le contenu d'une page web. C'est un élément fondamental du développement web, il permet de définir la structure et la signification du contenu d'une page.

Le HTML définit la structure de base d'une page web en utilisant des balises pour identifier les différentes parties du contenu. Ces balises permettent de définir les titres, les paragraphes, les listes, les images, les tableaux et bien plus encore. 

Au fur et à mesure des versions du HTML, des balises sont apparues pour apporter de la signification à votre document. La dernière version en date, HTML 5,  apportent notamment son lot de balises dites **sémantiques** comme : `<header>`, `<nav>`, `<article>`, `<section>` ou `<footer>`. La structure bien définie d'une page HTML est essentielle pour garantir la lisibilité, l'accessibilité et la compréhension du contenu par les utilisateurs et les moteurs de recherche.

Le HTML est la pierre angulaire du développement web. Il fournit la structure de base sur laquelle repose l'ensemble du site web. Une fois que la structure HTML est en place, vous pouvez utiliser d'autres langages et technologies comme le CSS (Cascading Style Sheets) et le JavaScript pour styliser et ajouter des interactions à la page. Une solide compréhension du HTML est donc essentielle pour réussir en tant que développeur web.

# 2. Les bases des balises HTML et leur utilisation
Syntaxe des balises HTML : Les balises HTML sont entourées de chevrons ("<" et ">") et peuvent contenir des attributs pour spécifier des informations supplémentaires. Par exemple, voici une balise `<h1>` qui représente un titre de niveau 1 :

```html
<h1> ... </h1>
```

Balises de texte : Les balises de texte sont utilisées pour formater et structurer le contenu texte d'une page. Par exemple, voici une balise `<p>` pour définir un paragraphe :

```html
<p>Ceci est un paragraphe de texte.</p>
```

Balises de liste : Les balises de liste permettent de créer des listes ordonnées (`<ol>`) ou non ordonnées (`<ul>`) avec des éléments de liste (`<li>`). Voici un exemple de liste non ordonnée :

```html
<ul>
  <li>Élément 1</li>
  <li>Élément 2</li>
  <li>Élément 3</li>
</ul>
```

Balises d'images : Les balises d'images permettent d'afficher des images sur une page web.

```html
<img src="chemin/vers/image.jpg" alt="Description de l'image">
```

Dans cet exemple, src est l'attribut obligatoire qui spécifie le chemin vers l'image, et alt est un attribut qui fournit une description alternative de l'image pour les utilisateurs qui ne peuvent pas la voir ou pour les moteurs de recherche. L'attribut `alt` devrait rarement être vide. Notez qu'il n'y a pas de balise de fermeture </img>.

La balise <img> n'est pas la seule balise auto-fermante en HTML. Voici quelques autres exemples de balises auto-fermantes couramment utilisées :

* `<br>` : Utilisée pour insérer une rupture de ligne.
* `<input>` : Utilisée pour créer des champs de saisie ou des boutons.
* `<meta>` : Utilisée pour fournir des métadonnées sur la page.
* `<link>` : Utilisée pour lier des fichiers externes tels que des feuilles de style CSS.
* `<hr>` : Utilisée pour insérer une ligne horizontale.

Ces balises sont conçues pour être utilisées sans balise de fermeture supplémentaire car elles n'ont pas de contenu interne. Elles sont suffisantes avec leurs attributs pour accomplir leur fonction respective.

Balises de lien : Les balises de lien permettent de créer des hyperliens vers d'autres pages web ou des ressources. La balise `<a>` est utilisée avec l'attribut `href` pour spécifier l'URL de destination. Voici un exemple :

```html
<a href="https://www.example.com">Cliquez ici</a> pour visiter le site Web.
```

6. Balises de titres : Les balises de titres (`<h1>` à `<h6>`) sont utilisées pour structurer hiérarchiquement les titres d'une page. Par exemple :

```html
<h1>Ceci est un titre de niveau 1</h1>
<h2>Ceci est un titre de niveau 2</h2>
```

7. Balises de division : La balise `<div>` est utilisée pour diviser le contenu en sections logiques. Elle est souvent utilisée comme conteneur pour appliquer des styles CSS ou regrouper des éléments connexes. Voici un exemple :

```html
<div>
  <h1>Titre de section</h1>
  <p>Contenu de la section...</p>
</div>
```

8. Balises de formulaire : Les balises de formulaire (`<form>`, `<input>`, `<textarea>`, etc.) sont utilisées pour créer des formulaires interactifs sur une page web, permettant aux utilisateurs de saisir et de soumettre des informations. Voici un exemple de formulaire simple :

```html
<form>
  <label for="nom">Nom :</label>
  <input type="text" id="nom" name="nom">
  <br>
  <label for="email">Email :</label>
  <input type="email" id="email"

 name="email">
  <br>
  <input type="submit" value="Envoyer">
</form>
```

## 2.1 Bien déclarer son document HTML
Pour que le navigateur puisse interpréter efficacement votre document, il faut l'y aider. La structure HTML de base comprend généralement les éléments suivants :

Doctype : Il s'agit d'une déclaration placée au tout début du document HTML pour indiquer au navigateur la version du HTML utilisée. Voici un exemple pour un document HTML5 :

```html
<!DOCTYPE html>
```

Balise `<html>` : La balise `<html>` est l'élément racine de la page web et englobe tout le contenu. Elle définit le début du document HTML et indique au navigateur que le contenu qui suit est écrit en HTML.

```html
<!DOCTYPE html>
<html>
  <!-- Contenu de la page -->
</html>
```

Balise `<head>` : La balise `<head>` contient les informations relatives à la page qui ne sont pas affichées directement à l'écran, telles que les métadonnées, les liens vers des fichiers CSS ou JavaScript externes, les titres de la page, etc.

Balise `<body>` : La balise `<body>` est l'endroit où vous placez tout le contenu visible de votre page web, y compris le texte, les images, les liens, les formulaires, etc.

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- Métadonnées, liens vers les fichiers CSS/JS, titres, etc. -->
  </head>
  <body>
    <!-- Contenu visible de la page -->
  </body>
</html>
```

> Des [extensions et des raccourcis](https://code.visualstudio.com/docs/languages/html) existent pour vous éviter de devoir retenir par cœeur ce genre de structure. Le plus important est de savoir à quoi correspond chaque ligne plutôt que de pouvoir les taper les yeux fermés.

Voici un exemple de page web complète reprenant les éléments que nous avons vu ci-dessus :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Titre de la page</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
<body>
  <header>
    <h1>Mon Site Web</h1>
    <nav>
      <ul>
        <li><a href="#accueil">Accueil</a></li>
        <li><a href="#apropos">À Propos</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="accueil">
      <h2>Bienvenue sur notre site !</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean in malesuada lacus.</p>
    </section>

    <section id="apropos">
      <h2>À Propos de Nous</h2>
      <p>Quelques informations sur notre entreprise et notre équipe.</p>
    </section>

    <section id="services">
      <h2>Nos Services</h2>
      <ul>
        <li>Service 1</li>
        <li>Service 2</li>
        <li>Service 3</li>
      </ul>
    </section>

    <section id="contact">
      <h2>Nous Contacter</h2>
      <form>
        <label for="nom">Nom :</label>
        <input type="text" id="nom" name="nom">
        <br>
        <label for="email">Email :</label>
        <input type="email" id="email" name="email">
        <br>
        <textarea id="message" name="message" rows="4" cols="50"></textarea>
        <br>
        <input type="submit" value="Envoyer">
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2023 Mon Site Web. Tous droits réservés.</p>
  </footer>
</body>
</html>
```

# 3. Les éléments en bloc et en ligne
Les éléments en bloc et en ligne sont deux types d'affichage de contenu dans HTML. Comprendre la différence entre ces deux types d'éléments est important pour la mise en page et le positionnement des éléments dans une page web.

Éléments en bloc (Block-level elements) :
   - Les éléments en bloc occupent toute la largeur disponible par défaut et commencent généralement sur une nouvelle ligne.
   - Par défaut, ils s'étendent sur toute la largeur du conteneur qui les englobe.
   - Exemples courants d'éléments en bloc : `<div>`, `<p>`, `<h1>` à `<h6>`, `<ul>`, `<li>`, `<header>`, `<footer>`, `<section>`, `<article>`, etc.

Exemple d'utilisation d'un élément en bloc :

```html
<div>
  <h1>Titre</h1>
  <p>Ceci est un paragraphe.</p>
</div>
```

Éléments en ligne (Inline elements) :
   - Les éléments en ligne ne créent pas de nouvelle ligne et s'alignent horizontalement les uns à côté des autres.
   - Ils ne prennent que l'espace nécessaire pour afficher leur contenu.
   - Exemples courants d'éléments en ligne : `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<input>`, `<button>`, etc.

Exemple d'utilisation d'un élément en ligne :

```html
<p>Voici un exemple de <span>texte en ligne</span> dans un paragraphe.</p>
```

Il est important de noter que certains éléments peuvent être modifiés pour se comporter comme des éléments en ligne ou en bloc en utilisant des propriétés CSS, telles que `display: inline;` ou `display: block;`.

La distinction entre les éléments en bloc et en ligne est essentielle pour la mise en page, car cela influence le flux du contenu et le comportement des éléments les uns par rapport aux autres. Comprendre ces différences permet de mieux contrôler le positionnement et le style des éléments dans une page web.

# 4. Les éléments multimédias (images, vidéos, audio)
Les éléments multimédias en HTML permettent d'inclure des images, des vidéos et des fichiers audio dans une page web. Voici quelques exemples d'utilisation de ces éléments :

Balise `<img>` que nous avons déjà vue plus haut :

```html
<img src="chemin/vers/image.jpg" alt="Description de l'image">
```

L'attribut `src` spécifie le chemin vers l'image, et l'attribut `alt` fournit une description alternative de l'image.

Balise `<video>` pour les vidéos :
La balise `<video>` permet d'inclure des vidéos dans une page web. Voici un exemple :

```html
<video src="chemin/vers/video.mp4" controls></video>
```

L'attribut `src` indique l'emplacement de la vidéo, et l'attribut `controls` ajoute des contrôles de lecture à la vidéo.

Balise `<audio>` pour les fichiers audio :
La balise `<audio>` est utilisée pour insérer des fichiers audio dans une page web. Voici un exemple :

```html
<audio src="chemin/vers/audio.mp3" controls></audio>
```

Il est important de noter que pour les vidéos et les fichiers audio, différents formats de fichiers peuvent être pris en charge par les différents navigateurs, il est donc recommandé de fournir plusieurs sources de médias en utilisant les balises `<source>` pour assurer la compatibilité cross-browser. Par exemple :

```html
<video controls>
  <source src="chemin/vers/video.mp4" type="video/mp4">
  <source src="chemin/vers/video.webm" type="video/webm">
  <p>Votre navigateur ne prend pas en charge la lecture de vidéos HTML5.</p>
</video>
```

Cela permet de fournir une alternative au cas où un navigateur ne peut pas lire le format de fichier spécifié.

## 4.1. Intégrer des éléments venant d'autres plateformes
Il existe plusieurs plateformes populaires qui offrent des options d'intégration pour incorporer des vidéos, des photos, des cartes, et d'autres contenus dans votre site web.

Exemple de code d'intégration YouTube :

```html
<iframe src="https://www.youtu.be/" allowfullscreen></iframe>
```

Remplacez l'attribut `src` par l'url fournie par Youtube.

Exemple de code d'intégration Instagram :

```html
<blockquote class="instagram-media" data-instgrm-captioned data-instgrm-permalink="https://www.instagram.com/p/LienVersPublication" data-instgrm-version="14"></blockquote> <script async src="//www.instagram.com/embed.js"></script>
```

Remplacez `"LienVersPublication"` par le lien de la publication Instagram que vous souhaitez intégrer.

> L'hébergement de fichiers multimédia sur votre serveur peut avoir un impact négatif sur l'expérience de vos utilisateurs. En effet, pour streamer (diffuser) de l'audio et surtout de la vidéo, il fayt de la bande passante en conséquence. C'est pour cela que les entreprises de streaming ont des serveurs dédiés uniquement à cela. Pour le projet EMU2; vpus aurez accès à un serveur WEB adapté à la diffusions de texte et d'images. 

# 5. Les tables et leur utilisation
Les tables en HTML permettent d'organiser les données sous forme de lignes et de colonnes. Voici un exemple de code pour créer une table de base :

```html
<table>
  <thead>
    <tr>
      <th>En-tête 1</th>
      <th>En-tête 2</th>
      <th>En-tête 3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Donnée 1</td>
      <td>Donnée 2</td>
      <td>Donnée 3</td>
    </tr>
    <tr>
      <td>Donnée 4</td>
      <td>Donnée 5</td>
      <td>Donnée 6</td>
    </tr>
  </tbody>
</table>
```

Explications du code :

- La balise `<table>` est utilisée pour créer une table.
- À l'intérieur de la balise `<table>`, nous avons des balises `<tr>` (table row) pour définir chaque ligne de la table.
- Nous utilisons des balises `<th>` (table head) pour définir les cellules d'en-tête (les titres des colonnes).
- Les balises `<th>` sont généralement utilisées pour la première ligne de la table, mais elles peuvent également être utilisées dans d'autres lignes si nécessaire.
- Les balises `<td>` (table data) sont utilisées pour définir les cellules de données (les valeurs dans chaque colonne).
- Les balises `<td>` doivent être placées à l'intérieur des balises `<tr>`.
- Vous pouvez ajouter autant de lignes et de colonnes que nécessaire en répétant les balises `<tr>`, `<th>`, et `<td>`.
- `<thead>` : Groupe les éléments d'en-tête dans une table.
- `<tbody>` : Groupe les lignes de données dans une table.

En utilisant `<thead>` et `<tbody>`, vous divisez la structure de la table en deux parties distinctes, facilitant ainsi la gestion et la manipulation des en-têtes et des données. Cela améliore également la sémantique et l'accessibilité de votre table.

Voici pour la structure. La tentation de styliser est grande, pour cela utilisez des règles CSS pour personnaliser l'apparence de la table, les styles des cellules, les bordures, etc.,. Certains attributs HTML existent mais sont obsolètes (`cellpadding`, `bgcolor`,`cellspacing`).

Utilisez les tables lorsque vous devez afficher des données tabulaires, telles que des données financières, des horaires, des listes de produits, etc. Veillez cependant à ne pas abuser des tables pour la mise en page générale du contenu, car il est préférable d'utiliser des approches de mise en page plus flexibles telles que CSS Grid ou Flexbox.

## 6.1 Fusionner des cellules : `colspan` et `rowspan`
Ces attributs  sont spécifiques aux éléments `<td>` et `<th>` des tableaux HTML et n'ont pas d'équivalent direct en CSS. Ils sont utilisés pour fusionner des cellules horizontalement (`colspan`) ou verticalement (`rowspan`) dans un tableau, ce qui permet de créer des structures de tableau plus complexes.

Par exemple, en utilisant `colspan="2"`, une cellule peut occuper l'espace de deux colonnes adjacentes, et en utilisant `rowspan="3"`, une cellule peut occuper l'espace de trois lignes consécutives.

Voici un exemple d'utilisation de ces attributs :

```html
<table>
  <tr>
    <th colspan="2">En-tête fusionné sur deux colonnes</th>
  </tr>
  <tr>
    <td>Cellule 1</td>
    <td>Cellule 2</td>
  </tr>
  <tr>
    <td rowspan="2">Cellule fusionnée sur deux lignes</td>
    <td>Cellule 3</td>
  </tr>
  <tr>
    <td>Cellule 4</td>
  </tr>
</table>
```

# 6. Création de formulaires et types de champs
Un formulaire en HTML5 est un élément qui permet aux utilisateurs d'interagir avec une page web en saisissant et en soumettant des données. Il s'agit d'un moyen de collecter des informations auprès des utilisateurs, telles que des commentaires, des informations de connexion, des préférences, des choix, etc.

Un formulaire est composé d'éléments de formulaire tels que des champs de saisie de texte, des cases à cocher, des boutons radio, des menus déroulants, des boutons, etc. Les utilisateurs peuvent remplir ces champs et soumettre les données pour qu'elles soient traitées côté serveur ou côté client, selon la configuration.

Pour qualifier les éléments de formulaire, on utilise des attributs tels que `name`, `id`, `value`, `type`, `placeholder`, etc.

Lorsque les utilisateurs soumettent un formulaire, les données sont généralement envoyées à un serveur web pour être traitées, mais elles peuvent également être gérées côté client à l'aide de JavaScript. Les informations soumises peuvent être utilisées pour effectuer des actions telles que l'enregistrement des données, la génération de rapports, l'envoi de courriels, etc.

## 6.1. Déclaration et structure d'un formulaire
```html
<form action="/mon-script-de-traitement" method="post">
  <fieldset>
    <legend>Informations personnelles</legend>

    <label for="nom">Nom :</label>
    <input type="text" id="nom" name="nom">

    <label for="email">Email :</label>
    <input type="email" id="email" name="email">

    <!-- Autres champs pour les informations personnelles -->
  </fieldset>

  <fieldset>
    <legend>Préférences</legend>

    <label for="newsletter">
      <input type="checkbox" id="newsletter" name="newsletter"> S'abonner à la newsletter
    </label>

    <label for="couleur">Couleur préférée :</label>
    <input type="color" id="couleur" name="couleur">

    <!-- Autres champs pour les préférences -->
  </fieldset>

  <button type="submit">Envoyer</button>
</form>
```

Explications :
- La balise `<form>` englobe tous les éléments du formulaire. L'attribut `action` spécifie l'URL ou le script de traitement qui va recevoir les données soumises par le formulaire. L'attribut `method` définit la méthode HTTP à utiliser pour envoyer les données (généralement post ou get).
- À l'intérieur de la balise `<form>`, vous pouvez ajouter différents éléments de formulaire tels que des champs de texte, des menus déroulants, des boutons radio, des cases à cocher, etc.
- L'élément `<fieldset>` est utilisé pour regrouper logiquement les champs de formulaire connexes. Il permet de créer des sections ou des catégories distinctes dans le formulaire.
- L'élément `<legend>` est utilisé à l'intérieur de `<fieldset>` pour fournir une légende ou une description de la section du formulaire. Il indique le titre ou la signification de chaque groupe de champs.
- Dans cet exemple, nous avons deux sections définies par les balises `<fieldset>`. La première section contient des champs pour les informations personnelles, tandis que la deuxième section concerne les préférences.
- Chaque champ de formulaire est étiqueté avec la balise `<label>`, associée à l'attribut `for` qui correspond à l'attribut `id` du champ correspondant. Cela crée une association entre le label et le champ, permettant aux utilisateurs de cliquer sur le label pour sélectionner le champ associé.

L'utilisation des balises `<fieldset>` et `<legend>` aide à structurer et à organiser visuellement les sections d'un formulaire, tout en fournissant des descriptions claires pour chaque groupe de champs. Cela facilite la compréhension et la navigation pour les utilisateurs.

> Remplir un formulaire demande de la motivation (pensez à votre déclaration d'impots). Plus le formulaire est simple et bien décrit, plus vos utilisateurs auront d'entrain à le remplir. Certaines données sont sensibles, les utilisateurs seront méfiants s'ils ne comprennent pas la finalité. Inutile de demandé un numéro de compte pour s'inscrire à une newsletter par exemple, c'est louce.

## 6.2. Les différents types de champs de formulaire

### Champ de texte
```html
<input type="text" name="username" placeholder="Nom d'utilisateur">
```

### Champs de sélection :
```html
<select name="country">
    <option value="france">France</option>
    <option value="usa">USA</option>
    <option value="uk">UK</option>
</select>
```

### Champs de choix :
```html
<input type="radio" name="gender" value="male"> Masculin
<input type="radio" name="gender" value="female"> Féminin

<input type="checkbox" name="hobbies" value="sports"> Sports
<input type="checkbox" name="hobbies" value="reading"> Lecture
```

### Champ de fichier
```html
<input type="file" name="avatar">
```

### Champs de date et d'heure
```html
<input type="date" name="birthdate">
<input type="time" name="meeting-time">
<input type="datetime-local" name="event-datetime">
```

### Autres champs :
```html
<input type="number" name="quantity" min="1" max="10">
<input type="color" name="color">
<input type="url" name="website" placeholder="http://example.com">
```

# 7. Validation HTML5 et bonnes pratiques
## 7.2. `placeholder` vs `<label>`
Oui, il y a une différence entre l'attribut `placeholder` d'un élément de formulaire et la balise `<label>` qui lui est associée.

- L'attribut `placeholder` est utilisé pour fournir un texte d'exemple ou une indication de ce qui est attendu dans le champ de saisie. Il apparaît généralement à l'intérieur du champ lorsque celui-ci est vide. Il est utile pour donner des instructions supplémentaires aux utilisateurs sur le format ou le type de données attendues. Par exemple :

  ```html
  <input type="text" name="nom" placeholder="Entrez votre nom complet">
  ```

- La balise `<label>`, quant à elle, est utilisée pour étiqueter un champ de formulaire et fournir une description ou un libellé associé. Elle permet aux utilisateurs de cliquer sur le texte du label pour sélectionner le champ correspondant. L'utilisation d'un label est particulièrement utile pour améliorer l'accessibilité et l'expérience utilisateur. Par exemple :

  ```html
  <label for="nom">Nom :</label>
  <input type="text" id="nom" name="nom">
  ```

  Ici, le texte "Nom :" est l'étiquette associée au champ de saisie. L'attribut `for` de la balise `<label>` fait référence à l'attribut `id` du champ de saisie, établissant ainsi une association entre les deux.

En résumé, l'attribut `placeholder` fournit une indication visuelle et temporaire à l'intérieur du champ de saisie, tandis que la balise `<label>` fournit une description permanente et interactive associée au champ de saisie. Dans un souci d'accessibilité et de convivialité, il est recommandé d'utiliser la balise `<label>` pour étiqueter les champs de formulaire.
# 8. Utilisation de balises sémantiques pour une meilleure structure
# 9. L'importance du viewport tag pour les appareils mobiles