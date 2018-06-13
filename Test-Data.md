While IWSA is designed to support any wordlist data which is distributed in a [CLDF](http://cldf.clld.org/) (Cross-Linguistic Data Format) file, it has so far only been tested on the [NorthEuraLex](http://northeuralex.org) database. To get IWSA set up for testing on this data, all you have to create a new directory, and store the NorthEuraLex 0.9 [dumpfile](http://northeuralex.org/static/downloads/northeuralex-cldf.csv) in it:

`$ wget http://northeuralex.org/static/downloads/northeuralex-cldf.csv`

If you are only interested in a subset of the NorthEuraLex data (e.g. only the Germanic languages or only verbs), it is recommended to extract the relevant part in a preprocessing step using e.g. standard Unix tools. For instance, extracting only the English and German data from the NorthEuraLex dumpfile would work like this:

`$ head -n 1 northeuralex-cldf.csv > northeuralex-deu-eng.tsv`  
`$ grep -P "^eng|^deu" northeuralex-cldf.csv >> northeuralex-deu-eng.tsv`

If you are testing IWSA on a different CLDF file, and are running into problems, inform me and I will be glad to improve the interface code accordingly.