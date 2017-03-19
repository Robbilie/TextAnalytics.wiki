## … run the project
1. Clone the repo.
2. Install the missing maven dependencies.
3. Run `de.unidue.langtech.teaching.pp.schuh.pipeline.SimilarityPipeline`

## … extend the project
To add more comparators, simply create a class extending the `de.unidue.langtech.teaching.pp.schuh.comparator.AbstractSentenceComparator` class, implement the required compare method and add it to the pipeline just like the other comparators. Remember that the compare function returns a value between 0f and 5f.

## … use a different data set 
The reader, the first stage of the pipeline, takes two file paths as arguments. One of these two is optional, the PARAM_SCORE_INPUT_FILE, you should only omit it if your PARAM_SENTENCE_INPUT_FILE does not have the format `<sentence1>\t<sentence2>` but `<score>\t<sentence1>\t<sentence2>`.