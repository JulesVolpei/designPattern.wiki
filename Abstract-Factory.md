# Abstract Factory

### *Qu'est-ce que c'est au juste ?*

Très bonne question, pour commencer, l'abstract factory est une dérivée d'un autre design pattern : La Factory *(ou la fabrique:baguette_bread:)*. C'est également un design pattern qui fait parti de la famille des constructeurs. Une factory est un design pattern qui va séparer la création d'un objet de sa classe mère ainsi que de son utilisation. L'abstract factory reprend le même principe sauf que cette fois-ci nous allons considérer un **ensemble de fabrique**. L'abstract factory permet donc de créer plusieurs objets de plusieurs classes mères (là où la factory en permettait que d'instancier plusieurs objets **d'une même classe mère**).

### À quoi ça sert une "Abstract Factory" ?

Le design pattern abstract factory, en plus d'instancier plusieurs objets de plusieurs classes mères, permet de détacher les constructeurs des objets ainsi que leurs méthodes d'utilisation. Cela a plusieurs bénéfices, comme faciliter la maintenance et la compréhension de son application.
Cependant, la fabrique abstraite nécessite un travail supplémentaire lors de la conception de l'application ainsi qu'une maintenance régulière pour chaque classe ajoutée à la fabrique abstraite. En effet, ajouter une classe nous fait donc modifier notre classe abstraite.
Cela permet aussi d'éviter la redondance dans la programmation. Côté client, ce dernier ne va interagir qu'avec la classe abstraite et non pas avec les objets directement, ce qui va isoler les objets du client.

### Exemple

Nous allons prendre en exemple le code présent dans [ce dépôt](https://github.com/JulesVolpei/designPattern/tree/main/DesignedPattern/src/AbstractFactory).

Imaginons que dans un monde fictif, il existe deux grandes marques de téléphones que l'on va nommer ```IPhone``` et ```Samsung``` et un client veut se procurer un téléphone de chaque marque. Ces derniers commercialisent leurs téléphones dans deux couleurs différentes : Rouge et noir. Mais le client veut un téléphone Samsung et IPhone du même coloris. De plus, par manque de variété, plusieurs coloris sont susceptibles d'arriver par la suite et restructurer le code à chaque ajout de couleur n'est pas envisageable. 

Nous allons évidemment résoudre ce problème à l'aide d'une **fabrique abstraite**. On commence donc par crée une classe abstraite ```Telephone``` et les deux classes abstraites qui vont hériter de ```Telephone```.


```java
public abstract class Telephone {

    public abstract String getModele();
    public abstract String getSysteme();

    public abstract String getCouleur();

    @Override
    public String toString() {
        return "Modèle = " + this.getModele() + ", système = " + this.getSysteme() + ", couleur = " + this.getCouleur();
    }
}
```

```java
public abstract class Samsung extends Telephone {
    private String modele;
    private String systeme;

    private String couleur;
    @Override
    public abstract String getModele();

    @Override
    public abstract String getSysteme();

    @Override
    public abstract String getCouleur();
}
```
```java
public abstract class iPhone extends Telephone{
    private String modele;
    private String systeme;

    private String couleur;

    @Override
    public abstract String getModele();

    @Override
    public abstract String getSysteme();

    @Override
    public abstract String getCouleur();
}
```

Ensuite, Il nous faut créer ensuite les classes des objets concrets, c'est-à-dire nos téléphones de couleurs.

```java
public class iPhoneRouge extends iPhone{
    private String modele;
    private String systeme;
    private String couleur = "Rouge";
    public iPhoneRouge(String modele, String systeme) {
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
    @Override
    public String getCouleur() {
        return couleur;
    }
}

public class iPhoneNoir extends iPhone{
    private String modele;
    private String systeme;
    private String couleur = "Noir";
    public iPhoneNoir(String modele, String systeme) {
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
    @Override
    public String getCouleur() {
        return couleur;
    }
}
```

```java
public class SamsungRouge extends Samsung{
    private String couleur = "Rouge";
    private String modele;
    private String systeme;

    public SamsungRouge(String modele, String systeme) {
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
    @Override
    public String getCouleur() {
        return couleur;
    }
}

public class SamsungNoir extends Samsung{
    private String couleur = "Noir";
    private String modele;
    private String systeme;
    public SamsungNoir(String modele, String systeme) {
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

    @Override
    public String getCouleur() {
        return couleur;
    }
}
```

Une fois fait, il nous faut créer notre fabrique abstraite pour téléphone qui prendra la forme d'une interface avec deux méthodes : une pour créer un téléphone rouge et l'autre pour créer un téléphone noir.

```java
public interface TelephoneAbstractFactory {
    Telephone createTelephoneRouge();
    Telephone createTelephoneNoir();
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
    public Telephone createTelephoneRouge() {
        return new iPhoneRouge(modele, systeme);
    }

    @Override
    public Telephone createTelephoneNoir() {
        return new iPhoneNoir(modele, systeme);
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
    public Telephone createTelephoneRouge() {
        return new SamsungRouge(modele, systeme);
    }

    @Override
    public Telephone createTelephoneNoir() {
        return new SamsungNoir(modele, systeme);
    }
}
```

Enfin, il nous faut créer une dernière fabrique : une fabrique pour la classe mère avec une méthode static par méthode visant à créer un objet concret prenant en paramètre un objet d'une classe implémentant notre fabrique abstraite.

```java
public class TelephoneFactory {

    public static Telephone createTelephoneRouge(TelephoneAbstractFactory factory) {
        return factory.createTelephoneRouge();
    }

    public static Telephone createTelephoneNoir(TelephoneAbstractFactory factory) {
        return factory.createTelephoneNoir();
    }
}
```

Ainsi, la déclaration d'un objet dans notre exemple ressemble à ça : 

```java
Telephone telephoneUn = TelephoneFactory.createTelephoneNoir(new iPhoneFactory("SE", "IOS 16.1"));
Telephone telephoneDeux = TelephoneFactory.createTelephoneNoir(new SamsungFactory("Galaxy S7", "Android 4.3"));
```

Vous trouverez également ci-dessous le diagramme de classe associé à notre exemple.






```mermaid
classDiagram
    class Telephone {
        <<abstract>>
        -String modele
        -String systeme
        -String couleur
        +getModele()String
        +getSysteme()String
        +getCouleur()String
        +toString()String
    }
    class iPhone{
        <<abstract>>
        -String modele
        -String systeme
        -String couleur
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }
   class Samsung{
        <<abstract>>
        -String modele
        -String systeme
        -String couleur
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }

    class TelephoneAbstractFactory {
        <<interface>>
        createTelephoneNoir()Telephone
        createTelephoneRouge()Telephone
    }

    class SamsungFactory{
        -String modele
        -String systeme
        +createTelephoneRouge()SamsungRouge
        +createTelephoneNoir()SamsungNoir
    }
   class iPhoneFactory{
        -String modele
        -String systeme
        +createTelephoneRouge()iPhoneRouge
        +createTelephoneNoir()iPhoneNoir
    }
    
    class TelephoneFactory{
        +createTelephoneNoir(TelephoneAbstractFactory)$Telephone
        +createTelephoneRouge(TelephoneAbstractFactory)$Telephone
    }
    class iPhoneRouge {
        -String modele
        -String systeme
        -String couleur = "Rouge"
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }
    class iPhoneNoir {
        -String modele
        -String systeme
        -String couleur = "Noir"
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }
    class SamsungRouge {
        -String modele
        -String systeme
        -String couleur = "Rouge"
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }
    class SamsungNoir {
        -String modele
        -String systeme
        -String couleur = "Noir"
        +getModele()String
        +getCouleur()String
        +getSysteme()String
    }


    Telephone <|-- iPhone
    Telephone <|-- Samsung
    iPhone <|-- iPhoneRouge
    iPhone <|-- iPhoneNoir
    Samsung <|-- SamsungRouge
    Samsung <|-- SamsungNoir
    TelephoneAbstractFactory <.. SamsungFactory
    TelephoneAbstractFactory <.. iPhoneFactory
```

Sources : https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiHkrijy-L7AhVDcKQEHYHsBCkQFnoECBUQAQ&url=https%3A%2F%2Frefactoring.guru%2Ffr%2Fdesign-patterns%2Fabstract-factory&usg=AOvVaw1jp2OkUL-QcWJB4PpMMXSF

https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiHkrijy-L7AhVDcKQEHYHsBCkQFnoECA0QAQ&url=https%3A%2F%2Fwww.codingame.com%2Fplaygrounds%2F36103%2Fdesign-pattern-factory-abstract-factory%2Fdesign-pattern-abstract-factory&usg=AOvVaw2EMgzG5alN7K52MDQbVLv5