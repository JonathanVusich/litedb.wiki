AutoDB was developed with a high emphasis on performance and also ease of use. In order to examine the relative performance of AutoDB, it is necessary to compare it to other pure Python databases. The most obvious choice for comparison is TinyDB, which is a JSON-backed database that is written to espouse many of the same design principles that AutoDB does. So how then do these two different databases stack up?

I wrote a script that will store about 35,000 average-sized Python dataclasses (from Python 3.7) in both AutoDB and TinyDB instances and record the time for each operation. The dataclasses were created/retrieved using the `pcpartpicker` Python API (of which I am the author). The results are as listed below:

AutoDB:
 - Inserting all of the items: ~1.7 seconds.
 - Searching for `GeIL` memory stick 