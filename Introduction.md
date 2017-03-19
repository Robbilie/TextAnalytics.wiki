# What is this?
In this repository you will find a project given to the students of the course "Text Analysis Tools" at University Duisburg Essen.
The students were tasked to pick themselves a NLP related topic based around the semeval tasks and try to solve a problem.

I chose a topic which repeatedly came up as a semeval tasks, text similarity.
While the original source still resides in the project (`de.unidue.langtech.teaching.pp.example`) you can find my additions in the package `de.unidue.langtech.teaching.pp.schuh` aswell as a custom type in the types directory and tests in the same package under the tests directory.

# Initial thoughts
Because Java is not the language I primarily use I initially started out with a small node.js application to retrieve results in a quicker fashion. This allowed me to try out several algorithms in only a handful of lines of code. For the results I used my own calculation though which as suggested by the professor was not the best approach but instead I should use something like f-measure.

Another problem I was facing was the fact that DKPro pipelines, as far as I understood, were mostly used for analyzing a single input rather than what I wanted to do, comparing two sentences. After some thoughts I decided to shove the data into a custom written UIMA type on which I would work on in my pipeline stages. This type also held some form of output field since most of my pipelines stages were supposed to do the same, but in a different manner, compare the two sentences and return a similarity float. After some fights with maven and some people that apparently dont know how to be consistent about their package names I started to write different comparators.