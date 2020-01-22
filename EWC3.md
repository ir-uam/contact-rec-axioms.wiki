## Description

The `EWC3` program is used to generate Table 5. For each node in the network, this program ranks the users at two steps from them according to the number of neighbors they share. Then, it computes the area under the ROC curve (AUC) for the given ranking, and averages it over the whole set of users in the network.

For undirected networks, this method just generates the value which would go in Table 5. For directed ones, the selected users at two steps depend on the possible orientation selections. In Table 5, only the value for taking the undirected neighborhood of the target users <img src="https://latex.codecogs.com/gif.latex?u" /> 

<img src="https://latex.codecogs.com/gif.latex?\Gamma^q(u)=\Gamma_{und}(u)" />

and the incoming one for the candidate ones <img src="https://latex.codecogs.com/gif.latex?v" />  

<img src="https://latex.codecogs.com/gif.latex?\Gamma^d(v)=\Gamma_{in}(v)" />

was represented.

## Execution

The command to execute this program is the following:
```
java -jar contact-rec-axioms.jar ewc3 train test outputDirectory directed printRecs
```
where
* `train`: is the file containing the training graph.
* `test`: is the file containing the test edges.
* `outputDirectory` a directory where to store the recommendations and the comparison file.
* `directed`: `true` if the graph is directed, `false` otherwise.
* `printRecs`: `true` if we want to store the recommendations, `false` if we just want the comparison file.

## Outcome
After execution, if the `printRecs` option is set to `true`, the output directory will contain a subdirectory called `mcncurves` which will contain the all the recommendation rankings for each variant. The base folder will have a `ewc3.txt` file showing the AUC values for each one.