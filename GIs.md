# Generalized Input

A `GI` is used to produce tuples through some mechanism. Common production methods include reading from the disk or producing data from a statistical distribution.

## Parameters

### Required

The following parameters must be present in all `GI` waypoints' identifiers:

```php
$identifier = [
    'kind'           => 'GI',
    'name'           => generate_name('Your class name'),
    'system_headers' => ['System headers', 'go', 'here'],
    'user_headers'   => ['User headers', 'go', 'here'],
    'lib_headers'    => ['Headers from your library', 'go', 'here'],
    'libraries'      => ['Libraries to link against during compilation'],
    'output'         => $outputs
];
```

`$outputs` must be used defined in the function that returns the `$identifier`. For instance, in the `CELFileReader` found in the [gtBio library:](https://github.com/smithjessk/gtBio/blob/master/bio/GIs/CELFileReader.h.php)

```php
$fType = lookupType('float');
$sType = lookupType('smallint');

$outputs = array_combine(array_keys($outputs),
        [lookupType('bio::Variable_Matrix', ['type' => $fType]),
         lookupType('bio::Variable_Matrix', ['type' => $fType]),
         lookupType('bio::Variable_Matrix', ['type' => $sType])]);

// Locally named outputs. Used for ProduceTuple
$outputs_ = array_combine(['intensity', 'stddev', 'pixels'], $outputs);
```