## Estimated costs: finest granularity search (*dkt* = 0.1)
### No optimization

|      |      |
| :--- | ---: |
| Time to complete test case (8 MB)                 | 0.52 hr |
| Approx. processing rate                           | 0.015 GB/hr |
| Total data (no clipping)                          | 172.5 GB |
| Approx. processing time                           | 11481 hr |
| Price per hour compute time (`t2.xlarge`)         | $0.188/hr |
| Estimated total cost                              | $2158.54 |

### Using optimized ATLAS + numexpr

### Serial (laptop)
(8/1024 GB) / 3.6 hr = 0.002 GB/hr

172.5 GB / 0.002 GB/hr = 79488 hr or 9 yr

## Performance of individual operations

Serial operations on my laptop
Numexpr, etc optimized but nothing explicitly in parallel

1000 x 1000 test grid 

| Operation | Time (laptop) | Time (`c4.large`) |
|:--------- | ---: | ---: |
| Single search step (optimized and serial) | 1.4 s | |
| Single search step (optimized and cached) | 1.2 s | |
| Full serial fit for 2 ages steps (362 fits) | 460 s | |
| In-memory full comparison (optimized) | ? s | |
| Filling cache for single chunk (templates and curvature) | ~120 s | |
| Matching templates (362 templates) (cached) | 455 s | |
| Tree reduce comparison (362 results) (cached) | 147 s | |

## Benchmark list

**Reference:** One 180 deg. search on 8MB data on `t2.xlarge` takes about 5 min,  on `c4.xlarge` about 4.3 min, with `numexpr` optimization about 3.8 min

**Parameters:** *dkt* = 0.1, *kt* max = 10^3.5, orientation -90/+90

Test case             | Platform                                 | Time
:-------------------- | :--------------------------------------- | ---------:
Synthetic (200 x 200) | Laptop (using 1/4 2.5 GHz CPU, 4 GB RAM) |  
"                     | AWS (5 x *t2.xlarge* instances)          | 
"                     | AWS                                      | 
Synthetic (400 x 400) | Laptop                                   |  
"                     | AWS                                      | 
"                     | AWS                                      | 
Carrizo (~500 x 4000) | Laptop                                   | 3.6 hrs 
"                     | AWS: Fit on instances, compare on laptop | ~1 hr (62 min) 
"                     | AWS: Fit and compare on instances        | ~0.52 hr (31 min) 
"                     | AWS: Single-search step granularity      | > 13 hrs

**Parameters:** *dkt* = 0.25, *kt* max = 10^3.5, orientation -90/+90

Test case             | Platform                                 | Time
:-------------------- | :--------------------------------------- | ---------:
Synthetic (200 x 200) | Laptop (using 1/4 2.5 GHz CPU, 4 GB RAM) |  
"                     | AWS                                      | 
"                     | AWS                                      | 
Synthetic (400 x 400) | Laptop                                   |  
"                     | AWS                                      | 
"                     | AWS                                      | 
Carrizo (~500 x 4000) | Laptop                                   | 1.4 hrs (85 min)
"                     | AWS Fit on instances, compare on laptop  | 20 min
"                     | AWS                                      | 



