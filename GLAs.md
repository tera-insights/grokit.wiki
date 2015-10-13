# Generalized Linear Algorithm

A `GLA` is an arbitrarily parallelizable algorithm that is effective for many tasks, such as [decision trees](https://github.com/tera-insights/statistics/blob/master/GLAs/decisionTree.h.php). 

## Parameters

### Required
The following parameters must be present in all `GLA` waypoints' identifiers:

`'kind'` 
: Must be `'GLA'`. 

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

### Example

Some of the following code comes from the [Decision Trees GLA](https://github.com/tera-insights/statistics/blob/master/GLAs/decisionTree.h.php):

```php
return [
        'kind'            => 'GLA',
        'name'            => $t_args['className'],
        'system_headers'  => ['armadillo', 'limits'],
        'user_headers'    => [],
        'lib_headers'     => ['regressiontree.h', 'binaryregressiontree.h', 'binaryobliquesplitter.h', 'multinormal.h'],
        'libraries'       => ['armadillo', 'jsoncpp'],
        'iterable'        => true,
        'input'           => $inputs,
        'output'          => $outputs,
        'generated_state' => $constantState,
        'result_type'     => 'single',
    ];
```

## Methods

A `GLA` class must implement the following methods:

```c++
void AddItem(<?=const_typed_ref_args($inputs)?>) {}
void AddState(const <?=$className?& other) {}
bool ShouldIterate(<?=$constantState?>& state) {}
```