## Description

The `Degree` program compares the nDCG values of different variants of algorithms with the average degree of the recommended users. In the case of directed graphs, it computes the in-degree, out-degree and the combined degree of the candidate users. This program can be used to generate Figure 3(b).

## Execution

The command to execute this program is the following:
```
java -jar contact-rec-axioms.jar degree train test algorithmsFile outputDirectory directed weighted recLength printRecs
```
where
* `train`: is the file containing the training graph.
* `test`: is the file containing the test edges.
* `algorithmsFile`: is the XML file containing the algorithms to compare (see [conf. files](https://github.com/ir-uam/contact-rec-axioms/wiki/Configuration-files)).
* `outputDirectory` a directory where to store the recommendations and the comparison file.
* `directed`: `true` if the graph is directed, `false` otherwise.
* `weighted`: `true` if the graph has weights, `false` otherwise. If `true`, both weighted and unweighted variants will be executed
* `recLength`: the maximum number of recommended people for each target user (in our experiments, 10)
* `printRecs`: `true` if we want to store the recommendations, `false` if we just want the comparison file.

## Outcome
After execution, if the `printRecs` option is set to `true`, the output directory will contain a subdirectory called `degreerecs` that will contain the recommendations. The base folder will contain a file, named `degrees.txt` containing the comparison.