## MatrixComposite #

**Indicates the type of matrix population model (See the figure below for more information).**

* Individual - A matrix population model constructed for a single study × species × population ×
treatment × period combination

* Mean - An average (arithmetic mean) of other matrix population models (e.g. element-by-element
arithmetic mean of a population’s matrices across several time periods available)
Note: Generally, the mean values of unmanipulated and treatment matrices are to be kept independent of
each other (i.e. never calculate mean matrices across both unmanipulated and treatment matrices), and a
mean matrix for different treatments should not to be calculated/digitised in the database. Where possible the mean may be able to be split into one of the following 3 means below: 
1. Temporal Mean
2. Spatial Mean 
3. Temporal-Spatial

* Pooled - A matrix population model that has been constructed by pooling individual-level demographic
information across populations and/or periods. This type of matrix, when available, has always been
provided by the author either in the publication or through personal communications.

Annual population matrix models (those that follow population dynamics from one year to the next,
or sometimes more – some tree species are studied with a 5-year interval), element-by-element means are first
calculated across the population matrix models describing the population dynamics for time periods within
each population. Then the grand element-by-element mean is calculated across the matrix population models
for the different populations. This procedure is repeated for models describing dynamics under each imposed
treatment (pink matrices below) and for those describing the dynamics of unmanipulated populations (gray).
Note that mean population matrix models are only calculated from population matrix models that share the
same treatment (or absence of treatment).

## MatrixSeasonal (True/False) #

A boolean field that indicates whether the matrix presented was seasonal (true) or not (false). A seasonal matrix can also be created from pooled, mean or individual data and therefore we have separated seasonal from the matrix composition column that it was hosted in previously. 

* Seasonal - A matrix population model that does not describe a full annual transition, but rather a
seasonal (< 1 yr) transition. A matrix can be seasonal even if a it is constructed over several years e.g. spring in years 2000-2012. Make sure you detail that there are multiple years data in the observation column.


The figure below is a schematic showing how mean population matrix models are derived from all available
population matrix models in a study:

![](https://github.com/jonesor/compadreDB/blob/master/Protocol/images/MatrixComposite.png)

For seasonal or periodic population matrix models (e.g. for annual species), the mean seasonal population
matrix model is calculated within populations and then across populations, both for matrices describing
treated populations and for those describing populations with no imposed treatment (i.e. unmanipulated).