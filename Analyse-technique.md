# Architecture 

* Pour les fonctionnalité du site : https://www.figma.com/file/PJDTq558YI7XmhQm3XnVbd/Maquette-de-l'app?t=NkiRRzDNPl91K1gW-6
* Pour le style du frontend : https://www.figma.com/file/XTbHh5WjzaEi5dewvkypk5/Ryt%C3%BCr-(Fruit)?t=NkiRRzDNPl91K1gW-6

# Backend

**NodeJs**

1. Justification du choix 

- NodeJs a l'avantage d'avoir la possibilité d'executer plusieurs requetes vers le serveur simultanément
ce qui fait qu'il est capable de gérer un grand nombre de requete sans avoir a attendre qu'une requete lancée
précédemment soit terminée
- Cet avantage cité précedemment et couplé a la légérté de NodeJS nous permet d'avoir une excellente performance.
- De nombreuses bibliothèques open-source sont disponibles pour les développeurs qui souhaitent créer des applications 
web avec Node.js. En utilisant JavaScript, un développeur peut facilement concevoir à la fois le frontend et le backend de 
l'application. En raison de la popularité de JavaScript,il existe une grande communauté de développeurs travaillant sur la création de nouveaux modules pour cette plateforme.
- En utilisant nodejs, on peut diminuer le temps de développement nécessaire par le fait que le code JavaScript peut être partagé entre
le frontend et backend.

2. Organisation du code

[Architecture du backend](https://github.com/Zwarmex/Project-dev-3)

Notre backend est organisé de la manière suivante : nous avons un dossier "src" contenant un fichier "App.js" qui est le point d'entrée de notre application backend. Les fichiers backend sont répartis dans différents dossiers en fonction de leur rôle dans l'application.

Dans le dossier "pages", nous avons un fichiers "index.js" qui exporte différents composants de pages, tels que la page de connexion ("LoginPage"), la page de marché ("MarketPage"), la page d'accueil ("HomePage"), la page de roue de la fortune ("WheelPage") et la page de calendrier ("CalendarPage"). Les fichiers "index.js" dans les dossiers "containers" et "components" suivent le même modèle que celui décrit pour le dossier "pages". 

Ces fichiers exportent des composants React qui sont utilisés par le frontend pour interagir avec le backend. 

3. Diagramme de classes UML

Notre application comprend trois classes UML : la première classe est la classe "Users" qui représente les utilisateurs de l'application. Elle contient les attributs suivants : nom, prénom et capacité.

La deuxième classe est la classe "Recipes" qui représente les recettes de cuisine. Elle contient les attributs suivants : nom, étapes, nombre de personnes, temps et difficulté. Cette classe est liée à la classe "Users" car chaque utilisateur peut ajouter une recette à ses favoris. De plus, la classe "Recipes" est également liée à la classe "Ingredients" car chaque recette contient des ingrédients.

La troisième classe est la classe "Ingredients" qui représente les ingrédients utilisés dans les recettes. Elle contient uniquement un attribut "nom".

4. Fonctionnement

Lorsqu'un utilisateur effectue une action, par exemple en cliquant sur un lien, une requête est envoyée à notre serveur via une URL spécifique correspondant à une route de notre backend.

Notre serveur reçoit et analyse la requête pour déterminer quelle action doit être effectuée. Pour cela, nous interrogeons une base de données ou exécutons des scripts pour traiter la demande du client. Ensuite, nous générons une réponse adaptée en fonction de la requête, qui peut être du HTML, du JSON ou tout autre format de données.

# API

Nous avons décidé de choisir Node.js comme API en utilisant son module Express nous permettant de mettre rapidemment en place notre service.

Express remplit nos besoins en terme de rapidité et simplicité car notre projet ne comportera pas de requête complexe nécessitant des modules plus complémentaires.

[Lien vers la liste des différentes pages](https://github.com/Zwarmex/Project-dev-3/blob/master/client/src/App.js)

Liste des différents endpoints :
* GET /api/recipes: récupère toutes les recettes depuis la base de données
* POST /api/recipes: ajoute une nouvelle recette à la base de données
* GET /api/recipes/:id: récupère une recette en particulier à partir de son identifiant
* PUT /api/recipes/:id: met à jour une recette existante dans la base de données à partir de son identifiant
* DELETE /api/recipes/:id: supprime une recette de la base de données à partir de son identifiant
* GET /api/recipes/:id/comments: récupère tous les commentaires associés à une recette à partir de l'identifiant de la recette
* POST /api/recipes/:id/comments: ajoute un commentaire à une recette à partir de l'identifiant de la recette
* DELETE /api/recipes/:id/comments/:commentId: supprime un commentaire associé à une recette à partir de l'identifiant de la recette et de l'identifiant du commentaire.

Il est donc généralement nécéssaire d'avoir deux paramètres, l'ID de la recette et parfois même celle de l'user.

Pour une requête Get à l'adresse suivante : "https://recipesappfunctions.azurewebsites.net/api/recipe/67" nous recevront le JSON approprié : 
``` JSON [
  {
    "idRec": 67,
    "labelRec": "QSDQSD",
    "stepsRec": "{\"blocks\":[{\"key\":\"36s35\",\"text\":\"QDQSDQQSD\",\"type\":\"unstyled\",\"depth\":0,\"inlineStyleRanges\":[],\"entityRanges\":[],\"data\":{}}],\"entityMap\":{}}",
    "numberOfPersonsRec": 2,
    "timeRec": 15,
    "difficultyRec": 4,
    "imgRec": "data:image/jpeg;base64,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",
    "idCat": 1,
    "idUser": 78
  }
]
```

# Base de données : Firebase

1. Justification du choix 

- Firebase est une plateforme facile à utiliser qui ne nécessite pas de compétences techniques avancées. Elle dispose d'une interface utilisateur simple pour la gestion des bases de données. 
- Il utilise une base de données en temps réel, ce qui permet aux données de se synchroniser instantanément entre les clients et le serveur, sans avoir à recharger la page.
- Il est également très évolutif et peut facilement gérer de nombreux utilisateurs et requêtes.
- Les options de sécurité intégrées, telles que l'authentification des utilisateurs et les règles de sécurité, permettent de sécuriser les données stockées dans la base de données.
- Enfin, Firebase est intégré avec d'autres services Google tels que Google Analytics, AdMob et Google Cloud Storage, ce qui facilite l'analyse des données et la gestion des fichiers.

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
![image](https://user-images.githubusercontent.com/92597536/227743434-24518b4e-c7dc-4f23-9f78-b498635ca4ba.png)

Les recettes et les utilisateurs sont les deux tables centrales de la base de données. Les recettes ont une catégorie (dessert, repas, etc.) et des ingrédients (œuf, lait, etc.). Les utilisateurs peuvent avoir des amis, aimer les recettes et écrire des textes sur les recettes.

# Frontend 

**React**

1. Justification du choix du framework JS

- React utilise une architecture basée sur les composants qui permet de créer des interfaces utilisateur modulaires et réutilisables. 
Cela permet d'économiser du temps et des ressources de développement en évitant de réécrire du code.
- React utilise une technique appelée Virtual DOM pour minimiser les manipulations du DOM, ce qui améliore considérablement les performances de l'application. 
Cela signifie que les mises à jour sont plus rapides et plus efficaces, ce qui est particulièrement important pour les applications qui doivent être hautement réactives.
- React est une bibliothèque plutôt qu'un framework, ce qui signifie qu'elle peut être utilisée avec n'importe quelle autre bibliothèque ou framework. 
Cela nous donne plus de liberté pour concevoir notre application selon nos besoins.
- React a une grande communauté de dévoloppeurs. ce qui fait qu'il y a beaucoup de ressources disponibles.
- React utilise du HTML et du Javascript

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Notre choix de ne pas utiliser de framework CSS s'explique par plusieurs raisons. Tout d'abord, nous avons utilisé Figma pour la conception des maquettes, ce qui nous a permis de récupérer facilement le CSS des éléments graphiques créés. Ensuite, en évitant d'utiliser un framework, nous avons pu produire un code CSS plus léger, ce qui contribue à une meilleure performance de l'application. Enfin, cela nous a également permis de mieux comprendre le fonctionnement du CSS et d'adapter notre code en fonction de nos besoins spécifiques.

3. Organisation du code

Le dossier public contient le fichier index.html ainsi que le fichier manifest.json et le fichier robots.txt. L'index.html est le point d'entrée de l'application et contient une div avec l'ID "root" qui est utilisée pour injecter l'application React. Le fichier manifest.json contient des informations sur l'application telles que son nom, son icône, etc. Le fichier robots.txt est utilisé pour indiquer aux robots d'exploration web comment naviguer sur le site.

Le dossier src est le dossier principal de l'application frontend et contient tous les fichiers sources. Le dossier src est organisé en plusieurs sous-dossiers qui ont chacun une fonction spécifique.

Le dossier components contient tous les composants de l'application qui sont réutilisables. Chaque composant est un fichier qui contient une classe ou une fonction React qui définit l'apparence et le comportement du composant.

Le dossier pages contient toutes les pages de l'application, chaque page étant un composant qui contient tous les autres composants nécessaires à la page. Par exemple, la page HomePage contiendra le composant Navbar, le composant Banner, le composant Features, etc.

Le dossier assets contient tous les fichiers nécessaires à la conception de l'application tels que  les images, etc.


4. Apparence

![image](https://user-images.githubusercontent.com/92713802/223956096-fca30e97-c730-4aca-b809-564a3e7ddb2f.png)
5.  Fonctionnement

Lorsqu'on clique sur le bouton "déja un compte" pour passer de la page d'inscription à la page de connexion (ou "créer un compte" pour l'inverse), cela déclenche une action au niveau du site web. Cette action est détectée par le frontend du site web.

Le frontend envoie ensuite une requête au backend du site web. La requête du frontend demande au backend de changer de page.

Le backend traite cette requête et renvoie une réponse au frontend pour lui indiquer quelle page afficher. Le frontend reçoit cette réponse et affiche la page correspondante à l'utilisateur.