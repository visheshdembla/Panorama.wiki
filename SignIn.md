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


The signin service has been tested following the above approach. The following results were found.
1. 100 users with 100 requests running 1 loop - 100 users with 100 requests running 1 loop – The average was found to be 100 requests processed at 74ms/sec. The throughput was 99.8/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_100_signin/Graph.png?raw=true)
Sumary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_100_signin/Summary.png)

2. 100 users with 500 requests running 5 loops - The average was found to be 500 requests processed at 735ms/sec. The throughput was 102.2/sec with all requests getting successfully processed. 
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_500_signin/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_500_signin/Summary.png)

3. 100 users with 1000 requests running 10 loops - The average was found to be 1000 requests processed at 870ms/sec. The throughput was 102.1/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_1000_signin/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_1000_signin/Summary.png)

4. 100 users with 10000 requests running 100 loops - The average was found to be 10000 requests processed at 977ms/sec. The throughput was 99.3/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_10000_signin/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/100_10000_signin/Summary.png)

5. 500 users with 500 requests running 1 loop - The average was found to be 500 requests processed at 2094ms/sec. The throughput was 109.8/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_500_signin/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_500_signin/Summary.png)

6. 500 users with 1000 requests running 2 loops - The average was found to be 1000 requests processed at 3508ms/sec. The throughput was 102.2/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_1000_signin/graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_1000_signin/summary.png)

7. 500 users with 10000 requests using 20 loops - The average was found to be 10000 requests processed at 4802ms/sec. The throughput was 100.7/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_10000_signin/Summary.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/500_10000_signin/Graph.png)

8. 1000 users with 1000 requests using 1 loop - The average was found to be 1000 requests processed at 4620ms/sec. The throughput was 104.3/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/1000_1000_signin/graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/1000_1000_signin/summary.png)

9. 1000 users with 10000 requests using 10 loops - The average was found to be 10000 requests processed at 9276ms/sec. The throughput was 101.2/sec with all requests being processed correctly.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/1000_10000_signin/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/1000_10000_signin/Summary.png)


10. 10000 users with 10000 requests using 1 loop - The average was found to be 10000 requests processed at 3374ms/sec. The throughput was 306.7/sec with all requests being processed correctly.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/10000_10000_signin/Screen%20Shot%202021-04-17%20at%202.17.26%20PM.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/signin/10000_10000_signin/Screen%20Shot%202021-04-17%20at%202.17.34%20PM.png)
