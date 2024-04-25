![image](https://github.com/Dobrin-Cotea-Antonio/Space-Partitioning/assets/125279538/3986c6ca-2035-4e1d-a93e-5ac5fc29b5b9)
### Description:
In computational geometry, the bin is a data structure that allows efficient region queries. Each time a data point falls into a bin, the frequency of that bin is increased by one. For example, if there are some axis-aligned rectangles on a 2D plane, the structure can answer the question, "Given a query rectangle, what are the rectangles intersecting it?" In the example, A, B, C, D, E and F are existing rectangles, so the query with the rectangle Q should return C, D, E and F, if we define all rectangles as closed intervals.

The data structure partitions a region of the 2D plane into uniform-sized bins. The bounding box of the bins encloses all candidate rectangles to be queried. All the bins are arranged in a 2D array. All the candidates are also represented as 2D arrays. The size of a candidate's array is the number of bins it intersects.[1]

Bin partitioning is faster to update when objects change their position. Memory usage is constant. Since adding new objects doesn’t require creating new partitions, the memory used by the spatial partition can often be fixed ahead of time. When an object moves, the data structure needs to be updated to find the object in its new location. With a hierarchical spatial partition, this can mean adjusting several layers of the hierarchy.[2]

### Evaluation Proposal:
I will be creating AABB collision detection in C++ for a 2D custom framework using sfml as a base and I will be comparing the performance difference between using and not using space partitioning.

### Conducting the test
To make the tests easier to conduct, I decided on having a single object that moves. I will also not use any sprites to render the objects the colliders are attached to, so I can save some performance (the performance more than doubles when I am not rendering them).

### Hypothesis
In most cases, the bin space partitioning method will save a lot of performance, but there are some edge cases:
1. one region contains most of the colliders in the scene
2. when very few colliders are present - which becomes irrelevant since the framerate will be incredibly high anyway

### Evaluation
![image](https://github.com/Dobrin-Cotea-Antonio/Space-Partitioning/assets/125279538/c93bed63-189f-4e0c-97c6-fdcef4b9272d)
In the first set of tests, I split the scene into 16 (4 by 4) bins, in which I evenly split all the colliders.

From the results, we can see that space partitioning increases performance by roughly 50% in all test cases. Despite my hypothesis, I will not be testing with a very low number of colliders because the framerate will be so high that it will be impossible to get proper results from it.

![image](https://github.com/Dobrin-Cotea-Antonio/Space-Partitioning/assets/125279538/aa5c4178-86c9-4885-a843-0f751e83e870)
In this set of tests, I split the scene into 100 (10 by 10) bins, in which I evenly split all the colliders.
From the results, we can see that space partitioning increased performance by at least 70% in all test cases.
Despite the framerate being a lot higher in the second test, a noticeable difference was that the compile time difference was huge. Since all colliders need to be placed into a bin when they are created, by checking the collider against all bins, the compile time difference was more than 5 seconds in the 6401 collider case.

Although the results were very good, I have to say that they are slightly biased. The Bin Space Partitioning algorithm was tested under ideal circumstances by evenly spreading all the colliders. Thus, each bin had the same number of colliders in it. If all colliders where to be placed in the same bin the algorithm would perform worse than the brute force method because of its overhead.

### Sources
[1] Wikipedia contributors. (2022, March 11). Bin (computational geometry) . Wikipedia. https://en.wikipedia.org/wiki/Bin_(computational_geometry)

[2] Spatial partition · Optimization patterns · Game programming patterns . (nd). https://gameprogrammingpatterns.com/spatial-partition.html