## Benchmarking/costs: finest granularity search (*dkt* = 0.1)

## Performance of individual operations

### Real data

- Single 2000 x 2000 tile
- `c4.xlarge`
- Multicore template matching

| Operation | Time (`c4.xlarge` + EFS) |
|:--------- | ---: |
| Full fit for one age step (multicore) | ~103 s |
| Comparison of two results | ~5 s |

| Test case | Platform | Time |
|:--------- | :------- | ---: |
Synthetic (100 x 100)    | CEES (Tool 3)                            | 36 s
"                        | AWS: scarp-reduce on 35 x `c4.xlarge`    | 22 s
Synthetic (500 x 500)    | CEES (Tool 3)                            | 515 s
"                        | AWS: scarp-reduce on 35 x `c4.xlarge`    | 13.38 s
Single tile (2000 x 2000)| CEES (Tool 3)                            | 7436 s
"                        | AWS: scarp-reduce on 35 x `c4.xlarge`    | 624 s (average: 257 s)
Carrizo (~500 x 4000)    | CEES (Tool 3)                            | 5269 s
"                        | AWS: scarp-reduce on 35 x `c4.xlarge`    | 

### Synthetic data

- Serial operations on my laptop
- Numexpr, etc optimized but nothing explicitly in parallel
- 1000 x 1000 test grid 

| Operation | Time (laptop) | Time (`c3.xlarge` + EFS) |
|:--------- | ---: | ---: |
| Single search step (optimized and serial) | 1.4 s | 0.58 +/- 0.01 s |
| Single search step (optimized and cached) | 1.2 s | 0.56/0.55 s  |
| Full serial fit for 1 age steps (181 fits) | 230 s | 40 s |
| In-memory full comparison (optimized) | ? s | |
| Filling cache for single chunk (templates and curvature) | ~120 s | 90-130 s |
| Matching templates for 1 age step (181 templates) (cached) | 225 s | 96 s |
| Reduce comparison for 2 age step (181 results) (cached) | 74 s | 0.38 s |

Best combination: use serial comparison as atomic task (fastest, little I/O), then compare results via Reduce

### Time/Cost estimate

Time: Assume 1500 x 1500 padded chunks. Single search step in ~120 s. Assume 35 steps and 35 instances.
120 s/step + 40 s comparison time =  120 s in (perfectly) parallel search + 40 s = ~160 s or 2 min 40 s/chunk
~3 min/chunk*3600 chunks = 10800 min or 180 hr wall time (7.5 d)

Cost: 35 instances*2 min = 1.17 hr compute time per chunk. ~4306 hr for all chunks. 

Full price, 4212 hr*$0.21/hr = $904.42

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

## Benchmark list

**Reference:** One 180 deg. search on 8MB data on `t2.xlarge` takes about 5 min,  on `c4.xlarge` about 4.3 min, with `numexpr` optimization about 3.8 min

**Parameters:** *dkt* = 0.1, *kt* max = 10^3.5, orientation -90/+90, *dang* = 1 deg

Test case             | Platform                                 | Time
:-------------------- | :--------------------------------------- | ---------:
Synthetic (200 x 200) | Laptop (using 1/4 2.5 GHz CPU, 4 GB RAM) | 
"                     | CEES (Tool 3)                            |  
"                     | AWS (5 x *t2.xlarge* instances)          | 
"                     | AWS                                      | 
Synthetic (400 x 400) | Laptop                                   |
"                     | CEES (Tool 3)                            |   
"                     | AWS                                      | 
"                     | AWS                                      | 
Carrizo (~500 x 4000) | Laptop                                   | 3.6 hrs 
"                     | CEES (Tool 3)                            |  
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




