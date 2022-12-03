# Facade

### *Le saviez-vous?*

En voilà une question intéressante Jami, une façade permet au client d’utiliser simplement le code alors que beaucoup de choses se passent en arrière-plan.
C’est une interface, par exemple si je veux générer un cercle, je demande à la façade de faire un cercle, derrière 
l’action “faire une cercle” va utiliser différentes méthodes pour aboutir au résultat voulu par l'utilisateur.
Autre exemple, dans un restaurant, vous êtes le client et le serveur est la façade faisant le lien entre vous, 
le client, et la cuisine qui crée votre demande grâce à différentes méthodes.

```mermaid
classDiagram
    Serveur -- Pate
    Serveur -- Burger
    Serveur -- Pizza
    Serveur -- Client
    Serveur : +fairePate()
    Serveur : +faireBurger()
    Serveur : +fairePizza()
    class Pate{
        +faireBouillir()
        +egouter()
        +fairePate()
        +saler()
    }
   class Pizza{
        +metIngredient()
        +faitCuirePizza()
        +etalerTomate()
    }
    class Burger{
        +assemblerBurger()
        +faitCuireViande()
        +mettreSauce()
    }
```