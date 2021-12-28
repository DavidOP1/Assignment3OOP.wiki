Since python is known to be slower then java , we have gathered the results of running 3 algorithms that we both implemented in java and python.]

Time Results:(Everything tested in Junit5)

Loading from json Java results:
--
1000 nodes 9000 edges: 125 ms

10000 nodes 90000 edges: 410 ms

100000 nodes 900000 edges: 4 sec 954 ms

1000000 nodes 9000000 edges: 16 sec 346 ms

Checking if a graph is connected:

1000 nodes 9000 edges: 157 ms

10000 nodes 90000 edges: 517 ms

100000 nodes 900000 edges: 6 sec 551 ms

1000000 nodes 9000000 edges: 18 sec 432 ms false result

Checking center of graph:

1000 nodes 9000 edges: 1 sec 748 ms

10000 nodes 90000 edges: 3 minutes 37 sec

100000 nodes 900000 edges: timeout

1000000 nodes 9000000 edges: timeout

Loading from json Python results:
--
1000 nodes 9000 edges: 125 ms

10000 nodes 90000 edges: 410 ms

100000 nodes 900000 edges: 4 sec 954 ms

1000000 nodes 9000000 edges: 16 sec 346 ms

Checking if a graph is connected:

1000 nodes 9000 edges: 157 ms

10000 nodes 90000 edges: 517 ms

100000 nodes 900000 edges: 6 sec 551 ms

1000000 nodes 9000000 edges: 18 sec 432 ms false result

Checking center of graph:

1000 nodes 9000 edges: 1 sec 748 ms

10000 nodes 90000 edges: 3 minutes 37 sec

100000 nodes 900000 edges: timeout

1000000 nodes 9000000 edges: timeout