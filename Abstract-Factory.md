# Abstract Factory

### *Le saviez-vous ?*

Très bonne question, en réalité ça permet principalement de différencier le constructeur de l'objet en lui même.
 On passe par des classes crées pour instancier les objets plutôt que d'instancier les objets avec leur propre contructeur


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