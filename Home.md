Welcome to the drdose wiki!

# Three steps
Three steps are necessary to go from dosage text to quantity: 1) text filtering, 2) training, and 3) prediction.
Note that in all command line arguments square brackets [] are used to indicate optional arguments. In all cases default read/write modes are standard in/out when optional input/output arguments are omitted.

## Filtering
Filtering is done with filter.py. This reduces multiple whitespace to single, removes periods, question marks from word boundaries etc. As this may remove suddleties in the meaning, the filtered column should be placed in a new column. The line below demonstrates this usage.
`python3 filter.py -ic "input column name" -oc [output column name] [input file] [output file]`
If [output column name] is omitted, the input column will be overwritten.