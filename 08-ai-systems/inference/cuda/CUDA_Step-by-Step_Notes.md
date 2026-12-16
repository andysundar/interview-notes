# CUDA Step-by-Step Notes

Nov 21, 2026 · @Anindya Bandopadhyay

How to read: go top to bottom once, then use the Cheat Sheet at the end for revision.

## Step 1 — Why GPUs: CPU vs GPU

A CPU has a few powerful cores built for fast, complex, one-after-another work. A GPU has thousands of simpler cores built to do the same operation on lots of data at the same time.

```
        CPU  (few smart cores)                 GPU  (thousands of simple cores)
  +-------------------------------+     +-------------------------------------+
  |  +---------+    +---------+   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  | Core 0  |    | Core 1  |   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  | (big,   |    | (big,   |   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  |  fast)  |    |  fast)  |   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  +---------+    +---------+   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  +---------+    +---------+   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  | Core 2  |    | Core 3  |   |     | [] [] [] [] [] [] [] [] [] [] [] []  |
  |  +---------+    +---------+   |     |   ... thousands more ...            |
  |  [   large cache + control  ] |     |  [ small cache per group of cores ]  |
  +-------------------------------+     +-------------------------------------+
    Good at: branching logic,              Good at: same math on huge arrays
    OS, single-thread speed               (pixels, matrices, neural nets)
```

Analogy: a CPU is 4 professors solving hard problems one by one. A GPU is 4,000 students each doing one simple addition at the same time.

```
  Task: add 1 to each of 8 numbers

  CPU (sequential):   t1   t2   t3   t4   t5   t6   t7   t8   --> 8 time units
                      [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]

  GPU (parallel):     t1
                      [0]
                      [1]
                      [2]
                      ...   all 8 done together  ------------> 1 time unit
                      [7]
```

Key idea: CUDA is NVIDIA's platform and C/C++ extension for writing code that runs on those GPU cores.

## Step 2 — Host vs Device and the 6-step workflow

In CUDA the CPU is the **host** and the GPU is the **device**. Each has its own separate memory, so data must be copied across the PCIe bus before and after GPU work.

```
      HOST (CPU)                                   DEVICE (GPU)
  +------------------+                         +--------------------+
  |  CPU             |                         |  thousands of      |
  |  host memory     |                         |  cores             |
  |  (RAM)           |                         |  device memory     |
  |   h_a, h_b, h_c  |                         |  (VRAM)            |
  |                  |                         |   d_a, d_b, d_c    |
  +--------+---------+                         +---------+----------+
           |                                             ^
           |   (1) cudaMalloc   ---- allocate ---------> |
           |   (2) cudaMemcpy   ---- copy input -------> |
           |   (3) kernel<<<>>> ---- launch work ------> |  (4) GPU computes
           |   (5) cudaMemcpy   <--- copy result ------- |      in parallel
           |   (6) cudaFree     ---- release ----------> |
           v                                             |
        ====================  PCIe bus  ====================
```

The standard recipe every CUDA program follows:

1. **Allocate** memory on the GPU with `cudaMalloc`.
2. **Copy input** from CPU to GPU with `cudaMemcpy(..., cudaMemcpyHostToDevice)`.
3. **Launch the kernel** (the GPU function) with `kernel<<<blocks, threads>>>(...)`.
4. **GPU runs** the kernel on many threads at once. The CPU can wait with `cudaDeviceSynchronize()`.
5. **Copy results back** with `cudaMemcpy(..., cudaMemcpyDeviceToHost)`.
6. **Free** GPU memory with `cudaFree`.

Naming habit: prefix host pointers with `h_` and device pointers with `d_`. A CPU cannot directly read a `d_` pointer, and mixing them up is the most common beginner crash.

## Step 3 — Kernels: the function that runs on the GPU

A **kernel** is a function written once and executed by many GPU threads at the same time. You mark it with `__global__`.

```
  Function qualifiers
  +--------------+------------------+---------------------+
  | Qualifier    | Runs on          | Called from         |
  +--------------+------------------+---------------------+
  | __global__   | GPU (device)     | CPU (host)  <-- kernel
  | __device__   | GPU (device)     | GPU only            |
  | __host__     | CPU (host)       | CPU (default)       |
  +--------------+------------------+---------------------+
```

```cpp
// Kernel: every thread runs this same code
__global__ void addOne(float *data) {
    int i = threadIdx.x;      // which thread am I?
    data[i] = data[i] + 1.0f; // each thread handles ONE element
}

// Launch from the CPU: 1 block of 8 threads
addOne<<<1, 8>>>(d_data);
```

```
  addOne<<<1, 8>>>  creates 8 threads, each runs the same kernel:

   thread 0 -> data[0] += 1
   thread 1 -> data[1] += 1
   thread 2 -> data[2] += 1
      ...          ...
   thread 7 -> data[7] += 1

   Same code, different data  =  SIMT (Single Instruction, Multiple Threads)
```

Key points:

- A kernel always returns `void`; results are written to device memory.
- The `<<<blocks, threadsPerBlock>>>` syntax sets how many threads run.
- The launch is **asynchronous**: the CPU moves on immediately unless you synchronize or do a blocking `cudaMemcpy`.

## Step 4 — Threads, Blocks and the Grid

CUDA organizes threads in a 3-level hierarchy: **threads** are grouped into **blocks**, and blocks are grouped into a **grid**. One kernel launch = one grid.

```
  GRID  (one kernel launch:  kernel<<<4, 8>>>  = 4 blocks x 8 threads = 32 threads)
  +---------------------------------------------------------------------------+
  |                                                                           |
  |  Block 0            Block 1            Block 2            Block 3         |
  |  +-------------+    +-------------+    +-------------+    +-------------+ |
  |  |t0 t1 t2 t3  |    |t0 t1 t2 t3  |    |t0 t1 t2 t3  |    |t0 t1 t2 t3  | |
  |  |t4 t5 t6 t7  |    |t4 t5 t6 t7  |    |t4 t5 t6 t7  |    |t4 t5 t6 t7  | |
  |  +-------------+    +-------------+    +-------------+    +-------------+ |
  |  blockIdx.x=0       blockIdx.x=1       blockIdx.x=2       blockIdx.x=3    |
  |                                                                           |
  +---------------------------------------------------------------------------+
        gridDim.x = 4  (number of blocks)      blockDim.x = 8  (threads/block)
```

Analogy: the grid is a school, each block is a classroom, each thread is a student. Students in the same classroom can share a whiteboard (shared memory) and wait for each other (`__syncthreads()`). Different classrooms cannot.

```
  Hierarchy           Built-in variable     Meaning
  ---------           -----------------     -----------------------------
  Grid                gridDim               how many blocks in the grid
   \-- Block          blockIdx              my block's number
        |             blockDim              how many threads per block
        \-- Thread    threadIdx             my thread's number in block
```

Why blocks exist:

- Each block runs on one **Streaming Multiprocessor (SM)**. The GPU spreads blocks across its SMs, so the same code scales from small to large GPUs.
- A block can have at most **1024 threads** on current GPUs. Use more blocks for more work.
- Grids and blocks can be 1D, 2D or 3D (`dim3`), which maps naturally to arrays, images and volumes.

```
   Blocks are scheduled onto SMs automatically:

   Small GPU (2 SMs)            Big GPU (4 SMs)
   SM0: B0 -> B2                SM0: B0
   SM1: B1 -> B3                SM1: B1
                                SM2: B2
   (2 rounds)                   SM3: B3     (1 round, faster)
```

## Step 5 — Thread indexing: "Which element is mine?"

Every thread computes a unique global index from its block number and its position inside the block. This one line is the heart of most CUDA kernels.

```latex
i = blockIdx.x \times blockDim.x + threadIdx.x
```

Worked example with `kernel<<<3, 4>>>` (3 blocks, 4 threads each, 12 threads total):

```
  blockDim.x = 4

  Block 0               Block 1               Block 2
  +----+----+----+----+ +----+----+----+----+ +----+----+----+----+
  | t0 | t1 | t2 | t3 | | t0 | t1 | t2 | t3 | | t0 | t1 | t2 | t3 |  threadIdx.x
  +----+----+----+----+ +----+----+----+----+ +----+----+----+----+
    |    |    |    |      |    |    |    |      |    |    |    |
    v    v    v    v      v    v    v    v      v    v    v    v
  +----+----+----+----+----+----+----+----+----+----+----+----+
  |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 |  global index i
  +----+----+----+----+----+----+----+----+----+----+----+----+

  Block 1, thread 2:   i = 1 * 4 + 2 = 6
  Block 2, thread 3:   i = 2 * 4 + 3 = 11
```

Choosing the launch size for N elements (round up so nothing is missed):

```cpp
int threads = 256;                          // threads per block (multiple of 32)
int blocks  = (N + threads - 1) / threads;  // ceiling division
myKernel<<<blocks, threads>>>(d_data, N);
```

```
  N = 1000, threads = 256  ->  blocks = (1000 + 255) / 256 = 4  ->  1024 threads

  [ 0 ........................................ 999 | 1000 ... 1023 ]
    <---------------- real work ---------------->   <-- 24 extra -->
                                                      threads must do nothing
```

That is why every kernel needs a **bounds check**:

```cpp
if (i < N) { /* safe to touch data[i] */ }
```

For 2D data (images, matrices):

```cpp
int col = blockIdx.x * blockDim.x + threadIdx.x;
int row = blockIdx.y * blockDim.y + threadIdx.y;
int idx = row * width + col;   // flatten to 1D
```

## Step 6 — Memory hierarchy: where data lives

GPU speed is usually limited by memory, not math. The closer the memory is to the thread, the faster and smaller it is.

```
  +------------------------------------------------------------------+
  |                         GPU DEVICE                               |
  |                                                                  |
  |   Block 0                              Block 1                   |
  |  +------------------------------+     +------------------------+ |
  |  |  SHARED MEMORY (per block)   |     |  SHARED MEMORY         | |
  |  |  fast, ~tens of KB, on-chip  |     |                        | |
  |  +------------------------------+     +------------------------+ |
  |     ^          ^          ^              ^          ^          |
  |  +------+   +------+   +------+       +------+   +------+       |
  |  |Thread|   |Thread|   |Thread|       |Thread|   |Thread|       |
  |  | regs |   | regs |   | regs |       | regs |   | regs |       |
  |  +------+   +------+   +------+       +------+   +------+       |
  |     |          |          |              |          |          |
  |     v          v          v              v          v          |
  |  +-----------------------------------------------------------+   |
  |  |   GLOBAL MEMORY (VRAM)  - large (GBs), slow, all threads  |   |
  |  +-----------------------------------------------------------+   |
  |  |   CONSTANT memory - read-only, cached, all threads        |   |
  |  +-----------------------------------------------------------+   |
  +------------------------------------------------------------------+
                     ^
                     |  cudaMemcpy over PCIe (slowest link)
                     v
              HOST MEMORY (CPU RAM)
```

| Memory | Scope | Speed | Declared as |
| --- | --- | --- | --- |
| Registers | one thread | fastest | normal local variables |
| Shared | threads in one block | very fast (on-chip) | `__shared__` |
| Constant | all threads, read-only | fast when cached | `__constant__` |
| Global | all threads + host via copy | slow (hundreds of cycles) | `cudaMalloc` |

Two rules that give most of the speed:

1. **Minimize CPU↔GPU copies.** Copy once, do lots of work on the GPU, copy back once.
2. **Coalesce global memory access.** Neighbouring threads should read neighbouring addresses, so the hardware merges them into one transaction.

```
  Coalesced (good)                       Strided (bad)
  t0 t1 t2 t3                            t0       t1       t2       t3
  |  |  |  |                             |        |        |        |
  v  v  v  v                             v        v        v        v
  [a0][a1][a2][a3]  -> 1 memory trip     [a0]..[a8]..[a16]..[a24]  -> many trips
```

## Step 7 — Warps: how threads actually execute

The hardware runs threads in groups of **32 called a warp**. All 32 threads in a warp execute the same instruction at the same moment, each on its own data.

```
  Block of 128 threads  =  4 warps

  Warp 0: threads   0 ..  31   [################################]
  Warp 1: threads  32 ..  63   [################################]
  Warp 2: threads  64 ..  95   [################################]
  Warp 3: threads  96 .. 127   [################################]

  Each warp issues ONE instruction for all 32 threads at once.
```

This is why block sizes should be a multiple of 32 (128, 256, 512). A block of 100 threads still uses 4 warps, leaving 28 thread slots idle.

**Warp divergence:** if threads in one warp take different branches of an `if`, the warp runs both paths one after the other, with half the threads switched off each time.

```
  if (threadIdx.x % 2 == 0)  A();  else  B();

  time -->
           pass 1: run A()          pass 2: run B()
  t0  even [ A A A A ]              [ - - - - ]   (idle)
  t1  odd  [ - - - - ]   (idle)     [ B B B B ]
  t2  even [ A A A A ]              [ - - - - ]
  t3  odd  [ - - - - ]              [ B B B B ]

  Result: 2 passes instead of 1  ->  up to 2x slower for that code
```

Tip: branch on whole warps where possible (for example, on `threadIdx.x / 32`) so all 32 threads take the same path.

Latency hiding: when one warp waits on slow global memory, the SM instantly switches to another ready warp. Having many warps in flight (high **occupancy**) keeps the cores busy.

## Step 8 — Putting it together: vector addition

This complete program adds two arrays of 1 million floats, C = A + B, using every step above. Save it as `vec_add.cu`.

```
   A:  [ 1 ][ 2 ][ 3 ][ 4 ] ... [ N-1 ]
         +    +    +    +          +
   B:  [10 ][20 ][30 ][40 ] ... [ ... ]
         =    =    =    =          =
   C:  [11 ][22 ][33 ][44 ] ... [ ... ]
         ^    ^    ^    ^          ^
        t0   t1   t2   t3   ...  t(N-1)    one thread per element
```

```cpp
#include <cstdio>
#include <cuda_runtime.h>

// STEP 3: the kernel
__global__ void vecAdd(const float *a, const float *b, float *c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;   // STEP 5: global index
    if (i < n) c[i] = a[i] + b[i];                   // bounds check
}

int main() {
    const int N = 1 << 20;                 // 1,048,576 elements
    size_t bytes = N * sizeof(float);

    // Host arrays
    float *h_a = (float*)malloc(bytes);
    float *h_b = (float*)malloc(bytes);
    float *h_c = (float*)malloc(bytes);
    for (int i = 0; i < N; i++) { h_a[i] = 1.0f; h_b[i] = 2.0f; }

    // STEP 2.1: allocate on GPU
    float *d_a, *d_b, *d_c;
    cudaMalloc(&d_a, bytes);
    cudaMalloc(&d_b, bytes);
    cudaMalloc(&d_c, bytes);

    // STEP 2.2: copy input CPU -> GPU
    cudaMemcpy(d_a, h_a, bytes, cudaMemcpyHostToDevice);
    cudaMemcpy(d_b, h_b, bytes, cudaMemcpyHostToDevice);

    // STEP 2.3: launch (STEP 4: grid of blocks)
    int threads = 256;
    int blocks  = (N + threads - 1) / threads;   // 4096 blocks
    vecAdd<<<blocks, threads>>>(d_a, d_b, d_c, N);

    // Check for launch errors, then wait for the GPU
    cudaError_t err = cudaGetLastError();
    if (err != cudaSuccess) { printf("Error: %s\n", cudaGetErrorString(err)); return 1; }
    cudaDeviceSynchronize();

    // STEP 2.5: copy result GPU -> CPU
    cudaMemcpy(h_c, d_c, bytes, cudaMemcpyDeviceToHost);
    printf("c[0] = %f, c[N-1] = %f\n", h_c[0], h_c[N-1]);   // expect 3.0

    // STEP 2.6: free
    cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);
    free(h_a); free(h_b); free(h_c);
    return 0;
}
```

Compile and run with NVIDIA's compiler `nvcc`:

```
$ nvcc vec_add.cu -o vec_add
$ ./vec_add
c[0] = 3.000000, c[N-1] = 3.000000
```

```
  Execution timeline

  CPU : [malloc+fill][cudaMalloc][memcpy H->D][launch]......[sync][memcpy D->H][free]
  GPU :                                         [ 4096 blocks x 256 threads ]
                                                 ^ all elements in parallel
```

## Cheat Sheet

```
  +------------------------------------------------------------------+
  |  CUDA IN ONE PAGE                                                |
  +------------------------------------------------------------------+
  |  Host = CPU + RAM            Device = GPU + VRAM                 |
  |                                                                  |
  |  Workflow:  cudaMalloc -> cudaMemcpy(H2D) -> kernel<<<B,T>>>     |
  |             -> cudaDeviceSynchronize -> cudaMemcpy(D2H)          |
  |             -> cudaFree                                          |
  |                                                                  |
  |  Kernel:    __global__ void k(...)   runs on GPU, called by CPU  |
  |                                                                  |
  |  Hierarchy: Grid -> Blocks -> Threads    (32 threads = 1 warp)   |
  |                                                                  |
  |  Index:     i = blockIdx.x * blockDim.x + threadIdx.x            |
  |             if (i < N) ...                                       |
  |                                                                  |
  |  Launch:    blocks = (N + T - 1) / T,   T = 128/256/512          |
  |                                                                  |
  |  Memory:    registers > shared > constant > global > host        |
  |             (fastest)                              (slowest)     |
  +------------------------------------------------------------------+
```

Common pitfalls:

- Forgetting the `if (i < N)` bounds check, which writes past the array.
- Using a device pointer (`d_x`) on the CPU, or a host pointer in a kernel.
- Not checking errors: a failed launch is silent unless you call `cudaGetLastError()`.
- Timing a kernel without `cudaDeviceSynchronize()`, so you measure only the launch.
- Copying data back and forth inside a loop; keep data on the GPU between kernels.
- More than 1024 threads per block, which makes the launch fail.

Self-check questions:

- [ ] Why is a GPU faster than a CPU for adding two 1-million-element arrays?
- [ ] What are the 6 steps of a CUDA program, in order?
- [ ] What does `__global__` mean, and who can call such a function?
- [ ] With `<<<8, 128>>>`, how many threads run, and what is `i` for block 3, thread 5? (Answer: 1024 threads; i = 3 × 128 + 5 = 389)
- [ ] Why should the block size be a multiple of 32?
- [ ] Which memory is shared by threads of one block, and how do you declare it?

Next steps once this is solid: shared-memory tiled matrix multiply, CUDA streams to overlap copies with compute, and profiling with Nsight Systems / Nsight Compute.

## Reference 
- https://brrrviz.com 