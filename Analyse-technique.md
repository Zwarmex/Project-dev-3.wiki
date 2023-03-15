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

Dans le dossier "pages", nous avons des fichiers "index.js" qui exportent différents composants de pages, tels que la page de connexion ("LoginPage"), la page de marché ("MarketPage"), la page d'accueil ("HomePage"), la page de roue de la fortune ("WheelPage") et la page de calendrier ("CalendarPage"). Les fichiers "index.js" dans les dossiers "containers" et "components" suivent le même modèle que celui décrit pour le dossier "pages". 

Ces fichiers exportent des composants React qui sont utilisés par le frontend pour interagir avec le backend. Nous avons également des fichiers backend dans d'autres dossiers, tels que "containers" et "components", qui fournissent des fonctionnalités supplémentaires pour l'application.

3. Diagramme de classes UML

![image](https://user-images.githubusercontent.com/92597536/223971524-8f32bf8f-8341-4b66-a270-eb74270859ee.png)

Nous avons 3 classes uml, une classe pour les users (nom,prénom,abilité) , une classe recipes (nom,étapes,nombre de personne, temps et difficulté) pour les recettes et une classe ingredients (nom), chacune liés a une autre, la classe users est en relation avec la classe recipes parce que l'utilisateur met une recette dans ses favoris, la recette elle meme est liés a la classe ingredients, car chaque recette contient des ingrédients.

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

Nous avons décidé de choisir Node.js comme API en utilisant son module Express nous permettant de mettre rapidemment en place notre service.

Express remplit nos besoins en terme de rapidité et simplicité car notre projet ne comportera pas de requête complexe nécessitant des modules plus complémentaires.

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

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

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

![image](https://user-images.githubusercontent.com/92713802/223956096-fca30e97-c730-4aca-b809-564a3e7ddb2f.png)
5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]