## kBook organization
![](https://github.com/emitc2h/kBook/blob/master/doc/kbook_organization.png)
kBook is organized like a directory tree, although in many ways it is more rigid. The leaves of the tree are individual **submissions**, which are contained in **jobs**. Jobs can feed into each other, as the output of one job can be used as the input of another. **Chains** can contain several jobs, the previous feeding the next. Finally, the top level is the **book**, which is simply a list of different chains.

### Submission
A submission corresponds to a single command launching a grid job using the panda tools. It is designed to launch on one input dataset living on the grid, and generate one output dataset living on the grid as well.

### Job
A job is a group of submissions sharing the same execution code and grid options. The submissions in the same job differ only in input dataset. Jobs can be of different types: the process of launching a job on the grid will differ significantly depending on the nature of the code you want to run. kBook currently supports python scripts (prun jobs), transforms (Reco_tf) and EventLoop. Additional job types may be defined in the future. You can create new versions of individual jobs.

### Chain
A chain is a sequence of jobs where the next one depends on the previous to feed it input datasets. If an earlier job has to be modified, chains allow the complete automation of the reprocessing of all jobs downstream. A job cannot exist outside of a chain. Jobs that are not chained simply exist on their own in a chain. You can create new versions of an entire chain, if the reprocessing needs to be done from the beginning. If you create a new version of a job inside the chain, new versions of all jobs downstream will also be created.

### Book
The book contains all the chains you've ever created. 

## Create a new chain