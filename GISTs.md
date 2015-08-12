# Generalized Iterative State Transition

Note: For a more in-depth and theoretical look at the `GIST`, consider reading [this paper](http://www.vldb.org/pvldb/vol8/p557-li.pdf). 

A `GIST` is used in queries that require examining large datasets in their entirety. For instance, a GIST is effectively used in both cross-document coreference and random forests. 

## Parameters

Some of the following code comes from the [Random Forests GIST](https://github.com/tera-insights/statistics/blob/master/GISTs/randomForestBatch.h.php):

### Required
The following parameters must be present in all `GIST` waypoints' identifiers:

```php
$identifier = [
    'kind'            => 'GIST',
    'name'            => generate_name('Your_class_name'),
    'system_headers' => ['System headers', 'go', 'here'],
    'user_headers'   => ['User headers', 'go', 'here'],
    'lib_headers'    => ['Headers from your library', 'go', 'here'],
    'libraries'      => ['Libraries to link against during compilation'],
    'iterable'        => true, # See explanation below
    'intermediate'    => false, # See explanation below
    'output'          => ['example1' => lookupType('float'), 'example2', lookupType('boolean')]
    'result_type'     => $result_type,
];
```

`$iterable` means that, while $ShouldIterate$ returns true, the process is repeated.

`$intermediate` being true means that data is produced after each iteration.

`$result_type` can be `single`, `multi`, or `fragment`. `single` means that each tuple produces one output tuple, `multi` means that each tuple produces multiple output tuples, and `fragment` means that data is passed along as it goes.

###Optional

```php
[
    'extra'           => ['Used to know various values at PHP compile time']
]
```