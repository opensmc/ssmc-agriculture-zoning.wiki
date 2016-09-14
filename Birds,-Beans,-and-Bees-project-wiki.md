#Goal 

Create a responsive site where users can, based on a map interface, find out if they can keep bees, animals, and gardens to participate in hyperlocal food systems

#Project Roadmap

* Zoning code research (100% complete https://docs.google.com/spreadsheets/d/199shxJaRycwVGXGR46jQNyur960dnPf-L7-lIcXyKRg/edit?usp=sharing)
* Zoning code research verification with cities and County of San Mateo (SSMC)
* Residential zoning boundaries in geojson format (57% complete)
* Create map of residential zoning boundaries by city
    * Use OpenSMC CARTO account
* Join residential zoning boundaries to zoning code research
* Create map with joined data
    * Use OpenSMC CARTO account
* Map functionality including: address search, 'more info' popup with permitted uses by residential zoning boundary/city
    * All available in CARTO?
* Chart for web and print that shows permitted uses by city and use (birds, bees, & beans)

#Proposed functionality

* Search by address (this is one of the default widgets that can be included on your map embed)
* Zoning info in flyout (at hover over boundary)
    * Same basic information in each flyout
    * gardens_display, garden_pop_up
    * chickens_display, chickens_pop_up
    * bees_display, bees_pop_up
    * zoning_code_URL (this can be referenced in the edit HTML section of the info window wizard)
* View all zoning boundaries at once?
* Select zoning boundaries by city?
* Select permitted by attribute (agriculture, animals, bees)?
* Menu/click based zoom to city?
* Chart showing what is allowed in every area (20 cities/towns + unincorporated County)
* Boundary color scheme tied to zoom level (high zoom city all one color, low zoom individual zones colors)
* Toggle layer widget on Map embed (Bees layer, Chickens layer, Gardens layer) - this is a default option
* What else?

#Technology

* Access to CARTO and ArcGIS.com resources
    * Preference for CARTO if possible
* SSMC site
    * Embed map on SSMC site
    * Chart on SSMC site (interactive? PDF?)
    * Planting/growing season infographic

#Data

* Join zoning research to residential zoning boundaries
* Simplify residential zoning boundaries by city
    * Create multipart polygons for each city?