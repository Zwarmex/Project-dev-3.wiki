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

[Lien vers la liste des endpoints](https://github.com/Zwarmex/Project-dev-3/blob/master/client/src/App.js)
* GET /api/recipes: récupère toutes les recettes depuis la base de données
* POST /api/recipes: ajoute une nouvelle recette à la base de données
* GET /api/recipes/:id: récupère une recette en particulier à partir de son identifiant
* PUT /api/recipes/:id: met à jour une recette existante dans la base de données à partir de son identifiant
* DELETE /api/recipes/:id: supprime une recette de la base de données à partir de son identifiant
* GET /api/recipes/:id/comments: récupère tous les commentaires associés à une recette à partir de l'identifiant de la recette
* POST /api/recipes/:id/comments: ajoute un commentaire à une recette à partir de l'identifiant de la recette
* DELETE /api/recipes/:id/comments/:commentId: supprime un commentaire associé à une recette à partir de l'identifiant de la recette et de l'identifiant du commentaire.

Il est donc généralement nécéssaire d'avoir deux paramètres, l'ID de la recette et parfois même celle de l'user.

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