# Creating a new Directive or Construct

## Modify the following 3 files

## Core files:

Define directive/construct definition (akin to a keyword)
    
    /mcxx/src/tl/omp/core/tl-omp-constructs.def     

Define directive/construct handler (empty, invalid, etc)
    
    /mcxx/src/tl/omp/core/tl-omp-core.cpp

## Base file:

Pre- and Post- register directive/construct behavior, define clauses
    
    /mcxx/src/tl/omp/base/tl-omp-base.cpp

   