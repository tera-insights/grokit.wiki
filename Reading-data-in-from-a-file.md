There are several steps involved in writing an R function to access data from within a file.

Take, for example, the `ReadCSV` function in `gtBase`:

    alias <- create.alias("read")
    gi <- GI(base::CSVReader, skip = skip, sep = sep, simple = simple, nullable = nullable, n = n)
    data <- Input(files = files, alias = alias, gi = gi, schema = schema, types = types)

`data` can then be interacted with by, for instance, calling `as.data.frame` on it.

Under the hood, a few things are happening. `Input` is a function also defined in `gtBase`, and its `gi` argument must have class `GI` (which stands for Generalized Input).

The first argument to the function `GI` is a reference to a PHP function that interops with a C++ header file to create a GI class. This C++ class knows how to produce certain outputs given certain information. Particularly, in `CSVReader`, the constructor takes a reference to a `GIStreamProxy` and can produce the Grokit internal representation of a CSV file.