![](https://github.com/aelkhoury79/Coursera_Capstone/issues/1#issue-674602045)
https://github.com/aelkhoury79/Coursera_Capstone/issues/1#issue-674602045
# Introduction/Business Problem

https://github.com/aelkhoury79/Coursera_Capstone/issues/1#issue-674602045
![xxx](https://github.com/aelkhoury79/Coursera_Capstone/issues/1#issue-674602045)
Charles is a young Parisian entrepreneur, onwer of a trendy fast-food restaurant in Paris.
During the COVID19 crisis, he faced a difficult financial situation, with a forced 3 month closure and a reduced number of customers due to space restrictions and a reduced number of tourists in the French capital.
In a bold move, he decides to adopt a new approach and invest in 2 food trucks specialised in "gourmet" but affordable snacks.
As investors and financial institutions are reluctant to provide loans, he comes to conclusion that a strong business plan is required, proving he can maximise profits by selecting a set of locations, based on a scientific approach.  
He contacts Capstone Partners Limited, a consulting company specialized in offering data science services for businesses.
As a junior Capstone data scientist team member, I will support Charles in finding the best food-truck locations

# Datasets used
As a starting point I decide to breakdown the Paris area by neighborhoods, and look for a number of statistical indicators, based on an initial business discussion:

## Basic data:

- Basic statistics per neighborhood
https://data.iledefrance.fr/api/records/1.0/search/?dataset=base-comparateur-de-territoires&q=&facet=dep

- Employment
https://data.iledefrance.fr/api/records/1.0/search/?dataset=emploi-au-quart-de-1968-a-2016-dile-de-france&q=

- List of services (garages, hospitals, post offices, etc...)
https://data.iledefrance.fr/api/records/1.0/search/?dataset=les-services-aux-particuliers-par-commune-ou-arrondissement-base-permanente-des-&q=&facet=departement&facet=libelle_de_commune

## Targeted demographic data

Locations typically associated with busy people "on the move"

- List of POS selling metro tickets
https://data.iledefrance.fr/api/records/1.0/search/?dataset=liste_des_commerces_de_proximite_agrees_par_la_ratp&q=&sort=code_postal&facet=dea_fermeture&facet=ville

- List of newspaper stands
https://data.iledefrance.fr/api/records/1.0/search/?dataset=carte-des-kiosques-presse-a-paris&q=&facet=arrdt

The data used is number of freely available datasets provided by the Paris region, on an open data platform: 
https://data.iledefrance.fr/explore/?sort=modified 

## Competition outlook data 
To complement this data, I will use Foursquare APIs to perform a benchmark on fast-food restaurants (a segment that can be considered as a direct competitor to the food truck business 




