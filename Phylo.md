Phylo began as Phylogenetics.jl, which has since become merged with Bio.jl and the original ward9250/Phylogenetics.jl repository is no longer actively developed as development effort moves to BioJulia/Bio.jl.

## Current Useable Features
* Types for Phylogenies
  * Abstract type "Phylogeny".
  * Type for Cladograms (trees without branch lengths) "Clado".
  * Type for phylogenetic trees with branch lengths "Phylo".
  * Type for reduced representation of trees as an array of indicies "ReducedTopology".
* Methods for reading in data from Newick format tree files.
  * Interprets information present in the newick tree and makes a Phylo or Clado type respectively. 
* Methods for writing out Phylo and Clado types as Newick format trees to file.
* Methods for manipulating Trees.
  * Find the root of the tree.
  * Display the children of every tree node.
* A macro to quickly make a Phylo or Clado object from a string. Useful for example if you copy a newick string from a paper/document and want to quickly make it one of the two Phylogeny types in Julia.

`tree = tr"(A,B,(C,D));"`

 