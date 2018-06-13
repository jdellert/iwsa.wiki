This page describes the usage of all the executable programs in the `iwsa.eval` package.

AllDistancesForWordPairFile <CLDF file> <gold standard file>
------------------------------------------------------------
* takes the NorthEuraLex CLDF file and the pairwise cognacy gold standard file (cognacy-eval-pairs.tsv)
* prints out the gold standard with additional columns containing all the distances compared in the paper (NED, NWD, NWDSC, IWD, IWDSC)
* LexStat distances need to be added manually as an additional column
* this tool will NOT infer the necessary similarity matrices if they are missing

PrecisionRecallCurveOutput <all distances output file> <leftmost result column index>
-------------------------------------------------------------------------------------
* takes the output file of the previous program (pairwise cognacy gold standard with named distance columns)
* operates on all distances contained in columns after the index
* creates a new file named by each column, consisting of precision-and-recall pairs for the respective distances
* the precision-and-recall pairs can be used for visualizing the curves e.g. in R
* prints out a table detailing the average precision, the optimal F-score and the associated precision and recall values for each distance column