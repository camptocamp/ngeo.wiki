## Goal

Be able to create new components that not linked to Angular to be able to use them easily in the future (less migration than if they are based on Angular JS).

Main tasks:

* Be able to build the project without webpack (simply)
* Have a clear separation between the project front and back 
  * Be able to work on from using e.g. the integration backend
  * Be ready to use GeoGiraph
* Be able to interact with the needed state without Angular
* Be able to extend the needed components without Angular
* Implement OpenID connect (client) (Keycloak)

## Infrastructure

### Build

### Front and back separation

### State
* Promise provided by a singleton (never altered states):
  * Initial permalink
  * Map
  * Config
  * Layer tree config
* RXJS
  * Query features (ro)
* Signal
  * This kind of state become more and more popular, and will became framework-agnostic, then it can be used if needed

### Components

* Features window?

### OpenID connect


## Migration impact

The old build system should not be changed to not need migration in the projects.

The old state should be kept as it does not need migration in the projects.

The migrated component, we should keep the old components as don't require migration in the projects.

## Milstonnes

* Create the specification
* Ask for comments (1 week)
* Implementation
