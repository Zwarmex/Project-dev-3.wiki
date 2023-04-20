# Présentation globale des tests

Comme expliqué précédemment, le projet est codé en React.<br>

Pour effectuer nos différents tests (unitaires, d'intégration), nous avons utilisé Jest et Enzyme qui nous permet d'utiliser l'assertion, la simulation ou le mocking de service afin de tester si nos fonctionnalités répondent bien à nos attentes pendant le développement du projet.<br>

## Tests unitaires : Bilan
Nous avons procédé à un test unitaire pour chacun de nos 5 premiers components React afin de s'assurer de notre qualité de code et avons repris ses bases pour les suivants une fois que ceux-ci répondaient bien à nos attentes et confirmaient bien le bon fonctionnement du component en cours. <br>

Les valeurs d'input ont été choisies de manière à couvrir un maximum de cas pratiques, que ce soit par la restriction des champs utilisateurs ou par l'écriture code pour la gestion d'erreur afin d'éviter tout bug dans le programme.


Les tableaux sont construits sur base d'un exemple de l'input attendu, son type avec ensuite l'output attendu et son type.
<br>


![Tableaux](https://user-images.githubusercontent.com/92713802/233200660-136ecd3f-fa71-495a-a6bf-2af4216ddad5.png)

Pour l'instant les tests unitaires couvrent l'ensemble des processus de bases de l'application (Inscription, Connexion, requête API et endpoint, etc..) mais nous continuerons d'en développer jusqu'à la fin du développement

Voici des exemples des tests unitaires pratiqués: <br>

## Inscription

``` javascript
import React from 'react';
import { render, fireEvent } from '@testing-library/react';
import LoginPage from './LoginPage';

describe('LoginPage component', () => {
  it('Envoie les données du formulaire pour validation de l'inscription du nouvel utilisateur', () => {
    const mockSubmit = jest.fn();
    const { getByTestId } = render(<LoginPage onSubmit={mockSubmit} />);
    const nameInput = getByTestId('name-input');
    const emailInput = getByTestId('email-input');
    const passwordInput = getByTestId('password-input');
    const submitButton = getByTestId('submit-button');

    fireEvent.change(nameInput, { target: { value: 'John Doe' } });
    fireEvent.change(emailInput, { target: { value: 'john.doe@example.com' } });
    fireEvent.change(passwordInput, { target: { value: 'P@ssword123' } });
    fireEvent.click(submitButton);

    expect(mockSubmit).toHaveBeenCalledTimes(1);
    expect(mockSubmit).toHaveBeenCalledWith({
      name: 'John Doe',
      email: 'john.doe@example.com',
      password: 'P@ssword123',
    });
  });
});
```

## Connexion 
``` javascript
// Importer la fonction de connexion à tester
const { Connection} = require('LoginPage');

// Décrire le test
describe('Test de connexion d\'un utilisateur', () => {
  // Test de succès de connexion
  test('Connexion réussie avec un utilisateur valide', () => {
    // Entrées
    const username = 'johnDoe';
    const password = 'motDePasse123';

    // Exécuter la fonction à tester
    const result = Connection(username, password);

    // Sortie attendue
    const expectedOutput = {
      success: true,
      message: 'Connexion réussie !',
      user: {
        username: 'johnDoe',
        firstName: 'John',
        lastName: 'Doe'
      }
    };

    // Vérifier la sortie
    expect(result).toEqual(expectedOutput);
  });

  // Test de connexion échouée avec un utilisateur invalide
  test('Connexion échouée avec un utilisateur invalide', () => {
    // Entrées
    const username = 'janeDoe';
    const password = 'mauvaisMotDePasse';

    // Exécuter la fonction à tester
    const result = connectUser(username, password);

    // Sortie attendue
    const expectedOutput = {
      success: false,
      message: 'Nom d\'utilisateur ou mot de passe incorrect'
    };

    // Vérifier la sortie
    expect(result).toEqual(expectedOutput);
  });
});
```


## Tests d'intégration : Bilan 

Nous avons effectué quelques tests d'intégration à ce jour, notemment pour vérifier la réception des données de notre base de données via notre API et que celles-ci s'affichent bien sur notre MarketPlace du site web.<br>
Il suit la même base de raisonnement que les tests unitaires mais avec un spectre plus large.

Voici également un exemple visant à tester la réception d'une requête à notre API via l'endpoint "Marketplace"
![tableau 5](https://user-images.githubusercontent.com/92713802/233210506-e2c7b24b-92d7-4c13-9fbb-fed2c77668f3.png)
``` javascript


import React from 'react';
import { mount } from 'enzyme';
import Marketplacefrom './Marketplace';

describe('Marketplace', () => {
  let wrapper;

  beforeAll(async () => {
    const response = await fetch('https://recipe-s-app.web.app/Marketplace');
    const data = await response.json();
    wrapper = mount(<Marketplace recipe={data} />);
  });

  it('Renvoie la liste des recettes stockées', () => {
    expect(wrapper.find('li')).toHaveLength(data.length);
  });
});
```


## Tests end-to-end : Bilan 
Les test end-to-end visant à valider le fonctionnement global du site internet, nous en possédons moins car toutes les fonctionnalités du site ne sont pas encore finalisées. 

Cependant voici un exemple du tableau sur lequel nous nous basons pour effectuer la validation de la connexion en end-to-end 
![tableau 4](https://user-images.githubusercontent.com/92713802/233208479-6373de88-4b7f-4216-ae79-cc3b4cdd072e.png)

Et le code de testing associé
``` javascript
describe('Test end-to-end pour la gestion du profil utilisateur', () => {
  it('Modification des informations de profil', () => {
    // Connexion
    cy.visit('/login')
    cy.get('input[name=username]').type('monnomutilisateur')
    cy.get('input[name=password]').type('monmotdepasse')
    cy.get('button[type=submit]').click()

    // Accès à la page de profil
    cy.visit('/profil')

    // Modification des informations de profil
    cy.get('input[name=firstname]').clear().type('Mon nouveau prénom')
    cy.get('input[name=lastname]').clear().type('Mon nouveau nom')
    cy.get('input[name=email]').clear().type('monnouveaumail@example.com')

    // Sauvegarde des modifications
    cy.get('button[type=submit]').click()

    // Vérification que les modifications ont bien été sauvegardées
    cy.visit('/profil')
    cy.get('input[name=firstname]').should('have.value', 'Mon nouveau prénom')
    cy.get('input[name=lastname]').should('have.value', 'Mon nouveau nom')
    cy.get('input[name=email]').should('have.value', 'monnouveaumail@example.com')
  })
})

``` 

## Bilan général des tests

Pour l'instant les différents tests se voient satisfaisants mais il manque encore quelques points dans la sécurité que nous devrons renforcer ainsi que dans le testing du système d'amitié.

# Tests individuels

Les différents codes et tableaux utilisés pour les US personnels seront affichées dans la description détaillée des US perso

## Julien Pollart

Bilan personnel de la réalisation des tests de l'US implémentée. <br>
(https://github.com/Zwarmex/Project-dev-3/issues/5)

## Samuel Lambert

Bilan personnel de la réalisation des tests de l'US implémentée. <br>
(https://github.com/Zwarmex/Project-dev-3/issues/21)
## Mosbah El-Ajmi

Bilan personnel de la réalisation des tests de l'US implémentée. <br>
(https://github.com/Zwarmex/Project-dev-3/issues/18)
## Gaëtan Crabeels

Bilan personnel de la réalisation des tests de l'US implémentée. <br>
(https://github.com/Zwarmex/Project-dev-3/issues/4)
