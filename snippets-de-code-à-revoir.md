### À revoir

* PlantDetail.tsx : L37 ADD ... || path === "/visitor/public/:id") ...
* App.tsx L45 CHANGE PATH FROM /visitor/plants/public/:id TO /visitor/public/:id
* le back btn -> dans PlantDetail -> (IonBackButton envoi vers la bonne route mais le component ne s'affiche pas)

### Résolu

* search bar -> la recherche marche seulement à l'ajout d'une recherche
* liste perso ne s'affiche plus à l'init