Queries for MongoDB's USer Stories.

US M1:

Une query pour récupérer le profil utilisateur:
```js
db.Users.find({"Email":  {$eq: Email}})
```
Une autre pour récupérer les 10 derniers trajets:
```js
db.Trip.aggregate([
    $lookup : 
    {
        from: "User",
        localField: "Passengers",
        foreignField: "_id",
        as: "user_id",
    },
    $sort: {"Date": -1},
    $limit: 10
])
```
Deux requêtes différentes en fonction de comment l'application est faite: si on décide d'afficher les 10 derniers trajets dans une page différente du profil, inutile d'aller les chercher en même temps que le profil.

US M2:
Requête pour lister les véhicules d'un type donné disponibles dans un arrondissement:
```js
db.Véhicule.aggregate([
    $match: {    //Query
        "Type": Type,
        "Station.CodePostal": CodePostal
    },
    $group: {
        "_id": null,
        "Count": {"$sum": 1}
    }
    //Projection
    $project: 
    {
        "Type": 1,
        "Count": 1,
        "Station.CodePostal": 1
    }
    
])
```

US M3:
Requête pour obtenir le nombre de trajets par jour, la distance moyenne et les 5 conducteurs qui cumulent le plus de trajets:
```js

```


US M4:
Recherche full-text sur les commentaires des utilisateurs après leurs trajets:
```js
db.Trip.aggregate([
    {
        $match: {
            $text: { 
                $search: search,
                $caseSensitive: bCaseSensitive
            }
        }
    },
    {
        $sort: { score : {$meta: "textScore"}}
    }
])
```