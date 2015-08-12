# Generalized Iterative State Transition

Note: For a more in-depth and theoretical look at the `GIST`, consider reading [this paper](http://www.vldb.org/pvldb/vol8/p557-li.pdf). 

A `GIST` is used in queries that require examining large datasets in their entirety. For instance, a GIST is effectively used in both cross-document coreference and random forests. 

## Parameters

The following code comes from the [Random Forests GIST](https://github.com/tera-insights/statistics/blob/master/GISTs/randomForestBatch.h.php):

### Required
The following parameters must be present in all `GIST` waypoints' identifiers:

```php
$identifier = [
  
]