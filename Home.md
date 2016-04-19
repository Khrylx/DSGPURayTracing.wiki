# Checkpoint

### Schedule
Apr 20 - Apr 27: Read paper about building BVH tree on GPU. Build BVH tree on GPU.

Apr 28 - May 1: Test different tree traversal strategies.

May 2 - May 6: Finish original goals if behind schedule. Try "nice-to-haves" if everything goes well.

May 7 - May 8: Prepare for the parallelism competition.

### Completed Work
Based on the CPU Ray Tracer framework in 15-662 Computer Graphics, we have implemented a GPU Ray Tracer including BVH tree traversal and all other functionalities of the CPU version. 

The part we have not implemented is construction of BVH tree on GPU and advanced ray traversal scheme. Currently our solution is to build BVH tree on CPU and then copy it to GPU. Also, now we are using naive ray traversal scheme, each thread will process a single pixel. So the SIMD utilization is low when the BVH tree is deep.

We carefully designed the structure so that it will be very easy for us to try different BVH tree traversal strategies and conduct optimization in the future.

### Future Plan
After talking to Prof. Kayvon after proposal, we decided to focus our work on implementing a fast GPU Ray Tracer and BVH construction rather than doing the distributed systems work.

Although we have not implemented BVH tree building yet, our framework used a BVH tree built on CPU, copied it onto GPU and carry out BVH traversal on GPU. It will be easy to incorporate the BVH tree construction for our framework. For next step, we will first read papers about GPU BVH tree construction and implemented it. Then we try to refine the tree construction and test out different traversal strategies to reduce divergence.

After implementing the complete GPU Ray Tracer, if we still have time, we will try to distribute ray tracing over multiple machines by sending different patches of image to machines. We will also try to build BVH tree across cluster to further speed up the construction process.


**Goals to achieve:**
* Build BVH tree on GPU
* Optimize BVH traversal

**Nice to have:**
* Build BVH on cluster
* Distribute Ray Tracing on cluster

### Parallelism Competition Presentation
* Diagrams that illustrate the difference in rendering time between our GPU Ray Tracer and CPU version.

* Render some scenes with both GPU and CPU at the competition to directly show the speed difference.

* Figures to explain our GPU Ray Tracing optimization strategies.


### Preliminary Results
We use the same device for all our rendering below. GPU is NVIDIA GTX 680 and CPU is Intel Xeon W3670.

##### Comparison of Rendering Speed

We rendered some scenes under same configuration using both our GPU Ray Tracer and CPU Ray Tracer and listed the rendering time below. When running on CPU, we use 8 threads. The max ray depth is 3 and light sample number is 1.

|Scene        |Sample per pixel|GPU(s)|CPU(s)|
|:-----------:|----------:|----------:|---:|
|CBspheres   |256       |7.4796    |149.6415|
|dragon      |256       |107.2679  |232.6374|
|CBlucy      |256       |290.6147  |222.3286|


**CBspheres (CPU)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20CPU%20Mon%20Apr%2018%2000:43:11%202016.png?raw=true "Logo Title Text 1")

**CBspheres (GPU)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20GPU%20Mon%20Apr%2018%2000:40:41%202016.png?raw=true "1")

**dragon (CPU)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20CPU%20Mon%20Apr%2018%2000:58:02%202016.png?raw=true "Logo Title Text 1")

**dragon (GPU)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20GPU%20Mon%20Apr%2018%2000:54:03%202016.png?raw=true "Logo Title Text 1")

##### Rendering High Quality Image
We rendered some high quality scenes using our GPU Ray Tracer.

|Scene        |Sample per pixel|GPU(s)|
|:-----------:|---------:|------:|
|CBspheres    |20000     |582.1349|
|CBlucy       |4096      |4631.9329|

**CBspheres (GPU High Quality)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20GPU%20Mon%20Apr%2018%2001:07:45%202016.png?raw=true "Logo Title Text 1")

**CBlucy (GPU High Quality)**
![alt text](https://github.com/Khrylx/DSGPURayTracing/blob/master/gpu_results/Screen%20Shot%20GPU%20Mon%20Apr%2018%2002:25:09%202016.png?raw=true "Logo Title Text 1")

### Concerns
We have already had papers about how to build BVH tree on GPU. We want to first implement a fast BVH tree building algorithm and refine it if its quality does not meet our requirement.