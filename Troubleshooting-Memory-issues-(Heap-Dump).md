|Dump Method|Things to know|
|---|----|
|Heap Dump|i)When facing Heap out of Memory issues<br>ii)When taking heap dump,GC will be triggered, so heap dump won't have GC data|
|Thread Dump|i)When CPU utilization is hitting 100%<br> ii)When Heap Out of Memory & High CPU utilization are happening at same time - then its a heap problem| 
|Pod Profiling|i)When we wanted to monitor real-time CPU & heap performance<br> ii)It can also contain Garbage Collection data|
