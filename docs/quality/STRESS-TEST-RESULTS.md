# Stress Test Results

Inkwell's staging deployment returned no errors up to 300 concurrent virtual
users, but its P95 latency rose above 500 ms between about 75 and 100 virtual
users and throughput levelled off at roughly 70–90 requests per second. The free
Render instance's limited CPU is the likely bottleneck.
