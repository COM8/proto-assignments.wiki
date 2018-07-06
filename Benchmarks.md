At first we ran a benchmark with some files (5 MB, 50 MB, 100 MB, 200MB, 500MB, 1000MB). They were simply send from the Client to the Server. Bother Server and Client were run on the same machine trough the loopback interface. Each time the server got the complete time we took time.
![Size Benchmark](https://github.com/COM8/protocol-assignment-1/raw/benchmark/plot/size.png)
As you can see in the graph, the needed time scales linearly with the amount of data send. This is optimal. With this counts we achieve around 24.64 MB/s.

The next time we measured was the time to first byte. Therefore we run a timer from the creation of the internal FilesystemServer Object to the first byte received. ![Graph time to first byte](https://github.com/COM8/protocol-assignment-1/raw/benchmark/plot/timetobyte.png) The results are mostly between 0.00467 and 0.001724. The only reason that comes to our mind for the varying results are scheduling differences on the system running the benchmark. 

![Send bytes vs Bytes](https://github.com/COM8/protocol-assignment-1/raw/benchmark/plot/sendbytesfunction.png)