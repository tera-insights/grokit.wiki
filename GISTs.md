# Generalized Iterative State Transition

Note: For a more in-depth and theoretical look at the `GIST`, consider reading [this paper](http://www.vldb.org/pvldb/vol8/p557-li.pdf). 

A `GIST` is used in queries that require examining large datasets in their entirety. For instance, a GIST is effectively used in both cross-document coreference and random forests. 

## Parameters

### Required
The following parameters must be present in all `GIST` waypoints' identifiers:

`'kind'` 
: Must be `'GIST'`. 

`'name'` 
: Typically randomly generated using, e.g., `generate_name('Your_class_name')`

`'output'` 
: An associative array mapping output names to their types. See below for an example

`'result_type'` 
: Can be `'single'`, `'multi'`, or `'fragment'`. `'single'` means that each tuple produces one output tuple, `'multi'` means that each tuple produces multiple output tuples, and `'fragment'` means that data is passed along as it goes.

### Optional

The following parameters either have a default value or are not required at all.

`'system_headers'`
: Defaults to an empty array. Put here any system headers to be linked against.

`'libraries'`
: Defaults to an empty array. Put here any libraries to link against. 

`'user_headers'`
: Defaults to an empty array. Put here any user headers to be linked against.

`'lib_headers'`
: Defaults to an empty array. Put here any headers you want to link against from the `include` folder.

`'extra'` 
: Defaults to an empty array. Used to know various values at PHP compile time.

`'iterable'`
:  Defaults to false. If true, while `ShouldIterate` returns true, the process is repeated.

`'intermediate'`
: Defaults to false. If true, data is produced after each iteration.

### Example

Some of the following code comes from the [Random Forests GIST](https://github.com/tera-insights/statistics/blob/master/GISTs/randomForestBatch.h.php):

```php
$identifier = [
    'kind'            => 'GIST',
    'name'            => generate_name('RFB'),
    'system_headers' => ['armadillo', 'vector', 'mutex'],
    'user_headers'   => [],
    'lib_headers'    => ['tree.h'],
    'libraries'      => ['armadillo', 'opencv_core', 'opencv_ml'],
    'iterable'        => true, 
    'intermediate'    => false, 
    'output'          => ['example1' => lookupType('float'), 'example2', lookupType('boolean')]
    'result_type'     => ['fragment'],
];

return $identifier;
```

## Methods

A `GIST` class must implement the following methods:

```c++
using WorkUnit = std::pair<LocalScheduler*, cGLA*>;
using WorkUnits = std::vector<WorkUnit>;

void PrepareRound(WorkUnits& workers, int suggested_num_workers) {}
void DoStep(Task& task, cGLA& gla) {}
void GetResult(<?=typed_ref_args($output)?>) {}
``` 

Note that, for these methods to compile, you must also define structs or classes for `LocalScheduler` and `cGLA`. An example can be found [here](https://github.com/tera-insights/statistics/blob/master/GISTs/randomForestBatch.h.php#L128). 