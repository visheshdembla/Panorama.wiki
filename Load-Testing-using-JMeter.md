## Performance testing of Panorama Application

We will be analyzing the maximum operating capacity of Panorama application by determining whether the current infrastructure is sufficient to run the application, in order to ensure sustainability of the panorama application with respect to peak user load. The goal is to understand the number of concurrent users that our application can support, and desired scalability to allow more users to access it.

Performance testing Parameters:
1. Response times vs Traffic load.
2. Response times with respect to incremental capacity.

[Panorama Application ](http://149.165.156.181:30800/)

Analysis of Response times vs Incremental Capacity

Pod count: 1

Number of concurrent users: 1000

![PodCount1ConcurrentUsers1000](https://user-images.githubusercontent.com/77846296/114740822-33df9a00-9d18-11eb-8794-47edb20cb309.png)

Pod count: 2

Number of concurrent users: 1000

![PodCount2ConcurrentUsers1000](https://user-images.githubusercontent.com/77846296/114741009-5d98c100-9d18-11eb-94a2-0962e147d087.png)

Pod count: 3

Number of concurrent users: 1000

![PodCount3ConcurrentUsers1000](https://user-images.githubusercontent.com/77846296/114741159-7dc88000-9d18-11eb-9491-f97355c25d80.png)

Pod count: 4

Number of concurrent users: 1000

![PodCount4ConcuurentUsers1000](https://user-images.githubusercontent.com/77846296/114742389-b2890700-9d19-11eb-921e-6fe9b04778c3.png)