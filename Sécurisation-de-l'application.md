# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

Les informations sensibles des utilisateurs sont disponibles à tout moment tant que les services sont démarrés, enregistrées sur notre DB et associées à un ID correspondant à l'utilisateur en question, il est important de noter que seul lui et l'administrateur privilégié peuvent accéder à ces informations.

Le code veille à respecter les bonnes pratiques en matière de sécurité en hashant les mots de passes, mise en place d'échanges sécurisés avec la DB, connexion sécurisée.

Le côté serveur, hébergé grâce à Azure, profite des différentes sécurités offertes par Azure.(Telles que de la redondance, une sauvegarde automatique et diverses protections parfois payantes)


## Risques

| Nom | Risque | Probabilité |  Impact |
| -------------- | ------------- | ---------- | --------------- |
| Vol de données |Élevé|Haute|Corruption de la base de données, Rançon, Poursuite judiciaire|
| DDOS| Moyen| Faible|Indisponibilité des services du site|
| Pannes des services Azure|Moyen| Très faible|Services inaccessibles|
|Manquement au RGPD, mauvaise sécurisation des données| Élevé| faible| Poursuite judiciaire|


## Contre-mesures
Dans le cadre de notre site web culinaire, nous avons mis en place **différents processus** afin de** sécuriser** notre projet : <br>

1. Tout d'abord les informations des utilisateurs sont soumis à un RGPD que ceux-ci accepte en entrant dans le site sous forme d'un pop-up. <br>
Cela nous permet d'assurer que le site respecte bien la réglementation propre à l'utilisation des données sensibles des utilisateurs, nous protégeant ainsi d'éventuelles poursuites judiciaires.
2. Notre nom de domaine est réservé également grâce à Azure, nous réservant les droits d'utilisations associés.
3. Nous avons utilisé des images libre de droits sur des banques d'images appropriées.
4. De plus les informations d'un utilisateur sont associées à son ID dans notre DB permettant, rendant confidentielles celles-ci aux yeux des autres.
Seul notre administrateur privilégié peut avoir accès aux différentes données stockées dans la DB sur l'interface proposé par Azure, pour y accéder nous avons besoin de connaitre le compte du propriétaire associé.
5. Azure nous propose une grande disponibilité et intégrité grâce à des redondances des instances d'exécution, des sauvegardes automatiques récurentes, ainsi qu'un monitoring disponible via l'interface.
6. Les demandes envoyées à notre DB sont protégées par des jetons JSON (JWT), ainsi seuls les demandes correctement authentifiées, avec les permissions suffisantes, auront une réponse de la DB.
Les JWT nous promettent également une sécurisation des données en elles-même grâce à un cryptage.
7. Les données sensibles accessibles via le code sont hashées, tels que les mot de passes, informations personnelles etc.

Pour contre-carrer les éventuels attaques DDOS, nous pourrions prendre une des options premium proposées par Azure comme la protection anti-DDOS ou le Firewall mais pour nous ne jugeons pas cela nécessaire dû à la probabilité d'une attaque.

## Suivi de la sécurisation

Azure nous propose un interface de monitoring complet nous permettant de voir l'état des serveurs, les échanges de données.
Pour cela il suffit d'y accéder en s'identifiant avec le compte administrateur de notre projet.

# Validation de la sécurité
Grâce à l'utilisation d'Azure, la validation de la sécurité a été passée en revue par Microsoft lui-même, assurant donc la fiabilité de celle-ci.
De plus notre site sera hébergé en HTTPS.


# Cadre légal

## Contraintes légales

Comme cité plus haut, le RGPD est une notion extrêmement importante à notre époque d'un point de vue légal.
L'utilisation d'images est également un sujet légalement sensible.
De plus, l'espace commentaire accessible à tout les utilisateurs pourraient poser soucis.

## Mise en oeuvre de ces contraintes

Nous avons donc incorporé un pop-up s'assurant que l'utilisateur consent à l'utilisation de ses données pour le bon fonctionnement du site. <br>
Les images utilisées sont soit de notre propre création soit issues de banques d'images libres de droit.
Et enfin, l'espace commentaire sera soumis à une modération humaine afin d'éviter toutes incitations à la haine, racisme, ou autres délits vis-à-vis de la loi mais aussi à n'importe quel autre commentaire irrespectueux ou non-constructif

Nous espérons à terme mettre en place une modération automatisé grâce à des ban words listés et gérés par notre application.

# Bilan

Nous estimons que le site web est assez sécurisé pour être mis en production, de part la confiance que nous avons en Azure et Microsoft et grâce à l'installation de modules spécifiques liés à la sécurité dans les librairies React.

De plus, nous espérons n'avoir oublié aucun aspect de sécurité du projet car que ce soit sur les données ou les échanges, nous avons mis en place différents protocoles de sécurisations, de hashage, et de permissions ne laissant place à aucune faille ou vulnérabilité depuis l'extérieur.

Nous sommes néanmoins toujours ouverts à d'éventuels expositions de failles de sécurité et mettrons tout en oeuvre pour mettre à jour, corriger notre projet.

Nous mettrons à jour régulièrement nos logiciels et modules avec les dernières versions disponibles.