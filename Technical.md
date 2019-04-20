# Filters

## Input text
Example input: "1pill two( times per   day!"
Three filters are applied to input text in the following sequence:
1. **Collapse whitespace**.
Removes "unnecessary" whitespace. Result: "1Pill two( times per day!"

2. **Polish words**.
Removes a set of characters from tails of words. Result: "1Pill two times per day"

3. **Separate numbers and characters in leading positions**.
Result: "1 Pill two times per day"

4. **Lowercase text**.
The text is then lowercased, i.e. end result is "1 pill two times per day"

## Translation
When translation, in addition to 1-4 above, numbers are converted to "#".