## Description

The `NDC` program compares the nDCG values of different variants of algorithms with and without "term discrimination" (e.g. BM25 with and without the Roberson-Spärck-Jones formula), checking whether satisfying the NDC axiom improves the accuracy of the recommendations. This program can be used to generate Figure 2. If the graph has weights, the program will use both the weighted and unweighted variants.

## Execution

The command to execute this program is the following:
```
java -jar contact-rec-axioms.jar ndc train test algorithmsFile outputDirectory directed weighted recLength printRecs
```
where
* `train`: is the file containing the training graph.
* `test`: is the file containing the test edges.
* `algorithmsFile`: is the XML file containing the algorithms to compare (see [conf. files](https://github.com/ir-uam/contact-rec-axioms/wiki/Configuration-files)). Only algorithms which have variants without term discrimination will be executed. The methods which have those variants are:
    * `BM25`
    * `EBM25`
    * `QLJM`
    * `QLD`
    * `Pivoted normalization VSM`
* `outputDirectory` a directory where to store the recommendations and the comparison file.
* `directed`: `true` if the graph is directed, `false` otherwise.
* `weighted`: `true` if the graph has weights, `false` otherwise. If `true`, both weighted and unweighted variants will be executed
* `recLength`: the maximum number of recommended people for each target user (in our experiments, 10)
* `printRecs`: `true` if we want to store the recommendations, `false` if we just want the comparison file.

## Outcome
After execution, if the `printRecs` option is set to `true`, the output directory will contain two subdirectories: one called `td` which will contain the all the recommendations using term discrimination, and another called `notd` which will contain the recommenders without term discrimination. The base folder will then contain, for each algorithm, a file, named `ndc_algorithm.txt` (e.g. for BM25, the file shall be called `ndc_BM25.txt`).