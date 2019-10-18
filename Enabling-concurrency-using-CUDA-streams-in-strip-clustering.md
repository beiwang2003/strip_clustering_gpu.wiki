There are four types of concurrency in GPU:
1. CPU/GPU concurrency
2. Memcpy/kernel processing concurrency 
3. Kernel processing concurrency 
4. Multi-GPU concurrency. 

In implementing strip clustering on GPU, we have enabled first three types of concurrency. Here we will describe each of them and how they are used in strip clustering. 

CPU/GPU concurrency refers the synchronization between CPU and GPU with respect to GPU calls. Synchronous means the CPU will wait for the completion of the issued GPU call to move to the next instruction. Asynchronous means the issued GPU call will return immediately and so the CPU will be able to move to the next instruction without waiting for the completion of the issued GPU call. In CUDA, the following GPU calls are asynchronous and the rest unlisted is not:
1. Kernel launch 
2. cudaMemcpyAsync
3. cudaMemsetAsync
4. cudaMemcpy within the same device
5. cudaMemcpy from H2D for data 64kB or less 

Memcpy/kernel and kernel concurrency refers that memory copy and kernel processing on GPU can be running concurrently. This is enabled by GPU streams. 
