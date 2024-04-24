![image](https://github.com/Dobrin-Cotea-Antonio/Space-Partitioning/assets/125279538/3986c6ca-2035-4e1d-a93e-5ac5fc29b5b9)
### Description:
In computational geometry, the bin is a data structure that allows efficient region queries. Each time a data point falls into a bin, the frequency of that bin is increased by one. For example, if there are some axis-aligned rectangles on a 2D plane, the structure can answer the question, "Given a query rectangle, what are the rectangles intersecting it?" In the example, A, B, C, D, E and F are existing rectangles, so the query with the rectangle Q should return C, D, E and F, if we define all rectangles as closed intervals.

The data structure partitions a region of the 2D plane into uniform-sized bins. The bounding box of the bins encloses all candidate rectangles to be queried. All the bins are arranged in a 2D array. All the candidates are also represented as 2D arrays. The size of a candidate's array is the number of bins it intersects.

### Evaluation Proposal:
I will be creating AABB collision detection in C++ for a 2D custom framework using sfml as a base and I will be comparing the performance difference between using and not using space partitioning.

### Hypothesis
In most cases, the bin space partitioning method will save a lot of performance, but there are some edge cases:
1. one region contains most of the colliders in the scene
2. when very few colliders are present

### Evaluation

### Conclusion
