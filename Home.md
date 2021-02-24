## Gestion de paquet
> Utilisation de NPM

## FRONT-END FRAMEWORK
###DXC CDK
Prise de connaissance sur le DXC CDK :
- Voir les limites des composants disponibles par rapport aux maquettes de Matthieu
- Comment faire pour faire évoluer les composants CDK DXC ?
    - Que peut-on modifier ?
    - Quel est le process de modification et de validation des modifications ?
    - Qui est responsable de la maintenance ?
        - Si un bogue est déclaré par une autre unité DXC ?
      - Si une entité modifie le comportement/look d'un composant que l'on utilise, comment cela se passe ?
      - Quid des tests unitaires ?

- Peut-on utiliser en plus les composants Material.UI ?

- Comment fait-on pour appliquer un autre Thème ?

###MATERIAL.UI

Le CDK de DXC est basé sur Material.UI, nous allons donc l'utiliser pour compléter notre palette de composants : https://material-ui.com/

## Dépendance / Librairies
### Liste
Une liste de librairie pour le projet sera définie :
- Composants Front-end
  - Material.UI
  - DXC CDK
- State global
    - Redux
- Traduction
    - i18n
- Router
    - React Router
- Tableau
- Chart
- Gestion des formulaires
  - React Hook Form / formik
- Gestion des styles
- Gestion des dates
- Tests (pour dev)
    - Jest 
    - Enzyme


```json
...
"dependencies": {
"@dxc-technology/halstack-react": "^2.0.0",
"@material-ui/core": "4.11.0",
"@material-ui/icons": "4.9.1",
"@material-ui/lab": "4.0.0-alpha.56",
"@popperjs/core": "^2.0.0",
"@salesforce/canvas-js-sdk": "^1.41.0",
"@testing-library/jest-dom": "^5.11.9",
"@testing-library/react": "^11.2.3",
...
```
Outre le fichier **package.json** qui contient tous les dépendances du projet, il faudra tenir aussi un fichier référentiel des dépendances avec :
-   Date d'ajout dans le projet
-   Description
-   Usage
-   Version utilisée

> Un référentiel des librairies doit être color:#aaccdd créé et accessible à tous.

```mermaid
graph LR;
A[Write code] --> B{Does it works}
```

###Ajout 
Avant d'ajouter une librairie, le développeur doit s'assurer qu'aucune librairie associée ne peut répondre au besoin.
> Consulter le référentiel.

Si une nouvelle librairie doit être ajoutée, alors il faudra faire une demande (canal à définir) aux personnes suivantes :
Pranjal / Norbert / Nico. T
Après acceptation le développeur pourra l'ajouter à sa branche
> Un commit devra contenir comme commentaire ADD_LIBRARY ####

##Linter
Les linter ...

##Packaging
###Webpack


##Performances
###Code splitting
###Lazy loading
###Rendering
###Cache
