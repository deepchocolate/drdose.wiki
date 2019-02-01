Welcome to the drdose wiki!

# Three steps
Three steps are necessary to go from dosage text to quantity: 1) text filtering, 2) training, and 3) prediction.

Note that in all command line arguments square brackets [] are used to indicate optional arguments. In all cases default read/write modes are standard in/out when optional input/output arguments are omitted.

Currently the only input/output data formats supported

## Filtering - `filter.py`
Filtering is done with filter.py. This reduces multiple whitespace to single, removes periods, question marks from word boundaries etc. As this may remove suddleties in the meaning, the filtered column should be placed in a new column. The line below demonstrates this usage.
`python3 filter.py -ic "input column name" -oc [output column name] [input file] [output file]`
If [output column name] is omitted, the input column will be overwritten.

## Training - `trainer.py`
When the text has been filtered, the user should append a column to the filtered table. Let's call this column "pattern". This column shall contain the instruction of how the corresponding text should be parsed according to the following syntax: "operator[argument] operator[argument] ..."
### Operators
<b>q</b>: <b>Q</b>uantity indicates that the word is either a digit or a word that is to be read as a number. If it is a numeric word, the argument to q should be the numerical representation of the word such as "five" should be coded as q5 ("5" can thus just be coded as q).

<b>f</b>: <b>F</b>requency works the same as quantity and is the number of times a certain quantity should be consumed during a period of time.

<b>o</b>: <b>O</b>bject can be used as an indicator of different types of instructions in text, such as the type of medication provided. The argument to this operator is any type of alphanumeric character.

### Model fitting
The fitting is started by the following command:

`python3 training.py -n [NU NL] -t [optimization file] -ttc [optimization text column] -tc "text column" -pc "pattern column" -o [output file] "training file"`

NU and NL are upper and lower limits for the optimization regarding the size of the hidden layer. The training data must be provided as a CSV file in this case. The fitting starts with all patterns and texts are being parsed, outputting erroneously specified patterns (this check will be possible to run separately in future versions). When the fitting is done, the model with the hidden layer that provided the highest accuracy is returned in JSON format.

## Translation - `translator.py`
Applying the fitted model to new data is the simplest step:

`python3 translator.py -i [input file] -ic [text column] -o [output data] model`

Model here is the output from the preceding step. The output data will contain have several columns appended:
- manual (depreceated)
- pattern: The pattern applied to the input text.
- error: 1 if translation failed, 0 otherwise.
- prob: The probability of the output pattern given the input text [0,1].
- object: The objects (operator o) retrieved from the input. These are separated by commas.