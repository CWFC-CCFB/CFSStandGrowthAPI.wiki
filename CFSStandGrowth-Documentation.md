# API Endpoints
Note : All endpoints return JSON formatted data

## MetaModel API
This API is used to list and filter metamodels so that the user can get a list of potential metamodels which can then be examined and refined to select which one will be used for predictions.  The **mmid** field is the unique metamodel ID to store for later prediction calls.

### /metamodels
This method lists all the metamodels available in the database.  It also exposes the available fields in a metamodel, so the user can select one or more fields to use in a filter query explained below.

### /filter?query=
This method applies a simple filtering query to the metamodels database and returns the metamodels that match the query.
Query basic syntax is field:value in which case returned metamodels will have "value" in "field".
Basic queries can also use the "{@literal <}" or "{@literal >}" operators on numerical values.

Multiple queries can be combined with "," (AND logical operator) or "'" (OR logical operator).

**Basic example**

~~~
?query=mmid:FMU02664
~~~

will return all metamodels where mmid contains "FMU02664"

**example with AND operator**

~~~
?query=mmid:FMU02664,outputType:Coniferous 
~~~

will return all metamodels where mmid contains "FMU02664" AND where outputType contains "Coniferous"

**example with OR operator**

~~~
?query=mmid:FMU02664'outputType:Coniferous 
~~~

will return all metamodels where mmid contains "FMU02664" OR where outputType contains "Coniferous"

**example with numerical comparison **

~~~
?query=nbRealizations>1000 
~~~

will return all metamodels where nbRealizations is higher than 1000

## Prediction API
This API allows getting predictions from a single metamodel using its mmid.

### /predict?mmid=...&ageyrmin=...&ageyrmax=...[&step=...][&varout=...]
This endpoint gets a single prediction set from a metamodel and optionally the variance.

**Parameters : **

> **mmid** The unique id of the metamodel (mmid)

> **ageyrmin** The starting desired ageyr (will be included). Range=[1,150]

> **ageyrmax** The end desired ageyr (will be included). Range=[ageyrmin+1,150]

> **step** (optional) The number of years between each step (default value is 1). Range=[1,ageyrmax-ageyrmin]

> **varout**(optional) The desired variance output.  Default value is "none".  Other possible values are : "PARAMEST" (Parameter Estimates) and "PARAMESTRE" (Parameter Estimates with Random Effect)

**return value**

a hashmap containing :

> predictions under the key "predictions" containing :
> * prediction value with the ageyear as key

> variance data under the key "predictionVariance" if PARAMEST or PARAMESTRE was specified in the varout param containing :
> * variance value with the ageyear as key

### /predictmc?mmid=...&ageyrmin=...&ageyrmax=...[&step=...][&nbsub=...][&nbreal=...]
This endpoint gets multiple prediction sets from a metamodel using Monte Carlo simulation of its parameters.

**Parameters : **

> **mmid** The unique id of the metamodel (mmid)

> **ageyrmin** The starting desired ageyr (will be included). Range=[1,150]

> **ageyrmax** The end desired ageyr (will be included). Range=[ageyrmin+1,150]

> **step** (optional) The number of years between each step (default value is 1). Range=[1,ageyrmax-ageyrmin]

> **nbsub** (optional) The desired number of subjects in the output data (default value is 1). Range=[1,1000]

> **nbreal** (optional) The desired number of realizations in the output data (default value is 1). Range=[1,1000]

**return value**

a hashmap containing :

> realizations under their int id containing :
> > subject under their int id containing :
> > * prediction value with the ageyear as key
