Completeness check 

* Sort all output generated 
* Diff command to check completeness 
  * RDiff to check how bytes are needed to transform A -> B (faster can deal with whole large file in one go)
  * Diff over chunks of sub smaller files and take an approximated IOU (Jaccard measure) as metric. 