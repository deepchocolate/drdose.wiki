Welcome to the drdose wiki!

# Three steps
Three steps are necessary to go from dosage text to quantity: 1) text filtering, 2) training, and 3) prediction.

Note that in all command line arguments square brackets [] are used to indicate optional arguments. In all cases default read/write modes are standard in/out when optional input/output arguments are omitted.

Currently the only input/output data formats supported

## Filtering - `filter.py`
Filtering is done with filter.py. This reduces multiple whitespace to single, removes periods, question marks from word boundaries etc. As this may remove suddleties in the meaning, the filtered column should be placed in a new column. The line below demonstrates this usage.
`python3 filter.py -ic "input column name" -oc [output column name] [input file] [output file]`
If [output column name] is omitted, the input column will be overwritten.

## Training
When the text has been filtered, the user should append a column to the filtered table. Let's call this column "pattern". This column shall contain the instruction of how the corresponding text should be parsed according to the following syntax: "operator[argument] operator[argument] ..."
### Operators
<b>q</b>: <b>Q</b>uantity indicates that the word is either a digit or a word that is to be read as a number. If it is a numeric word, the argument to q should be the numerical representation of the word such as "five" should be coded as q5 ("5" can thus just be coded as q).

<b>f</b> <b>F</b>requency works the same as quantity and is the number of times a certain quantity should be consumed during a period of time.