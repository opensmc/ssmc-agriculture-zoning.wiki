#Goal 

Create a responsive site where users can, based on a map interface, find out if they can keep bees, animals, and gardens to participate in hyperlocal food systems

#Project Roadmap

* Zoning code research (100% complete https://docs.google.com/spreadsheets/d/199shxJaRycwVGXGR46jQNyur960dnPf-L7-lIcXyKRg/edit?usp=sharing)
* Zoning code research verification with cities and County of San Mateo (SSMC)
* Residential zoning boundaries in geojson format (100% complete)
* Create map of residential zoning boundaries by city
    * Use OpenSMC CARTO account 
* Join residential zoning boundaries to zoning code research (100% complete)
* Create map with joined data
    * Use OpenSMC CARTO account
* Map functionality including: address search, 'more info' popup with permitted uses by residential zoning boundary/city (100% complete)

#Proposed functionality

* Search by address (this is one of the default widgets that can be included on your map embed) (100% complete)
* Zoning info in flyout (at hover over boundary) (100% complete)
    * Same basic information in each flyout
    * gardens_display, garden_pop_up
    * chickens_display, chickens_pop_up
    * bees_display, bees_pop_up
    * zoning_code_URL (this can be referenced in the edit HTML section of the info window wizard)
* View all zoning boundaries at once (100% complete)
* Select zoning boundaries by city (100% complete)
    * Use search feature as part of mapping platform
* Select permitted by attribute (agriculture, animals, bees)?
* Toggle layer widget on Map embed (Bees layer, Chickens layer, Gardens layer) - this is a default option (100% complete)

#Technology

* Migrated from Carto to Mapbox
* SSMC site (100% complete)
    * Embed map on SSMC site
    * Chart on SSMC site (interactive? PDF?)
    * Planting/growing season infographic

#Data

* Join zoning research to residential zoning boundaries (100% complete)
* Simplify residential zoning boundaries by city (100% complete)