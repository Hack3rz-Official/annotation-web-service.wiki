## Performance Analysis
The processing speed and the throughput capacity of our service is of crucial importance in order to provide a useful and reliable service to our clients. We created a local analysis of our service's performance with benchmark files and averaged the results over multiple test runs. The hardware used for the performance analysis: MacBook Pro (2021), Apple M1 Pro chip, 16GB RAM.
The results can be seen in the table below:

| Language | File size | Avg (ms) | Median (ms) |
| -------- | --------- | -----------: | ----------: |
| Java | small | 62  | 52
| Java | medium | 100  | 96
| Java | large | 239  | 239
| Python | small | 94  | 91
| Python | medium | 188  | 182
| Python | large | 369  | 363
| Kotlin | small | 84  | 78
| Kotlin | medium | 164  | 161
| Kotlin | large | 427  | 428

We draw the following conclusions:
- Performance on small (25 loc) and medium (150 loc) files is satisfying and strictly below 200ms for all languages.
- Large files (500+ loc) do take longer with median times around 250-450ms. In general we observe a positive linear correlation between file size and response time.
- Java files are processed significantly faster compared to Python and Kotlin files.
- The overall performance or our service is satisfying with a median response time of 138ms on a mixed data set.

![Benchmark Performance](./aws_perf_mixed.png)

We furthermore tested how our application deals with multiple concurrent requests, as it is a realistic use case that multiple users want to highlight their code simultaneously. We performed our tests in the following way: We measured the time it takes to process a bundle of benchmark files from our demo frontend (100 small, resp. 50 large Java files). Each run was performed 10 times with an increasing limit of concurrent requests (ranging from 1 to 10). The results can be seen in the graphic below. Please note that limiting factors from the browsers need to be considered. Chrome, which was used for these tests, has a hard limit of 6 concurrent outgoing requests. Nevertheless the tests should provide an idea of the performance gains when sending multiple concurrent requests.

Regarding concurrency we draw the following conclusions:
- Our service can handle multiple simultaneous requests.
- The improvement effect diminished at around 6 concurrent requests (likely due to browser limitation).

![Concurrency Analysis](./aws_concurrency_analysis.png)
