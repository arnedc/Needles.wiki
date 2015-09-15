# Usage

Needles only needs an input file to start. A default input file is provided: `defaultinput.txt`, more information on the arguments in the input-file can be found on the wiki.

## Example
To test Needles with a default example, the following command should be entered in the `example` directory:
`mpirun -np 4 ../build/Needles GxE_20penv_QTL_input.txt`.

At least 2 MPI processes should be initialised, because all sparse operations are performed by a single MPI process, while the other MPI processes are used to handle the dense operations.
This test-case is one of the many test cases as described in the research article `Needles: towards large-scale genomic prediction with marker-by-environment interaction` and it analyses 800 observations, genotyped with 1575 QTL markers and evaluated at 10 different environments. The simulated QTL effects are in the file `QTL_summary_20penv_10env.txt` and the different ocntirbutions to the final phenotypic values are in the file `Observations_summary_lowvar_20penv_10env.txt`. When Needles is working correctly, the output should be exactly the same as in the files starting with `correct_`. An example of the output that is produced by Needles is in the file `Needles_out_4procs.txt`.

# Output

Needles creates 3 output-files with the estimates/predictors for the different effects.
* `estimates_fixed_effects.txt`: Lists the estimates for the fixed effects. Usually these are the fixed environmental effects, but users are free to choose the included fixed effects.
* `estimates_random_genetic_effects.txt`: Lists the predictions for the random genetic effects. These are the predictions for the global genetic effects, independent of the environment.
* `estimates_random_sparse_effects.txt`: Lists the predictions for the random marker-by-environment interaction effects. 

Both random effects can be chosen by the user to model something else than genetic effects and their environmental interaction, but up until now one of the random effects should result in a sparse part of the coefficient matrix and the other shoudl result in a dense part. Also, both random effects can have a different variance, but the variandce is homoscedastic for each of the random effects, meaning that the variance of each random effect so modeled as a constant diagonal matrix. 

Next to the result files, two files are given as output that monitor memory usage in the root node, which performs all the operations on the sparse part of the system (`root_output.txt`), and in the other nodes, performing all operations on the dense part of the system (`cluster_output.txt`).

# Input file

In the input file some mandatory parameters need to be provided and there are also some optional parameters which can be given a value other than the default value. Every line starting with a '/' is ignored and can be used for comments. Parameter names start with a '#' and are case-sensitive. The values for the parameters must be given on the line just underneath the parameter name. Parameters may be provided in any order.

## Mandatory parameters

* Observations: 

The number of phenotypic and genotypic records that will be included in the genomic prediction setting.

* SNPs: 

The number of SNPs for which the individuals are genotyped. 

* FixedEffects

The number of fixed effects that are to be included in the analysis.

* RandomEffects

The number of random (non-SNP) effects, included in the analysis. Usually these are the marker-by-environment interaction effects.

* FileFixedEffects: 

Filename of the file containing the incidence matrix of the fixed effects. This file should be in CSR (compressed sparse row) format, which is detailed further on. 

* FileRandomEffects: 

Filename of the file containing the incidence matrix of the random (non-SNP) effects. This file should be in CSR (compressed sparse row) format, which is detailed further on. 

* SNPDataFile: 

Filename of the file containing the incidence matrix of the marker effects. This file should be a binary file, where elements are stored as 64 bit floating numbers. 

* PhenoDataFile: 

Filename of the file containing the phenotypic values. This file should be a binary file, where elements are stored as 64 bit floating numbers. 


## Optional (default values between brackets)

* KeepCopyOfCMatrix (0): 

When sufficient working memory is available, one can store a copy of the dense part of the coefficient matrix during the entire computation by defining any other value than 0 for this parameter. This option reduces execution time since the coefficient matrix no longer is set up at the beginning of every iteration. 

* BlockSize (64): 

Defines the size of the matrix blocks in which the dense part of the coefficient matrix is split up and distributed across all processes. This can have an impact on the computational efficiency of Needles. 

* Gamma (0.01): 

Start value of the ratio of the variance for the marker effects compared to the variance of the residuals. This value might be adjusted when convergence is not reached within the maximum number of iterations.

* Phi (0.01): 

Start value of the ratio of the variance for the random non-marker effects compared to the variance of the residuals. This value might be adjusted when convergence is not reached within the maximum number of iterations.

* Epsilon (0.01): 

Convergence criterion. Convergence is reached when the relative change of the variance ratios and the log likelihood function is less than epsilon.

* MaximumIterations (20): 

Defines the maximal number of iterations to reach convergence. When convergence is not reached, it is recommended to change the values of Lambda and Epsilon before changing the maximum number of iterations.

# Data files

The data files for the dense effects should be in binary format where elements are stored as 64 bit floating-points. For the sparse effects, the CSR (Compressed Sparse Row) format is used, which comes down to a normal text file with the following elements in respective order (line per line):
* Number of rows of the matrix (NROWS)
* Number of columns of the matrix (NCOLS)
* Number of nonzeroes of the matrix (NNZ)
* NROWS elements of the row pointer, which has as elements the starting position of the different rows in the arrays of the values and their column indices.
* NNZ elements of the array of column indices, which contains the column indices for the values at the corresponding position in the array of the nonzero values.
* NNZ elements of the array of nonzero values, which contains the values of the nonzero elements in the matrix, going through the matrix row-wise. So first are listed the nonzero elements in row 1, than those in row 2, etc.

More information on the CSR format can be found in http://netlib.org/linalg/html_templates/node91.html#SECTION00931100000000000000