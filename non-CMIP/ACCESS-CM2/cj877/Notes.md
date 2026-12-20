# Experiment(s)
| Experiment | ~Size |
|------------|-------|
| cj877      | 24.0T  |   


## Data

- [ ] inplace

`/g/data/p73/archive/CMIP6/ACCESS-CM2/<Experiment>`  

## Archive(s)

- [x]  ** mdss @ NCI **

      `p73/archive/CMIP6/non-CMIP/ACCESS-CM2/<Experiment>`


- [x]  ** SCOUT-AM @ petrichor.csiro.au **

      `/datastore/projects/ACCESS/CMIParchive/CMIP6/non-CMIP/ACCESS-CM2/<Experiment>`

- [x]  ** temporary archive of raw data @ NCI **

      `/scratch/p66/gdata_p73_hold/archive-CMIP6/non-CMIP/ACCESS-CM2/<Experiment>`

Note the consistent part, the non-platform-dependent part of the path:

      `non-CMIP/ACCESS-CM2/<Experiment>`

## Comments

Undocumented - 

This experiment had the peculiarity that it would not tar-n-split cleanly. It was found that the corruption can be isolated to the restart/cpl/ directory. 
Furthermore, tar-ing without splitting was OK, which we have done in a2i.tar, o2i.tar, i2a.tar. 
Note that it was the o21 component that was tripping up the splitting part.

  
