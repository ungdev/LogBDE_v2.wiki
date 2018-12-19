  
Ce schema va legerement evoluer au cours du temps notamment pour l'appartenance d'un item a une asso. Mais aussi si tu as une suggestion

si tu veux generer un jeu de donnees de ce schema : https://mockaroo.com/b6fc2b50
-------


Name : Type  | Description
  ------------- | -------------
  **_id** : `Mongo Object ID`  | Identifiant unique d'un Item
  **name** : `String`  | le nom de l'Item
  **isConsumable** : `Boolean`  | l'Item peut etre soit consommable (Stylo) soit non consommable (Ordinateur)
  **quantity** : `Number`  | la quantite de l'Item -> si pas consommable quantity = 1
  **description** : `String`  | la description d'un Item ou des Items si quantity > 1
  **createdAt** : `Date (dd/mm/yyyy)`  | date d'ajout dans la base de donnes
  **location** : `String`  | emplacement actuel de l'objet
  **history** : `JSON Array`  | l'historique de l'Item s'il n'est pas consommable, sinon la propriete n'existe pas
  **> history.location** : `String`  | emplacement anterieur de l'Item
  **> history.description** : `String`  | description au monent de la fin du pret de l'Item
  **> history.date** : `String`  | date de rendu de l'Item
  **> history.suretyBondTaken** : `Number (x.xx)`  | la caution de l'Item
  **isBorrowed** : `Boolean`  | `true` si l'Item est en cours d'emprunt, s'il est consommable la propriete n'existe pas
  **price** : `Number (x.xx)`  | le prix de l'Item si c'est un consommable
  **reservedBy** : `JSON Array`  | ensemble des réservations de l'item, s'il est consommable la propriete n'existe pas 
  **> reservedBy._id** : `Mongo Object ID`  | identifant unique d'un User qui a reserve l'Item
  **> reservedBy.fullName** : `String`  | le nom complet de l'User
  **> reservedBy.startDate** : `Date (dd/mm/yyyy)`  | la date du debut de la reservation
  **> reservedBy.endDate** : `Date (dd/mm/yyyy)`  | la date de fin de la reservation
  **categories** : `String[]`  | les categories de l'Item ( Ex : `["Ordinateur", "16Go", "SSD"]`)
  **statuses** : `JSON Array`  | les status d'un item au cours du temps (aka Big Data)
  **> statuses.name** : `String`  | le nom du status (Ex : `"Surplus", "Manque", "Fissure", "Dechirure"`)
  **> statuses.date** : `Date (dd/mm/yyyy)`  | la date d'apparution du statut
  **imageName** : `String`  | le nom de l'image avec son extension
  **isAssoOnly** : `Boolean`  | si l'Item est uniquement disponible aux Asso ou a tout le monde


## Exemple d'un item consommable

```js
{
    _id:"5c196045fc13ae74bb000002",
    name: "Cafe Royale",
    isConsumable: true,
    quantity: 4,
    description: "Universal transitional structure",
    createdAt: "17/01/2017",
    location: "0 Butterfield Trail",
    price: 18.7,
    categories: ["Ordinateur","Stylo"],
    statuses: [
               {
                 "name": "Surplus",
                 "date": "01/03/2017"
               }
              ]
}
```
## Exemple d'un item NON consommable

```js
{
    _id:"5c196045fc13ae74bb000005",
    name: "Peppercorns - Green",
    isConsumable: false,
    description: "Customizable optimal extranet",
    createdAt: "30/01/2017",
    location: "3085 Declaration Lane",
    suretyBond: 12.21,
    history: [
      {
        location: "72738 Cardinal Center",
        description: "Robust client-server projection",
        date: "27/05/2017",
        suretyBondTaken: 9.46
      },
      {
        location: "27988 Lawn Avenue",
        description: "Polarised interactive protocol",
        date: "15/03/2017",
        suretyBondTaken: 6.98
      }
    ],
    isBorrowed: false,
    reservedBy: [
      {
        _id:"5c196045fc13ae74bb000006",
        fullName: "Urbano Hauger",
        startDate: "26/11/2018",
        endDate: "10/12/2018"
      }
    ],
    categories: [
      "Ordinateur",
      "Stylo"
    ],
    statuses: [
      {
        "name": "Fissure",
        "date": "01/03/2017"
      }
    ]
}
```