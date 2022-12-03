# Abstract Factory

### *Qu'est-ce que c'est au juste ?*

Très bonne question, pour commencer, l'abstract factory est une dérivée d'un autre design pattern : La Factory *(ou la fabrique:baguette_bread:)*. Une factory est un design pattern qui va séparer la création d'un objet de sa classe mère ainsi que de son utilisation. L'abstract factory reprend le même principe sauf que cette fois-ci nous allons considérer un **ensemble de de fabrique**. L'abstract factory permet donc plusieurs objets de plusieurs classes mères (là où la factory en permettait que d'instancier plusieurs objets **d'une même classe mère**).

### À quoi ça sert une "Abstract Factory" ?

Le design pattern abstract factory, en plus d'instancier plusieurs objets de plusieurs classes mères, permet de détacher les constructeurs des objets ainsi que leurs méthodes d'utilisation. Cela a plusieurs bénéfices, comme faciliter la maintenance et la compréhension de son application.


Le probleme interviens lorsque l'on rajoute des sous classe concrètes : il faut alors modifier notre classe abstraite 
gérant nos sous classes, ce qui peut être (très) long. On ajoute alors une interface qui contient toutes les signatures 
des classes concrète, afin de définir nos objets.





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