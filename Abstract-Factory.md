# Abstract Factory

### *Qu'est-ce que c'est au juste ?*

Très bonne question, pour commencer, l'abstract factory est une dérivée d'un autre design pattern : La Factory *(ou la fabrique:baguette_bread:)*. Une factory est un design pattern qui va séparer la création d'un objet de sa classe mère ainsi que de son utilisation. L'abstract factory reprend le même principe sauf que cette fois-ci nous allons considérer un **ensemble de de fabrique**. L'abstract factory permet donc plusieurs objets de plusieurs classes mères (là où la factory en permettait que d'instancier plusieurs objets **d'une même classe mère**).

### À quoi ça sert une "Abstract Factory" ?

Le design pattern abstract factory, en plus d'instancier plusieurs objets de plusieurs classes mères, permet de détacher les constructeurs des objets ainsi que leurs méthodes d'utilisation. Cela a plusieurs bénéfices, comme faciliter la maintenance et la compréhension de son application.
Cependant, la fabrique abstraite nécessite un travail supplémentaire lors de la conception de l'application ainsi qu'une maintenance régulière pour chaque classe ajoutée à la fabrique abstraite. En effet, ajouter une classe nous fait donc modifier notre classe abstraite.
Cela permet aussi d'éviter la redondance dans la programmation. Côté client, ce dernier ne va interagir qu'avec la classe abstraite et non pas avec les objets directement, ce qui va isoler les objets du client.

### Exemple

Nous allons prendre en exemple le code présent dans [ce dépôt](https://github.com/JulesVolpei/designPattern/tree/main/DesignedPattern/src/AbstractFactory).

Nous avons donc pour commencer trois classes : une classe abstraite ```Telephone``` ainsi que deux classes ```Samsung``` et ```IPhone``` qui héritent de notre première classe.

```java
public abstract class Telephone {

    public abstract String getModele();
    public abstract String getSysteme();

    @Override
    public String toString() {
        return "Modèle = " + this.getModele() + ", système = " + this.getSysteme();
    }
}
```

```java
public class Samsung extends Telephone {
    private String modele;
    private String systeme;

    public Samsung(String modele, String systeme) {
        this.modele = modele;
        this.systeme = systeme;
    }

    @Override
    public String getModele() {
        return modele;
    }

    @Override
    public String getSysteme() {
        return systeme;
    }
}
```
```java
public class iPhone extends Telephone{
    private String modele;
    private String systeme;

    public iPhone(String modele, String systeme) {
        this.modele = modele;
        this.systeme = systeme;
    }

    @Override
    public String getModele() {
        return modele;
    }

    @Override
    public String getSysteme() {
        return systeme;
    }
}
```

Ensuite, nous allons créer notre fabrique abstraite qui est une interface avec une seule méthode : un constructeur pour notre classe mère.

```java
public interface TelephoneAbstractFactory {

    // L'interface ne comporte qu'une méthode qui sera transmise à chacune des usines
    Telephone createTelephone();
}
```

Il faut par la suite créer les fabriques  en liant avec les objets héritant de notre classe mère.

```java
public class iPhoneFactory implements TelephoneAbstractFactory{
    private String modele;
    private String systeme;

    public iPhoneFactory(String modele, String systeme) {
        this.modele = modele;
        this.systeme = systeme;
    }

    @Override
    public Telephone createTelephone() {
        // Instancie un nouvel AbstractFactory.iPhone
        return new iPhone(modele, systeme);
    }
}
```

```java
public class SamsungFactory implements TelephoneAbstractFactory {
    private String modele;
    private String systeme;

    public SamsungFactory(String modele, String systeme) {
        this.modele = modele;
        this.systeme = systeme;
    }

    @Override
    public Telephone createTelephone() {
        return new Samsung(modele, systeme);
    }
}
```

Enfin, il nous faut créer une dernière fabrique : une fabrique pour la classe mère avec une méthode static prenant en paramètre un objet d'une classe implémentant notre fabrique abstraite.

```java
public class TelephoneFactory {

    public static Telephone createTelephone(TelephoneAbstractFactory factory) {
        // Appel de la méthode createTelephone() afin de pouvoir créer l'objet à partir de sa factory
        return factory.createTelephone();
    }
}
```

Ainsi, la déclaration d'un objet dans notre exemple ressemble à ça : 

```java
Telephone telephone1 = TelephoneFactory.createTelephone(new iPhoneFactory("SE", "IOS 16.1"));
Telephone telephone2 = TelephoneFactory.createTelephone(new SamsungFactory("Galaxy S7", "Android 4.3"));
```

Vous trouverez également ci-dessous le diagramme de classe associé à notre exemple.






```mermaid
classDiagram
    class Telephone {
        <<abstract>>
        -String modele
        -String systeme
        +getModele()String
        +getSysteme()String
        +toString()String
    }
    class iPhone{
        -String modele
        -String systeme
        +getModele()String
        +getSysteme()String
    }
   class Samsung{
        -String modele
        -String systeme
        +getModele()String
        +getSysteme()String
    }

    class TelephoneAbstractFactory {
        <<interface>>
    }

    class SamsungFactory{
        -String modele
        -String systeme
        +createTelephone()Telephone
    }
   class iPhoneFactory{
        -String modele
        -String systeme
        +createTelephone()Telephone
    }
    
    class TelephoneFactory{
        +createTelephone(TelephoneAbstractFactory)$Telephone
    }
    Telephone <|-- iPhone
    Telephone <|-- Samsung
    TelephoneAbstractFactory <.. SamsungFactory
    TelephoneAbstractFactory <.. iPhoneFactory
```