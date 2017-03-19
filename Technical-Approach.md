# What software is being used here?
The project at its core is based on DKPro and Apache UIMA. The data is processed in a pipeline with several stages. For my text comparators I chose to use external packages which provided different algorithms.

# Structure of the pipeline
The initial stage of the pipeline is a reader which reads two different files, one containing the two sentences to be compared seperated by a tab, the other one containing the gold similarity score. To seperate the reader from the splitting I chose to set the document text to `<index>\t<score>\t<sentence1>\t<sentence2>`.

In the next stage I would then split on tabs, parse index and score and set those on the GoldSentences type for that document. I would do the same with the two sentences after lowercasing everything and stripping non-alphanumeric characters (excluding spaces…).

What follows are several stages of the same type, a comparator stage which takes a comparator class as argument and a name under which you can find the result in the output filed of the GoldSentences type.

The last stage provides some form of output, it calculates the f-measure using the FMeasureCalculator class and outputs it for each result set. The similarity of the two sentences is split into three categories, negative, neutral, positive, all three having an equally sized range in 0 to 5.

# Baseline
The Half Comparator, which simply returns 50% similarity yielded a f-measure of about 40% which will be used as a baseline to compare against. The value the comparators return is between 0 and 1, to get a percentage value you therefore have to multiply the value by 100.

# Output
The output, which can be found in the console, is a list of the names of the comparator stages you set followed by the f-measure, a value between 0f and 1f. Currently there are several stages included, although they all don't perform all that well compared to the baseline.