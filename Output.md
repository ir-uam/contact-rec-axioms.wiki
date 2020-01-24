### EWC1, EWC2, NDC, CLNCS
For the EWC1, EWC2, NDC and CLNCS programs, the format of the output file is the same. Each row contains the following data:
```
Algorithm name \t % \t nDCG@k (Variant A) \t nDCG@k (Variant A) \t Increment
```
where
* `Algorithm name` indicates the name and parameters of the algorithm in the comparison.
* `%` is the number of algorithms with smaller or equal difference in nDCG than this variant (this variant included).
* `nDCG@k (X)` shows the nDCG value for the corresponding variant of the algorithm. For example, in EWC1, Variant A algorithms would use weights and Variant B algorithms would not.
* `Increment` shows the difference in nDCG@k between Variant A and Variant B

The different rows are sorted by increasing `Increment` value.

### EWC3
For the EWC program, the format of the output file is the following:
```
Target user orientation \t Candidate user orientation \t AUC
```

where
* `Target user orientation` indicates the neighborhood selection for the target users.
* `Candidate user orientation` indicates the neighborhood selection for the candidate users.
* `AUC` shows the AUC value for the corresponding variant of the most common neighbors algorithm. 

### Degree
For the EWC1, EWC2, NDC and CLNCS programs, the format of the output file is the same. Each row contains the following data:
```
Algorithm name \t nDCG@k\t (In-Degree@k \t Out-Degree@k) \t Degree@k
```
where
* `Algorithm name` indicates the name and parameters of the algorithm in the comparison.
* `nDCG@k` shows the nDCG value for the corresponding algorithm.
* `In-Degree@k` (only in directed graphs) shows the average in-degree of the recommended users.
* `Out-Degree@k` (only in directed graphs) shows the average out-degree of the recommended users.
* `Degree@k` shows the average degree of the recommended users.

### Validation
For the Validation program, each output file shows, on each line, the following data: 
```
Ranking \t Algorithm name \t nDCG@k
```
where
* `Ranking` Ranking position of the variant.
* `Algorithm name` Variant name.
* `nDCG@k` nDCG value for the variant at cutoff `k`

Different lines are sorted by increasing `nDCG@k`

### Recommendation files
The different programs generate recommendation files (if asked for). Those files contain the following elements on each line:
```
Target user \t Candidate user \t Score
```
where
where
* `Target user` Identifier of the target user.
* `Candidate user` Identifier of the recommended candidate user.
* `Score` The recommendation score

For each target user, recommended users are sorted by decreasing score.
