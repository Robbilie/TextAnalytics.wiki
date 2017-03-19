### Note:
Most complex comparators use external libraries ([Simmetrics](https://github.com/Simmetrics/simmetrics/) is an awesome library) so the focus of this project lies within the implementation of the whole system based on DKPro so if you are interested in how the comparing mechanisms work, feel free to read up on those in the java docs of said library or search for the respective names to find reference implementations. A comparator returns a value between 0f and 5f.

### Min
Simply returns 0f as the similarity.  
Result: 0%

### Max
Simply returns 5f as the similarity.  
Result: 0%

### Half
Simply returns 2.5f as the similarity.  
Result: ~40%

### Random
Generates a random number between 0f and 5f and returns it.  
Result: ~32%

### Exact Match
Checks if the two sentences are equal, if so, return 5f, if not, return 0f.  
Result: 0%

### Sub String
If one sentence is a substring of the other, return 5f, otherwise 0f.  
Result: 0%

### Word Count
If the word count of the two sentences is equal, return 5f, otherwise 0f.  
Result: 0%

### Levenshtein / Cosine / Euclidean / …
Implementation by simmetrics multiplied by 5 to scale with the 0-5 scheme.  
Result Levenshtein: ~10%  
Result Cosine: ~22%  
Result Euclidean: ~22%