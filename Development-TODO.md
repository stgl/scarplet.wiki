## September TODO
- Mount EFS volume with data, intermediate results dir
- Benchmark current implementation on large-mem. instances
- **Evaluate: Divide data into standard chunks (padded), cache curvature, cache template FFT**
- **Evaluate: Re-implement with dask, dask.distributed**
- **Evaluate: JIT key functions**
- ~~Evaluate: use lockfile for pixel-by-pixel comparison...~~ :( multiple access slows down 
- Write convenience functions to crate profile plots
- Migrate to Spot instances? (with Block?)

## Current implementation dev. tasks
- Test and time multiple instances with task-specific queues
  - Try `c4.8xlarge` instances...
- Get worker autoscaling working
  - Pause before sending out job (don't overload queue with lots of tasks...)
  - Try a different queue backend?
  - Last chance option: pixel-by-pixel comparison using a binary best SNR file and a lockfile stored in S3 bucket
- Processing time estimate
  - ~~`c4.xlarge`~~
  - `c4.8xlarge`
- AWS testing
- ~~Test with Carrizo data~~
- ~~Test AWS "search and gather" chord~~ Doesn't work: don't send data in backend messages...
- ~~Write gather and compare task~~
