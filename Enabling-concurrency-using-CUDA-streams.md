There are four types of concurrency in GPU:
1. CPU/GPU concurrency
2. Memcpy/kernel processing concurrency 
3. Kernel processing concurrency 
4. Multi-GPU concurrency. 

In implementing strip clustering on GPU. We have enabled first three types of concurrency. Here we will describe each of them and how they are used in strip clustering. 
