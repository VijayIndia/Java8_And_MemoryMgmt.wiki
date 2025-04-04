**Garbage Collection Rules:**<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Any Object which is not reachable from Stack is eligible for “Garbage Collection”.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;System.gc() ->Forcing the JVM to run Garbage Collector<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finalize()->It is a part of Garbage Collected,it runs before the block is destroyed.<br>

**Generational Garbage Collection: (In Heap Memory)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Young Generation->Eden,S0,S1<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Old Generation<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)PermGen(Permanent Generation)<br>

**Young Generation:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eden->S0->S1<br>
**Eden:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Objects are created in Eden in Heap Memory.Once Eden becomes full,then the data is copied to S0.<br>
**S0:**<br>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;From Eden ,the data is copied to S0 or S1 accordingly.In some scenarios they are moved to S0 ,sometimes inorder to speedup they are moved as a whole from Eden to S1.During the next GC cycle,S0 is empty ,so if there are less data then Some contents are moved from S1 to S0.<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After 8 cycles of movement between S0 and S1 ,it will move to old.<br>  

|Young Generation|Old Generation|
|----------------|--------------|
|New Objects are created|Surviving objects are present are move/d here|
|They are faster to clean as they are all Small Objects.|They are slower to clean as objects are big.|

**Permanent Generation:**<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)PermGen is like Permanent Storage of spaces.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)PermGen is being used by Java itself to have meta-data of objects and classes.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)PermGen is used till Java7 ,whereas it has been replaced in Java8 as Metaspace.<br><br>


**Tuning JVM:**<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)-Xmx -Set Maximum Heap Size Ex:-Xmx512m<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)-Xms -Set Starting Heap Size Ex:-Xms150m<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)-XX:MaxPermSize -Set the Size of Permgen Ex:-XX:MaxPermSize=256M<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)-verbose:gc -Print the Console when Garbage Collection takes place
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inorder to have an efficient Heap Size,Younger Generation should have less heap space<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v)-Xmn -Set the Size of Younger Generation<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi)-XX:HeapDumpOnOutOfMemory-Creates a Heap Dump file , but in kubernetes pod this won't help as pod itself will crash/restart<br><br><br>


**Types of Garbage Collector:**<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Serial Collector->Only 1 Thread used for GC,Our Application is Paused (-XX:+UseSerialGC)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Parallel Collector->Multiple Threads running in Parallel,Used to Clean Younger Generation Threads.(-XX:+UseParallelGC)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Concurrent Collector->Performs Operations Concurrently,closest to GC.Our Application won’t be paused.(-XX:+UseConcMarkSweepGC)<br>
