# Choix du serveur d'hébergement

Nous avons choisi Microsoft Azure en tant que serveur d'hébergement pour notre application. En effet, Microsoft Azure est une plateforme cloud computing qui propose une multitude de fonctionnalité et de ressources nécessaire pour notre projet.

## Configuration matérielle

Microsoft dispose de centres de données hautement sécurisés et redondants à travers le monde, ce qui garantit la disponibilité et la fiabilité de vos applications et services hébergés sur Azure.

## Prix

Microsoft Azure propose une tarification flexible basée sur la consommation réelle des ressources, En tant qu'étudiant, on peut accéder à Azure gratuitement grâce au programme Microsoft Azure for Students. 

Ce programme nous donne un crédit de $100 à utiliser sur les services Azure pendant 12 mois, ainsi que l'accès à un ensemble de services gratuits pendant toute la durée de notre statut d'étudiant.

## Garantie du fournisseur

Microsoft fournit un Accord de Niveau de Service (SLA) garantissant une disponibilité de service de 99,99% pour Azure, avec une compensation prévue en cas de non-respect de cette garantie.

## Avantages de Microsoft Azure

* **Expérience pratique** : L'utilisation d'Azure permet d'acquérir une expérience pratique avec une plateforme cloud largement adoptée dans l'industrie.
* **Large gamme de services** : Azure propose une multitude de services, offrant l'opportunité d'explorer différents aspects du cloud computing.
* **Intégration avec d'autres produits Microsoft** : Azure est conçu pour s'intégrer facilement avec d'autres produits Microsoft, ce qui peut être un avantage si ces produits sont déjà utilisés.

# Technique de déploiement

### Méthodologie de déploiement : 
L'approche recommandée pour le déploiement est l'intégration continue / déploiement continu (CI/CD). Dans cette approche, chaque modification du code déclenche une série d'actions automatisées qui construisent, testent et déploient le code.

### Quand le code est-il déployé/mis à jour ? : 
Avec CI/CD, le code est généralement déployé/mis à jour à chaque fois qu'une nouvelle modification est poussée vers la branche principale du dépôt GitHub. Cela peut être une fois par jour, plusieurs fois par jour ou à un autre intervalle, en fonction de la fréquence à laquelle les modifications sont poussées.

### Quelles sont les étapes ? :

* **Intégration Continue (CI)** : Le processus commence lorsque le code est poussé vers GitHub. Ceci déclenche un pipeline CI dans Azure DevOps qui construit le code, exécute des tests automatisés et crée un artefact de build.
* **Déploiement Continu (CD)** : Si le pipeline CI se termine avec succès, le pipeline CD est déclenché. Ce pipeline déploie l'artefact de build sur le serveur Azure.
* **Retour d'information** : Enfin, un rapport de déploiement est généré, fournissant un feedback sur le processus.

### Les outils utilisés : 
GitHub pour le contrôle de version, Azure DevOps pour l'intégration continue et le déploiement continu, et Azure pour l'hébergement du serveur.

### Automatisation : 
L'ensemble du processus est automatisé. Chaque push vers la branche principale déclenche le pipeline CI, qui à son tour déclenche le pipeline CD en cas de succès. De cette manière, le code le plus récent est toujours construit, testé et déployé sans intervention humaine.

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]