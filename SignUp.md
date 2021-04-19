Load Testing of the service has been done by starting with 100 users and 100 requests. The number of users and requests have been in the following way.
1.	100 users with 100 requests running 1 loop
2.	100 users with 500 requests running 5 loops
3.	100 users with 1000 requests running 10 loops
4.	100 users with 10000 requests running 100 loops
5.	500 users with 500 requests running 1 loop
6.	500 users with 1000 requests running 2 loops
7.	500 users with 10000 requests running 20 loops
8.	1000 users with 1000 requests running 1 loop
9.	1000 users with 10000 requests running 10 loops
10.	10000 users with 10000 requests running 1 loop.


The signup service has been tested following the above approach. The following results were found.
1. 100 users with 100 requests running 1 loop - 100 users with 100 requests running 1 loop – The average was found to be 100 requests processed at 823ms/sec. The throughput was 60.3/sec with all requests getting successfully processed.
Graph -
[Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signup/100_100_signup/Graph.png?raw=true)





Testing for Signup service had the following results