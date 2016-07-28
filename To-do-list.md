# To-do list

## Database structure and migration
* Fix migration problem, matrices are grouped by population name, rather than geometries
* Add GBIF taxon key field
* Other submatrices (U+F+C)
* Stage Classes
* Data from descriptor file (not in compadre 3.2.1)
 * study reason
 * etc
* add other fields (once decisions have been made)
 * matrix independence

## Functionality
* Ability to undo changes

## Front end
* Create and route forms for editing populations
* Create and route forms for editing matrices
* list.js summary of populations and filter for study 
* Write JS to add leaflet map markers onto the map
* Make map markers link to population section
* Colour coded matrix information tags;
 * Mean/individual/season
 * Colour for year
 * hex colour hashing for treatment
 * wild/captive
 * studied sex, all = white, male = blue, female = red

## Formatting and data
* Sort unicode
* Use taxize R package to get GBIF taxon IDs

## Other
* Get it on to the Exeter server?

## Wiki
* How to make forms
* Routing
