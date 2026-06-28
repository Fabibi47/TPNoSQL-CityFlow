Collections:
```
User :
    _id,
    Nom: string,
    Prénom: string,
    Email: string,
    Tél: string,
    isConducteur: bool

Vehicle:
    _id,
    Type: string,
    Station: {
        Ville: string,
        Rue: string,
        CodePostal: string
    }

Trip:
    _id,
    Étapes: [
        Station: {
            Ville: string,
            Rue: string,
            CodePostal: string
        }
        Date: date
    ],
    Véhicule: référence,
    Conducteur: référence,
    Passagers: [références],
    Commentaires: [
        Commentaire: {
            Auteur: [référence],
            Contenu: string
        }
    ]
```