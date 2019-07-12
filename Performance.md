AutoDB was developed with a high emphasis on performance and also ease of use. In order to examine the relative performance of AutoDB, it is necessary to compare it to other pure Python databases. The most obvious choice for comparison is TinyDB, which is a JSON-backed database that is written to espouse many of the same design principles that AutoDB does. So how then do these two different databases stack up?

I wrote a script that will store about 35,000 average-sized Python dataclasses (from Python 3.7) in both AutoDB and TinyDB instances and record the time for each operation. TinyDB can only serialize Python dictionaries, so two values for insertion will be given. The first will correspond to the insertion time of pre-converted dataclasses and the second will include the time that it takes to transform said dataclasses into dictionaries. For retrieval, only the time that it takes to return a list of all matching items (dataclass or dictionary) is counted. This is because it can be rather tricky to change a dictionary back into a Python object, and would unfairly skew the results.

The dataclasses themselves were created/retrieved using the `pcpartpicker` Python API (of which I am the author). The results are as listed below:

AutoDB:
 - Inserting all of the items: ~1.7 seconds.
 - Searching for "GeIL" brand memory objects: ~0.007 seconds.

TinyDB:
 - Inserting all of the items as dictionaries: ~0.2 seconds.
 - Inserting all of the items including the conversion to dictionaries: ~1.6 seconds.
 - Searching for "GeIL" brand memory objects: ~0.23 seconds.

As you can see, TinyDB is much, much faster at inserting if you are using regular dictionaries. However, as soon as you want to store something more complicated in your database, that edge disappears almost entirely.

When it comes to retrieval, AutoDB is by far superior though, as it has O(log n) retrieval times compared to the O(n) retrieval time for TinyDB. If you were to convert the TinyDB dictionary back into a dataclass, the contrast would be even more stark.

Another benchmark with ~350,000 dataclasses:

AutoDB:
 - Inserting all of the items: ~18.25 seconds.
 - Searching for "GeIL" memory: ~0.087 seconds.

TinyDB:
 - Inserting all of the items as dictionaries: ~2 seconds.
 - Inserting all of the items including the conversion to dictionaries: ~17.74 seconds.
 - Searching for "GeIL" memory: ~2.88 seconds.