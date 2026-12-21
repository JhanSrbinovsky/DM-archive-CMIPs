# Experiment(s)
| Experiment      | ~Size |
|-----------------|-------|
|  lig127k        |       |   
|  esm-mh         |       |    
|  PI-slice       |       |  

## Data

- [ ] inplace

`/g/data/p73/archive/CMIP6/ACCESS-ESM1-5/<Experiment>?`  

## Archive(s)

- [x]  ** mdss @ NCI **

      `NA`


- [x]  ** SCOUT-AM @ petrichor.csiro.au **

      `/datastore/projects/ACCESS/archive/CMIP6/ACCESS-ESM1-5/PMIP/<Experiment>`

- [x]  ** temporary archive of raw data @ NCI **

      `/scratch/p66/gdata_p73_hold/archive-CMIP6/ACCESS-ESM1.5/PMIP/<Experiment>`

Note the consistent part, the non-platform-dependent part of the path:

      `ACCESS-ESM1-5/PMIP/<Experiment>`

## Comments

e.g. These were already archived on petrichor, under `ACCESS-ESM1.5/PMIP/<Experiment>`, however co-responding dir on gdata/p73 did not exist. 
Instead these were randomly in  
`/g/data/p73/archive/CMIP6/ACCESS-ESM1-5/<Experiment>?` 
PI-slice does not seem to have s coubterpart anywhere although netcdfs suggest that it is infacy PI-slice-HIE03 and PI-slice-HIE05 combined

