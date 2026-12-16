# CUDA Kernels: Step-by-Step Notes

Nov 22, 2026 · @Anindya Bandopadhyay

A CUDA kernel is a function you write once, for one thread, and the GPU runs it on thousands of threads at the same time. Each thread uses its own ID to pick which piece of data it works on.

```
          ONE function written by you
     __global__ void scale(float *x, int n)
                      |
                      |   launched as  scale<<<4, 256>>>(d_x, n)
                      v
   +----------+----------+----------+----------+------  ...  ------+
   | thread 0 | thread 1 | thread 2 | thread 3 |    ... thread 1023 |
   |  x[0]*=2 |  x[1]*=2 |  x[2]*=2 |  x[3]*=2 |    ...  x[1023]*=2 |
   +----------+----------+----------+----------+------  ...  ------+
        same code, different data, all at once  (SPMD / SIMT)
```

Not to be confused with the operating-system kernel (Linux, Windows). In CUDA, "kernel" simply means "the GPU function you launch."

These notes go in order: how to write a kernel (Steps 1-3), what the GPU does with it (Step 4), how threads cooperate (Steps 5-6), two classic worked examples (Steps 7-8), then speed and debugging (Steps 9-10). They pair with the earlier notes on CUDA basics and CPU-GPU interaction.

## Step 1 — Anatomy of a kernel

A kernel is a C++ function marked `__global__`, returning `void`, that reads its thread ID from built-in variables. Everything else is ordinary C++ with some limits.

```
   qualifier   return    name        parameters (copied by value to the GPU)
      |          |        |              |
      v          v        v              v
  __global__   void   saxpy( int n, float a, const float *x, float *y )
  {
      int i = blockIdx.x * blockDim.x + threadIdx.x;   <-- WHO AM I?
      if (i < n)                                        <-- AM I NEEDED?
          y[i] = a * x[i] + y[i];                       <-- DO MY ONE JOB
  }
```

Every kernel body follows the same 3-part shape: **find my index → check bounds → do the work for my element(s).**

**Function qualifiers**

| Qualifier | Runs on | Called from | Notes |
| --- | --- | --- | --- |
| `__global__` | GPU | CPU (or GPU, with dynamic parallelism) | The kernel. Must return `void`. |
| `__device__` | GPU | GPU only | Helper functions called inside kernels. Can return values. |
| `__host__` | CPU | CPU | The default for normal functions. |
| `__host__ __device__` | Both | Both | Compiled twice; handy for shared math helpers. |

**Built-in variables every thread can read**

```
  +-------------+-----------------------------+-------------------------+
  | Variable    | Meaning                     | Type / fields           |
  +-------------+-----------------------------+-------------------------+
  | threadIdx   | my position in my block     | uint3: .x .y .z         |
  | blockIdx    | my block's position in grid | uint3: .x .y .z         |
  | blockDim    | threads per block           | dim3:  .x .y .z         |
  | gridDim     | blocks in the grid          | dim3:  .x .y .z         |
  | warpSize    | threads per warp (32)       | int                     |
  +-------------+-----------------------------+-------------------------+
```

**Rules for kernel parameters and code**

- Arguments are passed **by value**. Pass device pointers (`d_x`), never host pointers or C++ references to host data.
- Total parameter size is limited (4 KB traditionally; newer CUDA versions on Volta+ allow up to about 32 KB).
- Results must be written to memory through a pointer; the return type is always `void`.
- Most C++ works: templates, structs, lambdas (with `__device__`), `printf`. Not allowed: host-only library calls such as `std::vector`, file I/O, or calling `__host__` functions.
- Recursion and function pointers are supported but usually slow; keep kernels simple.

## Step 2 — Launch configuration: `<<<grid, block, shmem, stream>>>`

The triple angle brackets tell the GPU how many threads to create and how to group them. Only the first two values are required.

```
   kernel<<<  gridDim,   blockDim,   sharedBytes,   stream  >>>( args... );
                 |           |            |             |
                 |           |            |             +-- which queue (default 0)
                 |           |            +-- extra dynamic shared memory per block
                 |           |                (default 0)
                 |           +-- threads per block  (int or dim3)
                 +-- blocks in the grid             (int or dim3)

   Total threads = gridDim.x*gridDim.y*gridDim.z  x  blockDim.x*blockDim.y*blockDim.z
```

**1D launch** (arrays):

```cpp
int threads = 256;
int blocks  = (n + threads - 1) / threads;   // round up
saxpy<<<blocks, threads>>>(n, 2.0f, d_x, d_y);
```

**2D launch** (images, matrices) using `dim3`:

```cpp
dim3 block(16, 16);                                   // 256 threads, a 16x16 tile
dim3 grid((width  + block.x - 1) / block.x,
          (height + block.y - 1) / block.y);
blur<<<grid, block>>>(d_img, width, height);
```

```
   Image 64 x 48 pixels, block 16 x 16  ->  grid 4 x 3 blocks

          x ->  0-15    16-31   32-47   48-63
   y   +-------+-------+-------+-------+
   0-15|(0,0)  |(1,0)  |(2,0)  |(3,0)  |   each cell = 1 block
       +-------+-------+-------+-------+   = 256 threads
  16-31|(0,1)  |(1,1)  |(2,1)  |(3,1)  |   = 1 thread per pixel
       +-------+-------+-------+-------+
  32-47|(0,2)  |(1,2)  |(2,2)  |(3,2)  |
       +-------+-------+-------+-------+
         (blockIdx.x, blockIdx.y)
```

**Hard limits** (current NVIDIA GPUs; check with `cudaGetDeviceProperties`):

| Limit | Value |
| --- | --- |
| Threads per block (x × y × z) | 1024 max |
| blockDim.x, .y / .z | 1024, 1024 / 64 |
| gridDim.x | 2³¹ − 1 |
| gridDim.y, .z | 65,535 |
| Warp size | 32 |

**Choosing the block size:** start with 128 or 256 threads, always a multiple of 32. Then tune with the profiler, or ask the runtime with `cudaOccupancyMaxPotentialBlockSize`.

## Step 3 — Indexing patterns: mapping threads to data

The whole art of a kernel is turning (block, thread) coordinates into a data index. Three patterns cover most cases.

**Pattern A — 1D, one thread per element**

```cpp
int i = blockIdx.x * blockDim.x + threadIdx.x;
if (i < n) y[i] = x[i] * 2.0f;
```

```
   blockDim = 4
   block:     0             1             2
   thread:  0  1  2  3    0  1  2  3    0  1  2  3
   i:       0  1  2  3    4  5  6  7    8  9 10 11
```

**Pattern B — 2D, one thread per pixel / matrix cell**

```cpp
int col = blockIdx.x * blockDim.x + threadIdx.x;   // x -> column
int row = blockIdx.y * blockDim.y + threadIdx.y;   // y -> row
if (row < height && col < width) {
    int idx = row * width + col;                    // row-major flatten
    out[idx] = 255 - in[idx];                       // invert pixel
}
```

```
   Matrix stored row-major in memory (width = 4):

        col 0  col 1  col 2  col 3
   row0 [  0 ] [  1 ] [  2 ] [  3 ]
   row1 [  4 ] [  5 ] [  6 ] [  7 ]      idx = row * 4 + col
   row2 [  8 ] [  9 ] [ 10 ] [ 11 ]      (row 2, col 1) -> 2*4+1 = 9

   memory: [0][1][2][3][4][5][6][7][8][9][10][11]
```

Map `threadIdx.x` to the column (the fastest-changing index in memory). Then neighbouring threads touch neighbouring addresses, which is fast (coalescing, Step 9).

**Pattern C — Grid-stride loop (works for any n, any grid size)**

```cpp
__global__ void scale(float *x, int n) {
    int stride = blockDim.x * gridDim.x;          // total threads in grid
    for (int i = blockIdx.x * blockDim.x + threadIdx.x; i < n; i += stride)
        x[i] *= 2.0f;
}
// launch a fixed, GPU-friendly size, e.g. a few blocks per SM:
scale<<<numSMs * 4, 256>>>(d_x, n);
```

```
   n = 20 elements, only 8 threads (stride = 8)

   element: 0 1 2 3 4 5 6 7 | 8 9 10 11 12 13 14 15 | 16 17 18 19
   thread : 0 1 2 3 4 5 6 7 | 0 1  2  3  4  5  6  7 |  0  1  2  3
            ---- pass 1 ---   -------- pass 2 ------   -- pass 3 --
```

Why use it: one launch size works for every input size, threads get reused, and the loop stays coalesced. It is the recommended default for simple element-wise kernels.

## Step 4 — What the compiler makes, and why resources matter

`nvcc` turns your kernel into GPU machine code and decides how many **registers** each thread needs. Registers and shared memory per block decide how many blocks fit on an SM at once (**occupancy**).

```
   your kernel (C++)
        |  nvcc front end
        v
   PTX  (virtual assembly, portable across GPU generations)
        |  ptxas  (at build time)  or  driver JIT (at load time)
        v
   SASS (real machine code for one architecture, e.g. sm_80, sm_90)
        +--> resource report: registers/thread, shared mem/block, spills
```

See the report yourself:

```
$ nvcc -arch=sm_86 -Xptxas -v kernel.cu
ptxas info : Used 32 registers, 4096 bytes smem, 380 bytes cmem[0]

$ cuobjdump -sass ./app      # view the generated SASS
```

**Occupancy: how many warps an SM can hold at once**

Each SM has a fixed budget. A block is placed only if all of its resources fit.

```
   One SM's budget (example, Ampere-class GPU; exact numbers vary by GPU):
   +--------------------------------------------------------------+
   | Registers     : 65,536  (32-bit)                             |
   | Shared memory : up to ~100-164 KB                            |
   | Threads       : up to 1536-2048  (= 48-64 warps)             |
   | Blocks        : up to 16-32                                  |
   +--------------------------------------------------------------+

   Kernel A: 256 threads/block, 32 regs/thread
      regs per block = 256 x 32 = 8,192   -> 65,536 / 8,192 = 8 blocks fit
      8 blocks x 256 = 2,048 threads      -> FULL occupancy (if SM max is 2048)

   Kernel B: 256 threads/block, 128 regs/thread
      regs per block = 256 x 128 = 32,768 -> only 2 blocks fit
      2 x 256 = 512 threads               -> 25% occupancy

   SM with Kernel A:  [B][B][B][B][B][B][B][B]   many warps to switch between
   SM with Kernel B:  [ BLOCK ][ BLOCK ]          few warps -> stalls show
```

Why occupancy matters: when a warp waits hundreds of cycles for memory, the SM switches to another ready warp. More resident warps means more latency can be hidden. It is not everything, though: a well-written kernel at 50% occupancy can beat a sloppy one at 100%.

Knobs you control:

- Fewer registers: simpler code, `__launch_bounds__(maxThreads, minBlocks)` hint, or `-maxrregcount` (too low causes **register spills** to slow local memory).
- Less shared memory per block, or smaller tiles.
- Block size: a multiple of 32, usually 128-512.

## Step 5 — Shared memory and `__syncthreads()`: threads cooperating

Threads in the same block can share a small, very fast on-chip memory declared with `__shared__`. Use it when many threads need the same data: load it from slow global memory once, then reuse it many times.

```
   BLOCK (256 threads)                         GLOBAL MEMORY (VRAM, slow)
   +----------------------------------+        +------------------------+
   |  __shared__ float tile[256];     | <----- | load once (coalesced)  |
   |  +----------------------------+  |        +------------------------+
   |  | t0 t1 t2 ... t255 (shared) |  |
   |  +----------------------------+  |
   |     ^  ^  ^         ^            |
   |     |  |  |         |  reuse many|
   |   t0  t1  t2  ...  t255  times,  |
   |                      fast        |
   +----------------------------------+
   Other blocks have their OWN tile; blocks cannot see each other's shared memory.
```

**The 3-phase pattern: load → sync → compute**

```cpp
__global__ void smooth(const float *in, float *out, int n) {
    __shared__ float tile[256 + 2];                 // +2 halo cells
    int g = blockIdx.x * blockDim.x + threadIdx.x;  // global index
    int s = threadIdx.x + 1;                        // shared index (skip left halo)

    // PHASE 1: each thread loads one element (+ edge threads load halos)
    tile[s] = (g < n) ? in[g] : 0.0f;
    if (threadIdx.x == 0)              tile[0]     = (g > 0)     ? in[g - 1] : 0.0f;
    if (threadIdx.x == blockDim.x - 1) tile[s + 1] = (g + 1 < n) ? in[g + 1] : 0.0f;

    __syncthreads();                                // PHASE 2: wait for ALL loads

    // PHASE 3: compute using neighbours' data from shared memory
    if (g < n) out[g] = (tile[s - 1] + tile[s] + tile[s + 1]) / 3.0f;
}
```

**Why the barrier is needed**

```
   WITHOUT __syncthreads():
     thread 5 (fast warp): reads tile[4], tile[5], tile[6]
     thread 6 (slow warp): has NOT written tile[6] yet   --> garbage read!

   WITH __syncthreads():
     time -->
     warp 0: [load]--------|BARRIER|--[compute]
     warp 1: [  load  ]----|BARRIER|--[compute]
     warp 2: [load]--------|BARRIER|--[compute]
                            ^ nobody passes until every thread in the block arrives
```

Rules:

- `__syncthreads()` synchronizes threads **within one block only**. There is no cheap barrier across blocks; to sync the whole grid, end the kernel and launch another (or use cooperative groups' grid sync).
- Every thread in the block must reach the same `__syncthreads()`. Putting it inside an `if` that only some threads take can **hang** the block.
- Dynamic size: declare `extern __shared__ float buf[];` and pass the byte count as the 3rd launch parameter: `k<<<g, b, bytes>>>`.

## Step 6 — Race conditions and atomics

When many threads update the **same** memory location, plain code gives wrong answers, because "read, add, write" is three steps and threads interleave. Atomic operations make the whole read-modify-write one indivisible step.

**The bug: counting positive numbers**

```cpp
__global__ void countPos(const float *x, int n, int *count) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n && x[i] > 0) (*count)++;        // WRONG: data race
}
```

```
   count = 5 in memory.  Thread A and thread B both want to add 1.

   time   Thread A              Thread B              memory
   ----   --------              --------              ------
    1     read count  -> 5                             5
    2                           read count  -> 5       5
    3     add 1       -> 6                             5
    4                           add 1       -> 6       5
    5     write 6                                      6
    6                           write 6                6   <-- should be 7!

   With thousands of threads, most increments are lost.
```

**The fix: atomicAdd**

```cpp
if (i < n && x[i] > 0) atomicAdd(count, 1);   // CORRECT
```

```
   Thread A: [read-add-write as ONE step] -> 6
   Thread B:                               [read-add-write] -> 7   correct
   (hardware serializes conflicting updates to the same address)
```

Common atomics: `atomicAdd`, `atomicSub`, `atomicMin`, `atomicMax`, `atomicExch`, `atomicCAS` (compare-and-swap, the building block for custom atomics), `atomicAnd/Or/Xor`.

**Atomics are correct but can be slow.** If every thread hits one global counter, the updates queue up. The standard fix is to combine locally first, then do one atomic per block:

```
   SLOW:  1,000,000 threads --atomicAdd--> [ 1 global counter ]   (huge contention)

   FAST:  per block:  256 threads --> shared-memory sum / warp sum --> 1 value
          per grid :  4,000 blocks --atomicAdd--> [ 1 global counter ]  (250x fewer atomics)
```

The next step shows that "combine locally" pattern, called a **reduction**.

## Step 7 — Worked example: parallel sum (reduction)

Summing n numbers looks sequential, but it can be done as a tree. Each round halves the number of active values, so 256 values take only 8 rounds (log₂ 256) instead of 255 additions in a row.

```
   Shared memory of one block (8 threads shown), tree reduction:

   start      [ 3 ][ 1 ][ 7 ][ 0 ][ 4 ][ 1 ][ 6 ][ 3 ]
                 \    \    \    \   /    /    /    /
   stride 4   [ 7 ][ 2 ][13 ][ 3 ]          t0..t3 add element +4
                 \    \   /    /
   stride 2   [20 ][ 5 ]                    t0..t1 add element +2
                 \   /
   stride 1   [25 ]                         t0 adds element +1

   tile[0] = 25 = block's sum      -> one atomicAdd to the global total
```

```cpp
__global__ void sumKernel(const float *x, int n, float *total) {
    __shared__ float tile[256];                       // launch with 256 threads
    int tid = threadIdx.x;
    int i   = blockIdx.x * blockDim.x + tid;

    // 1. Load (grid-stride, so each thread may sum several elements first)
    float v = 0.0f;
    for (int k = i; k < n; k += blockDim.x * gridDim.x) v += x[k];
    tile[tid] = v;
    __syncthreads();

    // 2. Tree reduction in shared memory
    for (int stride = blockDim.x / 2; stride > 0; stride /= 2) {
        if (tid < stride) tile[tid] += tile[tid + stride];
        __syncthreads();                              // every round needs a barrier
    }

    // 3. One atomic per block
    if (tid == 0) atomicAdd(total, tile[0]);
}

// host: cudaMemset(d_total, 0, sizeof(float));  sumKernel<<<numSMs*4, 256>>>(d_x, n, d_total);
```

**Why this layout is fast**

```
   Active threads each round, stride halves:  t0 .. t(stride-1)

   stride 128:  [################################################ ]  warps 0-3 busy, 4-7 idle
   stride  64:  [########################                         ]  warps 0-1 busy
   stride  32:  [############                                     ]  warp 0 only

   Active threads are packed at the front, so whole warps go idle together
   (no divergence inside a warp) and tile[tid] / tile[tid+stride] reads are
   contiguous (no shared-memory bank conflicts).
```

Next level: the last 32 values can be summed with **warp shuffles** (`__shfl_down_sync`), which pass registers between threads in a warp without shared memory or barriers. Libraries like CUB (`cub::DeviceReduce::Sum`) ship fully tuned versions.

Note: floating-point addition in a different order can give slightly different results from a CPU loop. That is expected, not a bug.

## Step 8 — Worked example: matrix multiply, naive vs tiled

Matrix multiply (C = A × B) is the core of neural networks. The naive kernel is simple but re-reads the same data from slow global memory many times. The tiled kernel loads small tiles into shared memory once and reuses them, often several times faster.

**8a. Naive: one thread per output element**

```
   C[row][col] = sum over k of  A[row][k] * B[k][col]

          B (N x N)
          +---+---+---+---+
          |   | # |   |   |
          |   | # |   |   |     thread (row, col) reads
          |   | # |   |   |     one ROW of A  (N values)
          |   | # |   |   |     one COLUMN of B (N values)
          +---+---+---+---+
   A (N x N)          C (N x N)
   +---+---+---+---+  +---+---+---+---+
   | # | # | # | # |  |   | X |   |   |   X = C[row][col]
   +---+---+---+---+  +---+---+---+---+
   |   |   |   |   |  |   |   |   |   |
   +---+---+---+---+  +---+---+---+---+
```

```cpp
__global__ void matmulNaive(const float *A, const float *B, float *C, int N) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    if (row < N && col < N) {
        float sum = 0.0f;
        for (int k = 0; k < N; k++)
            sum += A[row * N + k] * B[k * N + col];   // 2 global reads per multiply-add
        C[row * N + col] = sum;
    }
}
```

Problem: every element of A is read N times (by every thread in its row), and the same for B. Global memory traffic dominates.

**8b. Tiled: load 16×16 tiles into shared memory, reuse them 16 times**

```
   Block computes one 16x16 tile of C. It walks along A's row-strip and
   B's column-strip one tile at a time:

         B:   [B0]          phase 0: load A0 + B0 into shared, multiply, accumulate
              [B1]          phase 1: load A1 + B1, multiply, accumulate
              [B2]          phase 2: ...
              [B3]

   A:  [A0][A1][A2][A3]     C:  [Ctile]  = A0*B0 + A1*B1 + A2*B2 + A3*B3

   Each value loaded from global memory is now used 16 times from shared memory
   -> global reads cut by ~16x
```

```cpp
#define TILE 16
__global__ void matmulTiled(const float *A, const float *B, float *C, int N) {
    __shared__ float As[TILE][TILE];
    __shared__ float Bs[TILE][TILE];
    int tx = threadIdx.x, ty = threadIdx.y;
    int row = blockIdx.y * TILE + ty;
    int col = blockIdx.x * TILE + tx;
    float sum = 0.0f;

    for (int t = 0; t < (N + TILE - 1) / TILE; t++) {
        // 1. each thread loads ONE element of each tile (coalesced)
        As[ty][tx] = (row < N && t*TILE + tx < N) ? A[row * N + t*TILE + tx] : 0.0f;
        Bs[ty][tx] = (col < N && t*TILE + ty < N) ? B[(t*TILE + ty) * N + col] : 0.0f;
        __syncthreads();                         // tiles fully loaded

        // 2. multiply the two tiles from fast shared memory
        for (int k = 0; k < TILE; k++)
            sum += As[ty][k] * Bs[k][tx];
        __syncthreads();                         // done before next overwrite
    }
    if (row < N && col < N) C[row * N + col] = sum;
}
// launch: dim3 block(TILE, TILE); dim3 grid((N+TILE-1)/TILE, (N+TILE-1)/TILE);
```

| Version | Global reads per output | Typical speed |
| --- | --- | --- |
| Naive | 2N | Baseline |
| Tiled (16×16) | about 2N / 16 | Several times faster |
| cuBLAS (`cublasSgemm`) | Heavily optimized, uses tensor cores | Fastest; use it in real code |

The lesson generalizes: **move data from slow memory to fast memory once, reuse it many times.** That idea drives almost every high-performance kernel, including FlashAttention.

## Step 9 — Performance checklist

Most slow kernels are slow for one of four reasons: uncoalesced memory access, warp divergence, shared-memory bank conflicts, or low occupancy. Check them in that order.

**9a. Coalesced global memory access (biggest win)**

A warp's 32 loads are merged into as few memory transactions as possible when neighbouring threads read neighbouring addresses.

```
   GOOD:  x[i]           t0  t1  t2  ... t31
                         |   |   |       |
                        [ 0][ 1][ 2] ... [31]       -> 1-4 transactions (128 bytes)

   BAD:   x[i * 32]      t0       t1        t2
                         |        |         |
                        [ 0] ... [32] ...  [64] ... -> up to 32 transactions

   BAD:   A[col * N + row] when threadIdx.x -> col   (walking down a column)
   FIX:   map threadIdx.x to the fastest-changing index, or transpose via shared memory
```

For arrays of structs, prefer **structure of arrays** (SoA): `x[], y[], z[]` instead of `struct {x,y,z} p[]`.

**9b. Warp divergence**

```
   if (threadIdx.x % 2) A(); else B();     // BAD: every warp runs A then B
   if (threadIdx.x / 32 % 2) A(); else B(); // OK: whole warps take one path
```

**9c. Shared-memory bank conflicts**

Shared memory has 32 banks, each 4 bytes wide. If several threads of a warp hit different addresses in the same bank, those accesses are serialized.

```
   bank:     0    1    2   ...  31    0    1  ...
   address: [0]  [1]  [2]  ... [31]  [32] [33] ...

   tile[threadIdx.x]        -> 32 threads, 32 different banks  = 1 cycle
   tile[threadIdx.x * 32]   -> 32 threads, ALL in bank 0       = 32 cycles

   Classic fix for 2D tiles: pad one column
   __shared__ float tile[32][32 + 1];   // column reads now spread across banks
```

**9d. Occupancy and launch shape** (see Step 4)

**Quick checklist**

- [ ] Global loads/stores coalesced (threadIdx.x on the contiguous index)?
- [ ] Data reused from shared memory or registers instead of re-read from global?
- [ ] No divergent branches inside warps on the hot path?
- [ ] Shared-memory accesses free of bank conflicts (padding where needed)?
- [ ] Block size a multiple of 32; occupancy not limited by registers or shared memory?
- [ ] Enough total threads to fill the GPU (thousands of blocks, or a grid-stride loop)?
- [ ] Atomics combined per block first?
- [ ] Used a library (cuBLAS, CUB, cuDNN, Thrust) where one exists?

## Step 10 — Error checking, debugging and profiling

Kernels fail silently unless you check. Wrap every CUDA call, check after every launch, and use the tools below when results look wrong or slow.

**10a. Error-checking macro (put this in every project)**

```cpp
#define CUDA_CHECK(call) do {                                         \
    cudaError_t e = (call);                                           \
    if (e != cudaSuccess) {                                           \
        fprintf(stderr, "CUDA error %s at %s:%d\n",                    \
                cudaGetErrorString(e), __FILE__, __LINE__);           \
        exit(1);                                                      \
    }                                                                 \
} while (0)

CUDA_CHECK(cudaMalloc(&d_x, bytes));
myKernel<<<grid, block>>>(d_x, n);
CUDA_CHECK(cudaGetLastError());        // bad launch config (e.g. 2048 threads/block)
CUDA_CHECK(cudaDeviceSynchronize());   // errors DURING the kernel (debug builds)
```

```
   Where each kind of error shows up:

   kernel<<<...>>>   --> config error?    --> cudaGetLastError()        right away
        |
        v  (runs async)
   illegal address, assert, ...           --> next sync / cudaMemcpy   later
```

**10b. Debugging tools**

| Tool | Use it for |
| --- | --- |
| `printf` inside a kernel | Quick checks; guard it, e.g. `if (i == 0)`, to avoid 1M lines |
| `assert(cond)` in device code | Stops the kernel with file/line when cond is false |
| `compute-sanitizer ./app` | Out-of-bounds and misaligned accesses, memory leaks (memcheck) |
| `compute-sanitizer --tool racecheck ./app` | Shared-memory data races (missing `__syncthreads`) |
| `cuda-gdb` | Step through kernels, inspect a specific thread/block |

Compile debug builds with `nvcc -G -g` (slow, device debug info) and release builds with `-O3 -lineinfo` (fast, source lines visible in profilers).

**10c. Profiling: find the bottleneck before optimizing**

```
   Nsight Systems  (nsys)  = the WHOLE program timeline
     "Is the GPU idle? Are copies or CPU the problem?"
       $ nsys profile -o report ./app

   Nsight Compute  (ncu)   = ONE kernel under a microscope
     "Why is THIS kernel slow? memory-bound or compute-bound?"
       $ ncu --set full -o kreport ./app
```

**Timing a kernel correctly with events**

```cpp
cudaEvent_t start, stop;
cudaEventCreate(&start); cudaEventCreate(&stop);

cudaEventRecord(start);
myKernel<<<grid, block>>>(d_x, n);
cudaEventRecord(stop);
cudaEventSynchronize(stop);                 // wait for the kernel

float ms; cudaEventElapsedTime(&ms, start, stop);
printf("kernel: %.3f ms, bandwidth: %.1f GB/s\n", ms, 2.0 * n * 4 / ms / 1e6);
```

Compare your achieved bandwidth with the GPU's peak (from its spec sheet). A simple element-wise kernel should reach a large share of peak; if it doesn't, look at coalescing first.

## Cheat sheet, pitfalls and self-check

```
  +-----------------------------------------------------------------------+
  |  CUDA KERNELS IN ONE PAGE                                             |
  +-----------------------------------------------------------------------+
  |  Declare   : __global__ void k(args)   (void, args by value)          |
  |  Helpers   : __device__ funcs;  __host__ __device__ for both          |
  |  Launch    : k<<<grid, block, sharedBytes, stream>>>(args)            |
  |  Size      : block = 128/256 (x32), grid = (n + block - 1) / block    |
  |  Limits    : <= 1024 threads/block, warp = 32                         |
  |  Index 1D  : i = blockIdx.x * blockDim.x + threadIdx.x; if (i < n)    |
  |  Index 2D  : col = ..x..,  row = ..y..,  idx = row * width + col      |
  |  Any n     : grid-stride loop  i += blockDim.x * gridDim.x            |
  |  Share     : __shared__ T buf[];  load -> __syncthreads() -> use      |
  |  Races     : atomicAdd / atomicCAS; combine per block first           |
  |  Patterns  : reduction (tree), tiling (load once, reuse many)         |
  |  Speed     : coalesce > avoid divergence > no bank conflicts > occ.   |
  |  Check     : cudaGetLastError + sync;  compute-sanitizer              |
  |  Profile   : nsys (whole app),  ncu (one kernel)                      |
  +-----------------------------------------------------------------------+
```

**Common pitfalls**

- Missing `if (i < n)` bounds check: out-of-bounds writes, random crashes.
- `__syncthreads()` inside a branch only some threads take: the block hangs.
- Forgetting `__syncthreads()` between writing and reading shared memory: silent wrong results.
- Passing a host pointer to a kernel: illegal address error at the next sync.
- Non-atomic updates to a shared counter: lost updates.
- `threadIdx.x` mapped to a row index of row-major data: uncoalesced, slow.
- Timing without synchronizing: measuring only the launch.

**Self-check**

- [ ] What 3 parts does almost every kernel body have?
- [ ] For `k<<<dim3(8,4), dim3(16,16)>>>`, how many threads run? (Answer: 32 blocks × 256 = 8,192)
- [ ] Write the grid-stride loop from memory. Why is it a good default?
- [ ] A kernel uses 64 registers per thread, 256 threads per block, on an SM with 65,536 registers. How many blocks fit? (Answer: 4)
- [ ] Why does the tiled matmul need two `__syncthreads()` per loop iteration?
- [ ] Show how two threads can lose an update to the same counter, and fix it.
- [ ] Why is `tile[threadIdx.x * 32]` slow in shared memory, and how does padding fix it?
- [ ] Which tool finds a missing barrier, and which finds an uncoalesced load?

**What to learn next**

1. Write and profile these kernels yourself with Nsight Compute.
2. Warp-level programming: `__shfl_down_sync`, cooperative groups.
3. Streams, events and CUDA Graphs.
4. Libraries: cuBLAS, cuDNN, CUB, Thrust.
5. Tensor cores and mixed precision (WMMA, CUTLASS).
6. AI kernels: fused softmax, LayerNorm, FlashAttention; Triton.
7. PyTorch custom CUDA extensions and `torch.compile`.
8. Multi-GPU with NCCL.
