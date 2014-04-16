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

## Current Phylo development roadmap

* Extensible type that will be compatible with most data structures and any the user could define and annotate a phylogeny or network with. 
  * This will allow easy extension of the types of next gen and metadata the phylogeny can hold in Phylo. It will be useful for evolutionary analysis of such data such as modelling where the co-linearity due to common descent is taken account of. It will also allow this type to act as a tree, a network, and coalescence structure and so on and remain an adaptive central type to doing phylogenetic and population genetics work like this. 
* A set of apply like functions that will form part of a toolkit for easily manipulating phylogenetic and building up phylogenetic pipelines and work-flows.
  * These functions should be able to apply functions to the nodes and tips of a tree, much like the apply functions in R run a function on elements of a list or data frame. However here you could apply over, a clade of nodes, or a path of nodes from a tip back to the root and so on.
* Support for PhyloXML and for Nexus - standard and non-standard.