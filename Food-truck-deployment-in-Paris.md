# Introduction/Business Problem


![vue-aerienne-de-la-tour-eiffel-le-14-juillet-2018-a-paris_6096037](https://user-images.githubusercontent.com/68711509/89582832-97d0cb00-d839-11ea-99fa-6128b477b95d.jpg)

Charles is a young Parisian entrepreneur, onwer of a trendy fast-food restaurant in Paris.
During the COVID19 crisis, he faced a difficult financial situation, with a forced 3 month closure and a reduced number of customers due to space restrictions and a reduced number of tourists in the French capital.
In a bold move, he decides to adopt a new approach and invest in 2 food trucks specialised in "gourmet" but affordable snacks.
As investors and financial institutions are reluctant to provide loans, he comes to conclusion that a strong business plan is required, proving he can maximise profits by selecting a set of locations, based on a scientific approach.  

![xxx](https://github.com/aelkhoury79/Coursera_Capstone/issues/1#issue-674602045)

He contacts Capstone Partners Limited, a consulting company specialized in offering data science services for businesses.
As a junior Capstone data scientist team member, I will support Charles in finding the best food-truck locations

# Datasets used
As a starting point I decide to breakdown the Paris area by neighborhoods, and look for a number of statistical indicators, based on an initial business discussion:

## Basic data:

- Basic statistics per neighborhood
https://data.iledefrance.fr/api/records/1.0/search/?dataset=base-comparateur-de-territoires&q=&facet=dep

- List of services (garages, hospitals, post offices, etc...)
https://data.iledefrance.fr/api/records/1.0/search/?dataset=les-services-aux-particuliers-par-commune-ou-arrondissement-base-permanente-des-&q=&facet=departement&facet=libelle_de_commune

The data used is number of freely available datasets provided by the Paris region, on an open data platform: 
https://data.iledefrance.fr/explore/?sort=modified 

## Competition outlook data 
To complement this data, we will use Foursquare APIs to perform an analysis of types of restaurants per commune 

## Methodology 
As a first approach, we will perform a generic clustering of Paris communes using base population statistics, services provided and number of restaurants.
Using this first analysis, we will perform a first selection of communes with a good potential for foodtrucks as per guidelines from Charles:
- Above average wealthy neighborhood
- High density and traffic
- Predominance of working population

Using multilinear regression analysis, we will setup a prediction model of number of restaurants per commune based on selected criteria
We will then compare predictions to actual results and pay close attentions to communes where theoretical number of restaurants far exceeds reality, in theory a sign of further "potential" for restaurant opening.  

## Results

Using Kmeans clustering, we identify 5 clusters:

![image](https://user-images.githubusercontent.com/68711509/89584302-23e3f200-d83c-11ea-90af-19c1a78c57a5.png)

* Cluster 0: Large communes, medium density, limited services 
* Cluster 1: Small communes, high density, residential, well-off
* Cluster 2: Medium communes, low density
* Cluster 3: Small communes, high-density of population and jobs
* Cluster 4: Medium communes, well off and residential

Using Folio maps, we project cluster results (3 most attractive) on a Paris map:
* Light Blue: Cluster 3 : Paris 1 and "grand boulevards" area
* Violet: Cluster 1: Wealthy and students areas
* orange: Cluster 4: Well off, residential areas


![image](https://user-images.githubusercontent.com/68711509/89584501-74f3e600-d83c-11ea-8ee8-56c9aa64ebfa.png)

This of course will not come as a surprise for Paris lovers. Paris is a heavily "centralized city", where the "inner" area (inside the périphérique) is the historically dynamic and attractive area.
We however see an emergence of a wealthy and vibrant suburbal area, especially on the west side (Neuilly, Boulogne, Issy les Moulineaux)

We take a closer look at our most attractive clusters:

**Cluster4:**

![image](https://user-images.githubusercontent.com/68711509/89585311-e8e2be00-d83d-11ea-8254-8e0620f75a70.png)

**Cluster3:**

![image](https://user-images.githubusercontent.com/68711509/89585364-00ba4200-d83e-11ea-9191-7045a4a82be1.png)

**Cluster1:**

![image](https://user-images.githubusercontent.com/68711509/89585397-129be500-d83e-11ea-881b-317f700e4666.png)

The results confirm our intuition:
Downtown remains highly attractive but competition is fierce. We will keep Paris 6 the student "Latin quarters" as it is the only commune where predicted number of restaurants still exceeds the actual figure.
We see however, that the wealthy close suburbs (cluster 4) still seem to offer interesting potential. In particular "Issy-les-Moulineaux".

For the rest of this project of the analysis, we take a closer look at Paris6 and Issy les Moulineaux.

![image](https://user-images.githubusercontent.com/68711509/89585767-c1d8bc00-d83e-11ea-9f9c-e052c9c5cc74.png)

Luckily, we don't see a predominance of fast food or street food. The Parisian landscape is still dominated by traditional restaurants, with less choice for snacking and cheap, fastly available food. This is not a surprise, given the rent cost in Paris. 
This at least confirms the initial business intuition of targeting the food truck segment as a high potential segment in paris in general.

Should Charles decide to take a closer look at paris6 and issy-les-Moulineaux, he will need to find a suitable location. At this stage he will need to map the existing venues and target a spot with high traffic but with limited restaurant offering

**Paris6:**

![image](https://user-images.githubusercontent.com/68711509/89586095-55aa8800-d83f-11ea-8b68-6cef455a1de6.png)


**Issy-les-Moulineaux**

![image](https://user-images.githubusercontent.com/68711509/89586238-9efad780-d83f-11ea-9b7d-c56da4e8fcdd.png)

## Discussion 

A few limitations need to be highlighted at this stage:
At this is an academical exercise, performed with limited time and resources, we had to focus on a limited number of freely available datasets and use them for the exercise.
In a real-world environment, where we are trying to launch a business venture, more time and money should be invested to select the most relevant datasets, for example a more specialized dataset of fast food restaurants, or current food truck locations.
Furthermore, we would need to go deeper in terms of profiling traffic per location: type of individuals, peak hours, average income.
 
On the methodology itself, we've used a selection of tools: K means and multiple linear regression.
We used "number of restaurants" and selected a number of X variables which were intuitively relevant for our study.   
In order to go further, We can of course experiment multiple models and fine tune parameters, until we reach the highest model score.
We can repeat the same choosing different X and target variables as a selection criteria.  

On the business aspects, it is important to remember that a data-driven approach only comes on top of a business-driven and entrepeneurial mindset. 
A reality check rather than a replacement of business acumen. 
 
In order to select his food truck location, we would expect Charles to use this study as a tool to "shortlist" a number of communes and location but clearly not to select the final location, which will be based on a number of additional variables: quality of the physical location itself, nearby traffic, proximity of parcs or areas customers can consume their meals, etc...


## Conclusion
The study confirms the attractiveness of Paris geographical center but also highlights fierce competition looking at the number of restaurants nearby, although the food truck business still appears to offer a high potential in all neighborhoods.
We also recommend to not to focus solely on the downtown area but consider close western suburbs, with wealthy, highly dense neighborhoods, but showing opportunities for restaurant openings vs their potential. 
Finally, when it comes to selecting a business location, we recommend to use the data science method as location shortlisting method, to be commpleted by ground and thorough business investigation.