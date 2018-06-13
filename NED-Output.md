A very quick way to check whether IWSA is able to correctly interpret a CLDF file is to let it output the (normalized) edit distances for all word pairs in the database which are assigned to the same concept.

This is done by running `de.jdellert.iwsa.ConceptLevelEditDistanceOutput`: 
`/your/path/to/iwsa$ `java -cp bin de.jdellert.iwsa.ConceptLevelEditDistanceOutput /your/test/dir/northeuralex-cldf.csv`