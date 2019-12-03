Non-uniform memory access (NUMA) is a kind of memory architecture that allows a processor to have much faster access to to local memory than non-local memory. You can use one of the options on a target machine to check the system topology:
* Intel MPI's _cpuinfo_ tool (E.g., module load intelmpi, cpuinfo)
* hwlocs's _hwloc-ls_ tool
* _numactl -H_<br/>

For memory bounded multithreading application, it is particularly important that memory is placed locally to the processor that accesses the data for optimal performance. 

There are multiple ways to control memory placement explicitly including first touch policy and numactl tool. Here 
we reply on first touch policy offered by the Linux OS. More specifically, the first touch placement policy allocates the data page in the memory closest to the thread accessing this page for the first time. This policy is the default on Linux and other operation systems. 

