# Assessment of Distributed MongoDB Using Researchers Publication Data




This report outlines the work and outcome of a project on implementing a scalable distributed MongoDB for storing publication data for a set of researchers.
 
Performance comparisons for searches on the data are conducted to establish efficiencies that may be gained through either modifying the search algorithms used or the data model applied.
 
Search algorithm comparisons include results obtained when using MongoDB’s map-reduce functionality. An implementation of MongoDB in a sharded environment is employed in the assessment, and a comparison is made with an approach where vertical scaling is used. Graphs plotting the outcomes will show what thresholds, if any,  would indicate the favorability of one approach over another under given resource constraints and varied data-set sizes.
 
An investigation will then be conducted to determine if variations to the data models used with the data will result in any observable gains or losses in search efficiencies.
 
The plan is to run all experiments in the FutureSystems environment and plans are to use the Python programming language and matplotlib libraries for visualizations of the outcomes.
