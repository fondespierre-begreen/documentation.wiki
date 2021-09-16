### À revoir

* Home.tsx : slider n'affiche que l'image de la première carte à l'initialisation. Après changement de tab tout fonctionne !
* PlantCreateCartd.tsx : Faire du CSS sur le form ET AJOUTER LA PHOTO (camera et gallery)
* PlantEditCartd.tsx : Pareil
* SerieReview.tsx : image object-position: center;

### Résolu

* search bar -> la recherche marche seulement à l'ajout d'une recherche
* liste perso ne s'affiche plus à l'init
* le back btn -> dans PlantDetail -> (IonBackButton envoi vers la bonne route mais le component ne s'affiche pas)
* App.tsx L45 CHANGE PATH FROM /visitor/plants/public/:id TO /visitor/public/:id
* PlantDetail.tsx : L37 ADD ... || path === "/visitor/public/:id") ...
* SerieCreateTwo.tsx : Les radio btn du formulaire ne se réinitialise qu'une fois sur deux