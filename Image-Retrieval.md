Load Testing of the service has been done by starting with 100 users and 100 requests. The number of users and requests have been in the following way. The logic for increasing requests for a specific user is to denote subsequent requests made by a user immediately after the previous one.
1.	100 users with 100 requests running 1 loop
2.	100 users with 500 requests running 5 loops
3.	100 users with 1000 requests running 10 loops
4.	100 users with 10000 requests running 100 loops
5.	500 users with 500 requests running 1 loop
6.	500 users with 1000 requests running 2 loops
7.	500 users with 10000 requests running 20 loops
8.	1000 users with 1000 requests running 1 loop
9.	1000 users with 10000 requests running 10 loops

The image retrieval service has been tested following the above approach. The following results were found.
1. 100 users with 100 requests running 1 loop - 100 users with 100 requests running 1 loop – The average was found to be 100 requests processed at 1404ms/sec. The throughput was 45.6/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_100_image/Graph.png?raw=true)
Sumary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_100_simage/Summary.png)

2. 100 users with 500 requests running 5 loops - The average was found to be 500 requests processed at 1847ms/sec. The throughput was 50.9/sec with all requests getting successfully processed. 
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_500_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_500_image/Summary.png)

3. 100 users with 1000 requests running 10 loops - The average was found to be 1000 requests processed at 1921ms/sec. The throughput was 50.5/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_1000_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_1000_image/Summary.png)

4. 100 users with 10000 requests running 100 loops - The average was found to be 10000 requests processed at 2013ms/sec. The throughput was 49.4/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_10000_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/100_10000_image/Summary.png)

5. 500 users with 500 requests running 1 loop - The average was found to be 500 requests processed at 7652ms/sec. The throughput was 39.5/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_500_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_500_image/Summary.png)

6. 500 users with 1000 requests running 2 loops - The average was found to be 1000 requests processed at 9070ms/sec. The throughput was 43.7/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_1000_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_1000_image/Summary.png)

7. 500 users with 10000 requests using 20 loops - The average was found to be 10000 requests processed at 10105ms/sec. The throughput was 48.6/sec with 9862 requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_10000_image/Summary.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/500_10000_image/Graph.png)

8. 1000 users with 1000 requests using 1 loop - The average was found to be 1000 requests processed at 14428ms/sec. The throughput was 40.8/sec with all requests getting successfully processed.
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/1000_1000_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/1000_1000_image/Summary.png)

9. 1000 users with 10000 requests using 10 loops - The average was found to be 10000 requests processed at 19793ms/sec. The throughput was 48.2/sec with 9589 requests processed correctly
Graph -
![Graph](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/1000_10000_image/Graph.png)
Summary -
![Summary](https://github.com/airavata-courses/Panorama/blob/dev/res/imgs/Milestone-4/image_get/1000_1000_image/Summary.png)


10. 10000 users with 10000 requests using 1 loop - We found that Jmeter couldn't handle  10000 requests with 1 user. The output used to stop at random requests each time.

Conclusion - The image retrieval services relatively take a bit more time per request than other services. This may be attributed to base64 format getting converted into its jpg format and then being displayed.

Architectural changes - The image service was converted from SQLite to MongoDB for quicker image retrieval.
