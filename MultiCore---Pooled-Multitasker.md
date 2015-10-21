PropForth 6 introduces "pooled tasking".  

This is an extension of FORTH round-robin software multitasking concept. The new bit is that the FORTH software  task round-robin is applied to the pool of cores on the P8X32A.  The next task in the round robin is assigned to the next core in the pool. When the task completes (one pass) the task is placed back into the back end of the round-robin.  The core is also placed back into the pool of available cores. 

With this arrangement, we can have more tasks than the 8 cores of the P8X32A would otherwise permit.  When one task slows down, the remaining tasks are impacted 1/8th; that is,  1/(number of cogs). 

The multicore pooled multitasker also scales to the FPGA versions of propforth with more than 8 cores.

