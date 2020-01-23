## Description

The `Validation` program ranks different variants of an algorithm, in order to select the best approach for the experiments. If the graph has weights, the program will use both the weighted and unweighted variants.

## Execution

The command to execute this program is the following:
```
java -jar contact-rec-axioms.jar validation train validation algorithmsFile outputDirectory directed weighted recLength printRecs
```
where
* `train`: is the file containing the training graph.
* `validation`: is the file containing the test edges.
* `algorithmsFile`: is the XML file containing the algorithms to compare (see [conf. files](https://github.com/ir-uam/contact-rec-axioms/wiki/Configuration-files)).
* `outputDirectory` a directory where to store the recommendations and the comparison files.
* `directed`: `true` if the graph is directed, `false` otherwise.
* `weighted`: `true` if the graph has weights, `false` otherwise. If `true`, both weighted and unweighted variants will be executed
* `recLength`: the maximum number of recommended people for each target user (in our experiments, 10)
* `printRecs`: `true` if we want to store the recommendations, `false` if we just want the comparison file.

## Outcome
After execution, if the `printRecs` option is set to `true`, the output directory will contain a subdirectory for each different algorithm.The base folder will then contain, for each algorithm, a file, named `validation_algorithm.txt` (e.g. for BM25, the file shall be called `ndc_BM25.txt`), ranking the different variants of the same algorithm.

**Note:** Here, by variant, we refer to a different parameter configuration.