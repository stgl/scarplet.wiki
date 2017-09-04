## September TODO
### Benchmarking
- Benchmark current implementation on large-mem. instances
- ~~Benchmark serial steps (again), benchmark tree comparison~~
- ~~Mount EFS volume with data, intermediate results dir~~
- ~~**Evaluate: cache curvature, cache template FFT**~~
  - Caching *everything* slows stuff down... but curv and template may be cached
- ~~Evaluate: use lockfile for pixel-by-pixel comparison...~~ **A : :( multiple access slows down**

### Design changes
- Implement single-step comparison GridWorker class
- Implement Reducer class
- ~~Implement TreeReduce class~~ Implemented a linear reducer instead
  - Evaluate: duh, reducing by pairs makes |params| - 1 comparisons
  - Should this be done for all age fits? (~35 params) **A: Takes about 40 s for a full 32-param reduction on large grid**
  - Or all *templates*? (35*180 params) **A: I/O heavy, seems to slow things down**

### I/O changes
- Divide data into standard chunks (padded)
- Cache templates 

### Library/functional changes
- **Evaluate: Re-implement with dask, dask.distributed**
- **Evaluate: JIT key functions**
- Write convenience functions to create profile plots

### AWS changes
- Migrate to Spot instances? (with Block?)

## Current implementation dev. tasks
- Test and time multiple instances with task-specific queues
  - Try `c4.8xlarge` instances...
- Get worker autoscaling working
  - Pause before sending out job (don't overload queue with lots of tasks...)
  - Try a different queue backend?
  - ~~Last chance option: pixel-by-pixel comparison using a binary best SNR file and a lockfile stored in S3 bucket~~ this sucks, I/O bound with `memmap`
- Processing time estimate
  - ~~`c4.xlarge`~~
  - `c4.8xlarge`
- AWS testing
- ~~Test with Carrizo data~~
- ~~Test AWS "search and gather" chord~~ Doesn't work: don't send data in backend messages...
- ~~Write gather and compare task~~
