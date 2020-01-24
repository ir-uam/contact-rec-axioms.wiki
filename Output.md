For the EWC1, EWC2, NDC and CLNCS programs, the format of the output file is the same. Each row contains the following data:
```
Algorithm name \t % \t nDCG@k (Variant A) \t nDCG@k (Variant A) \t Increment
```
where
* `Algorithm name` indicates the name and parameters of the algorithm in the comparison.
* `%` is the number of algorithms with smaller or equal difference in nDCG than this variant (this variant included).
* `nDCG@k (X)` shows the nDCG value for the corresponding variant of the algorithm. For example, in EWC1, Variant A algorithms would use weights and Variant B algorithms would not.
* `Increment` shows the difference in nDCG@k between Variant A and Variant B