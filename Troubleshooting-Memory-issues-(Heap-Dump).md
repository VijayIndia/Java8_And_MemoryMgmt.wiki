|Problem|Dump Methods|
|---|---|
|Out of Memory issues|Heap Dump,GC logs,Pod Profiling|
|Cpu Utilization|Thread Dump,Pod Profiling|
|Out of Memory & Cpu Utilization|Heap Dump will be the rootCause|

Heap Dump:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)When facing Heap out of Memory issues<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)When taking heap dump,GC will be triggered, so heap dump won't have GC data<br>

Pod Profiling:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)When we wanted to monitor real-time CPU & heap performance<br> 
&nbsp;&nbsp;&nbsp;&nbsp;ii)It can also contain Garbage Collection data<br>
