# Facade

### *Qu'est ce qu'une façade ?*

Comme son nom l'indique, une façade en quelque sorte comme un intermédiaire entre l'utilisateur et les méthodes utiles.
Elles permettent de simplifier l'utilisation du code pour l'utilisateur en faisant passer toutes les méthodes utiles dans une seule méthode.
Elles cachent une conception complexe.
Une façade permet au client d’utiliser simplement le code alors que beaucoup de choses se passent en arrière-plan.

### *Quelques exemples*

Par exemple si je veux générer un cercle, je demande à la façade de faire un cercle, derrière 
l’action “faire une cercle” va utiliser différentes méthodes pour aboutir au résultat voulu par l'utilisateur.

Autre exemple, dans un restaurant, vous êtes le client et le serveur est la façade faisant le lien entre vous, 
le client, et la cuisine qui crée votre demande grâce à différentes méthodes.

### *Diagramme de classe avec l'exemple  du restaurant :*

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

### *Exemple du restaurant avec une implémentation en java*

Modélisation du client (utilisateur) : 

```java
public class Client {
    public static void main(String[] args) {
        System.out.println(Serveur.livrerPlat(TypePlat.PIZZA));
        System.out.println(Serveur.livrerPlat(TypePlat.BURGER));
        System.out.println(Serveur.livrerPlat(TypePlat.PATE));
    }
}
```
Comme on peut le voir le client ne fait que demander un certain type de plat sans préciser comment il sera fait.
C'est la façade qui va s'en occuper.

Modélisation des différent plats : 

```java
public class Burger {
    public String NourriturePrete (){
        return "Facade.Burger pret";
    }
}

public class Pate {

    public String NourriturePrete (){
        return "pate prete";
    }
}

public class Pizza {

    public String NourriturePrete (){
        return "pizza prete";
    }
}
```
On peut rajouter plusieurs méthode pour  rendre la modélisation plus complexe et donner réellement de l'intérêt à l'utilisation de la façade.

Voici la façade qui va "orchestrer" la création et la modélisation des différents plats selon la demande client : 

```java
public class Serveur {

    public static String livrerPlat(TypePlat typePlat){
        switch(typePlat){
            case PIZZA:
                Burger burger = new Burger();
                return burger.NourriturePrete();
            case BURGER:
                Pizza pizza = new Pizza();
                return pizza.NourriturePrete();
            case PATE:
                Pate pate = new Pate();
                return pate.NourriturePrete();
        }
        return null;
    }
}
```

L'enum est là uniquement pour rendre l'utilisation de la façade par l'utilisateur plus simple : 

```java
public enum TypePlat {
    PATE,
    PIZZA,
    BURGER;
}
```