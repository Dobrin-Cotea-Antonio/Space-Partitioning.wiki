### Description:
In computational geometry, the bin is a data structure that allows efficient region queries. Each time a data point falls into a bin, the frequency of that bin is increased by one. For example, if there are some axis-aligned rectangles on a 2D plane, the structure can answer the question, "Given a query rectangle, what are the rectangles intersecting it?"

The data structure partitions a region of the 2D plane into uniform-sized bins. The bounding box of the bins encloses all candidate rectangles to be queried. All the bins are arranged in a 2D array. All the candidates are also represented as 2D arrays. The size of a candidate's array is the number of bins it intersects.

### Evaluation Proposal:
I will be creating AABB collision detection in C++ for a 2D custom framework using sfml as a base and I will be comparing the performance difference between using and not using space partitioning.

### Evaluation

### Conclusion
