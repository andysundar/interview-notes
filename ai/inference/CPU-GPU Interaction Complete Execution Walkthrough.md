# CPU-GPU Interaction: Complete Execution Walkthrough

Nov 22, 2026 · @Anindya Bandopadhyay

The CPU is the boss and the GPU is the worker. The CPU never runs GPU code itself: it writes commands into a queue in memory, rings a "doorbell" on the GPU, and the GPU pulls the commands and data across PCIe on its own. These notes follow one CUDA program from launch to exit in 10 steps.

```
  THE WHOLE JOURNEY (one CUDA program, start to finish)

   CPU side                                        GPU side
   --------                                        --------
   [1] ./app starts
   [2] first CUDA call  ---> driver creates CONTEXT ---> GPU state set up
   [3] cudaMalloc       ---> driver maps VRAM pages ---> space reserved in VRAM
   [4] cudaMemcpy H->D  ---> copy cmd queued  ======> COPY ENGINE pulls data (DMA)
   [5] kernel<<<>>>     ---> launch cmd queued -----> FRONT END reads command
         (CPU returns at once,                          |
          keeps working)                                v
                                                   WORK DISTRIBUTOR sends blocks
                                                        |
                                                        v
                                                   SMs run warps of 32 threads
                                                        |
   [6] cudaMemcpy D->H  ---> waits for kernel  <------ done: writes a FENCE value
                        <====== COPY ENGINE pushes results back (DMA)
   [7] cudaFree / exit  ---> driver releases memory and context
```

Note on depth: the CUDA API calls and the overall flow are documented by NVIDIA. Lower-level details (command-buffer layout, doorbell registers, unit names) are simplified here and vary by GPU generation.

## Step 1 — Hardware layout: who is connected to what

The CPU and GPU are separate chips with separate memories, joined by the PCIe bus. Every byte that moves between them crosses that bus, which is far slower than either memory on its own.

```
  +---------------------------+                 +------------------------------------+
  |        CPU PACKAGE        |                 |            GPU CARD                |
  |                           |                 |                                    |
  |  +------+ +------+        |                 |  +----------------------------+    |
  |  |Core 0| |Core 1| ...    |                 |  |  HOST INTERFACE / FRONT END|    |
  |  +------+ +------+        |                 |  |  (reads command queues)    |    |
  |  +---------------------+  |                 |  +-------------+--------------+    |
  |  | Memory controller   |  |                 |                |                   |
  |  +----------+----------+  |                 |  +-------------v--------------+    |
  |             |             |                 |  | WORK DISTRIBUTOR           |    |
  |  +----------+----------+  |    PCIe bus     |  +--+-------+-------+-------+-+    |
  |  | PCIe root complex   |<=================>|     |       |       |       |      |
  |  +---------------------+  |  ~32-64 GB/s    |  +--v-+  +--v-+  +--v-+  +--v-+    |
  +-------------|-------------+  each way       |  | SM |  | SM |  | SM |  | SM | ...|
                |               (Gen4/Gen5 x16) |  +----+  +----+  +----+  +----+    |
  +-------------v-------------+                 |  +------------+  +-------------+   |
  |  SYSTEM RAM (host memory) |                 |  | COPY ENGINE|  | L2 cache    |   |
  |  DDR4/DDR5, ~50-100 GB/s  |                 |  | (DMA unit) |  +------+------+   |
  |  holds: your arrays,      |                 |  +------------+         |          |
  |  command buffers, driver  |                 |  +----------------------v-----+    |
  +---------------------------+                 |  | VRAM (GDDR6/HBM)           |    |
                                                |  | ~0.5-3+ TB/s               |    |
                                                |  +----------------------------+    |
                                                +------------------------------------+
```

| Part | Job in the interaction |
| --- | --- |
| CPU cores | Run your program, the CUDA runtime and the driver |
| System RAM | Holds host arrays and the command buffers the GPU reads |
| PCIe bus | The only road between host and device memory |
| Host interface / front end | Fetches and decodes commands the CPU queued |
| Copy engine | Dedicated DMA unit that moves data across PCIe without SM help |
| Work distributor | Hands thread blocks to SMs |
| SMs | Run the kernel's threads |
| VRAM | GPU's own fast memory where `cudaMalloc` data lives |

Key numbers to remember: VRAM bandwidth is roughly 10-50x faster than PCIe. That gap is why CUDA programs try to copy once and compute a lot. Figures are approximate and vary by system.

## Step 2 — Software stack: the layers a CUDA call passes through

Your code never talks to the GPU directly. Each CUDA call goes down a stack of software layers, and only the bottom layer touches the hardware.

```
  USER SPACE (your process)
  +--------------------------------------------------------------+
  |  Your application          vecAdd<<<4096,256>>>(...)         |
  |        |                   cudaMemcpy(...)                    |
  |        v                                                     |
  |  CUDA Runtime API          libcudart   (cuda*  functions)    |
  |        |                   - easy API, implicit context      |
  |        v                                                     |
  |  CUDA Driver API           libcuda.so / nvcuda.dll (cu*)     |
  |        |                   - contexts, modules, streams      |
  |        |                   - BUILDS COMMANDS in memory       |
  +--------|-----------------------------------------------------+
           |  system calls (ioctl) only for setup work:
           |  allocate memory, create context/queues, map pages
  KERNEL SPACE (OS)
  +--------v-----------------------------------------------------+
  |  NVIDIA kernel-mode driver  (nvidia.ko / nvlddmkm.sys)       |
  |   - owns the PCIe device, GPU page tables, interrupts        |
  +--------|-----------------------------------------------------+
           |  MMIO register writes + DMA over PCIe
  HARDWARE v
  +--------------------------------------------------------------+
  |  GPU: front end -> work distributor -> SMs, copy engines     |
  +--------------------------------------------------------------+
```

The important design trick: **the hot path skips the OS.** After setup, the user-space driver writes launch and copy commands straight into a queue the GPU can read, then pokes a mapped doorbell register. No system call is needed per launch, which keeps a kernel launch to a few microseconds.

```
  Setup (slow, rare)          :  app -> runtime -> driver -> ioctl -> kernel driver -> GPU
  Launch / copy (fast, often) :  app -> runtime -> driver -> [queue in memory] + doorbell -> GPU
```

## Step 3 — Program start: compile, load, create the context

Before any GPU work runs, three things happen: `nvcc` splits your code at build time, the GPU code is packed inside the executable, and the first CUDA call at run time creates a **context**.

**3a. Build time: nvcc splits the source**

```
                         vec_add.cu
                             |
                        +----v----+
                        |  nvcc   |
                        +----+----+
              +--------------+---------------+
              |                              |
     host code (main, cudaMemcpy)     device code (__global__ vecAdd)
              |                              |
     host compiler (gcc / MSVC)        +-----+------+
              |                        |            |
              |                      PTX         SASS / cubin
              |                  (virtual ISA,  (real machine code
              |                   JIT-able)      for e.g. sm_89)
              |                        |            |
              |                        +--> FATBINARY <--+
              |                               |
              +-----------> linked into ONE executable  (./vec_add)
```

The launch line `vecAdd<<<blocks, threads>>>(...)` is rewritten by `nvcc` into ordinary C++ calls to the runtime (a launch function that receives the kernel handle, grid size, block size and argument pointers).

**3b. Run time: the first CUDA call creates the context**

The CUDA runtime initializes lazily. The first real CUDA call (often `cudaMalloc`, or `cudaFree(0)` used as a warm-up) pays the setup cost, which can take tens to hundreds of milliseconds.

```
  first CUDA call
        |
        v
  1. Driver opens the GPU device (via the kernel-mode driver)
  2. Creates a CONTEXT = the GPU-side "process":
        +--------------------------------------------+
        | own GPU virtual address space (page tables)|
        | command queues (channels) for this process |
        | loaded modules (kernels)                   |
        | streams, events, memory allocations        |
        +--------------------------------------------+
  3. Loads the fatbinary's device code into GPU memory:
        matching SASS found?  --> load it directly
        only PTX?             --> JIT-compile to SASS (slow first run, then cached)
  4. Context is now "current" for this CPU thread
```

Tips: time your program only after a warm-up call, or the context creation cost pollutes the measurement. With lazy module loading in recent CUDA versions, some kernels are loaded only at their first launch.

## Step 4 — GPU memory allocation (cudaMalloc)

`cudaMalloc` reserves space in VRAM and returns a **GPU virtual address**. The CPU gets a number it can pass around, but it cannot read or write through that pointer.

```
  CPU:  float *d_a;
        cudaMalloc(&d_a, 4 MB);
              |
              v
  CUDA driver (user space)
    - checks its own pool of already-reserved VRAM
    - if not enough: asks kernel driver (ioctl) for more
              |
              v
  Kernel-mode driver
    - picks free physical VRAM pages
    - writes GPU PAGE TABLE entries:   GPU virtual addr -> VRAM physical page
              |
              v
  Result:  d_a = 0x7f3a_0000_0000   (a GPU virtual address)


        GPU virtual address space              Physical VRAM
        +-----------------------+              +-----------+
  d_a ->| page 0                |------------->| frame 812 |
        | page 1                |------------->| frame 813 |
        | page 2                |------------->| frame 2041|   (need not be
        | ...                   |              | ...       |    contiguous)
        +-----------------------+              +-----------+
               translated by the GPU's own MMU on every access
```

The pointer types, side by side:

| Pointer | Comes from | CPU can dereference? | Kernel can dereference? |
| --- | --- | --- | --- |
| `h_a` | `malloc` / `new` | Yes | No (unless Unified/HMM) |
| `d_a` | `cudaMalloc` | No | Yes |
| `h_pinned` | `cudaMallocHost` | Yes | Yes, but slowly over PCIe (zero-copy) |
| `m_a` | `cudaMallocManaged` | Yes | Yes (pages migrate, see Step 10) |

Unified Virtual Addressing (UVA) on 64-bit systems gives host and device allocations non-overlapping addresses in one address space. That lets `cudaMemcpy(..., cudaMemcpyDefault)` work out the copy direction from the pointer values alone.

Performance note: `cudaMalloc` and `cudaFree` can be slow and may synchronize the device. Allocate once and reuse buffers, or use the stream-ordered allocator `cudaMallocAsync`.

## Step 5 — Host to device copy: how data crosses PCIe

The copy is done by the GPU's **copy engine** using DMA (Direct Memory Access): it reads host RAM over PCIe by itself while the CPU does nothing per byte. DMA requires **pinned** (page-locked) host memory, because the OS must not move or swap those pages mid-transfer.

**Case A: pageable memory (normal `malloc`) — two hops**

```
  HOST RAM                                                     GPU VRAM
  +-------------+   (1) CPU memcpy    +-------------------+          +---------+
  | h_a         | ------------------> | pinned STAGING    |   (2)    |  d_a    |
  | (pageable,  |   chunk by chunk    | buffer (driver-   | =======> |         |
  |  may swap)  |                     | owned, locked)    |   DMA by |         |
  +-------------+                     +-------------------+   copy   +---------+
                                                              engine
  The CPU is busy doing step (1), and cudaMemcpy returns only when done.
```

**Case B: pinned memory (`cudaMallocHost` / `cudaHostAlloc`) — one hop**

```
  HOST RAM                                         GPU VRAM
  +----------------------+                         +---------+
  | h_pinned             |   DMA by copy engine    |  d_a    |
  | (page-locked, the    | ======================> |         |
  |  GPU knows its       |   over PCIe             |         |
  |  physical address)   |                         |         |
  +----------------------+                         +---------+
  Faster (often close to full PCIe speed), and it can run ASYNC with cudaMemcpyAsync.
```

What happens step by step inside `cudaMemcpy(d_a, h_a, bytes, cudaMemcpyHostToDevice)`:

1. The runtime checks the pointers (UVA tells it h\_a is host, d\_a is device).
2. If h\_a is pageable, the driver copies a chunk into its pinned staging buffer.
3. The driver writes a **copy command** (source address, destination address, size) into the stream's command queue.
4. It rings the GPU's doorbell (see Step 6 for the doorbell).
5. The copy engine fetches the command and performs the DMA over PCIe.
6. Steps 2-5 repeat chunk by chunk until all bytes are across.
7. Because plain `cudaMemcpy` is synchronous, the CPU waits until the copy completes, then returns.

|  | Pageable (`malloc`) | Pinned (`cudaMallocHost`) |
| --- | --- | --- |
| Hops | 2 (RAM → staging → VRAM) | 1 (RAM → VRAM) |
| Speed | Lower | Close to PCIe peak |
| Async with `cudaMemcpyAsync` | Effectively no | Yes, overlaps with kernels |
| Downside | None | Locks RAM; too much hurts the OS |

## Step 6 — Kernel launch: from `<<<>>>` to the GPU

A kernel launch is just a small message: "run kernel X with this grid, this block size and these arguments." The CPU writes that message into a ring buffer and rings a doorbell. It then **returns immediately**; the launch is asynchronous.

```
  CPU THREAD                                  SYSTEM RAM (shared view)
  ----------                                  ------------------------
  vecAdd<<<4096,256>>>(d_a,d_b,d_c,N)
        |
        v
  (1) Runtime packs the launch:
        kernel function address in VRAM
        grid = (4096,1,1)  block = (256,1,1)
        shared memory size, stream
        arguments: d_a, d_b, d_c, N  ------>  [ parameter buffer ]
        |
        v
  (2) Driver appends a LAUNCH COMMAND ---->  COMMAND RING BUFFER (per stream/channel)
                                             +-----+-----+-----+-----+-----+-----+
                                             |copy |copy |LAUNCH|     |     |     |
                                             | H2D | H2D |vecAdd|     |     |     |
                                             +-----+-----+-----+-----+-----+-----+
                                               ^GET (GPU reads)      ^PUT (CPU writes)
        |
        v
  (3) Driver updates PUT and writes the DOORBELL
      (a memory-mapped GPU register, reached over PCIe)
        |                                          GPU
        |   "new work up to PUT"  ---------->  +----------------------------+
        |                                      | HOST INTERFACE / FRONT END |
        v                                      | (4) DMA-reads commands from|
  (5) cudaLaunchKernel RETURNS                 |     GET up to PUT          |
      (a few microseconds total)               | (4b) decodes LAUNCH, loads  |
      CPU continues with next line             |     params into constant   |
                                               |     memory                 |
                                               +-------------+--------------+
                                                             |
                                                             v
                                                     WORK DISTRIBUTOR (Step 7)
```

Step by step:

1. **Pack:** the runtime collects the kernel handle, grid/block sizes and copies of the argument values.
2. **Queue:** the user-space driver writes a launch command into the stream's command buffer in memory. No system call is needed.
3. **Doorbell:** the driver advances the PUT pointer and writes to a doorbell register mapped into the process. This tells the GPU new commands are waiting.
4. **Fetch:** the GPU front end reads commands from GET to PUT by DMA across PCIe.
5. **Return:** the CPU is already back in your code. Errors in the launch configuration show up via `cudaGetLastError()`; errors during execution show up at the next synchronizing call.

Why order is kept: commands in one stream are processed in queue order. So "copy H2D, then launch" in the same stream guarantees the kernel sees the copied data, without the CPU waiting in between.

## Step 7 — Inside the GPU: blocks to SMs, warps to cores

Once the front end decodes the launch, the **work distributor** (NVIDIA calls it the GigaThread engine) hands thread blocks to SMs that have free room. Each SM splits its blocks into warps of 32 threads and its warp schedulers issue instructions every cycle.

```
  LAUNCH: grid of 4096 blocks x 256 threads
                     |
                     v
  +-------------------------------------------------------------+
  | WORK DISTRIBUTOR                                            |
  |  pending: B0 B1 B2 B3 B4 B5 B6 B7 ... B4095                 |
  |  rule: give a block to any SM with enough free              |
  |        registers, shared memory and thread slots            |
  +------+--------------+--------------+--------------+---------+
         |              |              |              |
         v              v              v              v
     +-------+      +-------+      +-------+      +-------+
     | SM 0  |      | SM 1  |      | SM 2  |      | SM 3  |   ... (dozens to 100+ SMs)
     |B0 B4  |      |B1 B5  |      |B2 B6  |      |B3 B7  |
     +-------+      +-------+      +-------+      +-------+
     when a block finishes, the SM gets the next pending block


  ZOOM INTO ONE SM
  +--------------------------------------------------------------+
  |  SM 0                                                        |
  |  Block B0 (256 threads) = 8 warps:  W0 W1 W2 W3 W4 W5 W6 W7  |
  |                                                              |
  |  +--------------+  +--------------+  (4 sub-partitions,     |
  |  | Warp sched 0 |  | Warp sched 1 |   each issues for one    |
  |  +------+-------+  +------+-------+   ready warp per cycle)  |
  |         v                 v                                  |
  |  [ INT/FP32 cores ] [ Tensor cores ] [ Load/Store units ]   |
  |  [ Register file (huge, split among threads)             ]   |
  |  [ Shared memory / L1 cache                              ]   |
  +--------------------------------------------------------------+
                    |  loads/stores
                    v
            L2 cache  <-->  VRAM (d_a, d_b, d_c)
```

What each thread actually does for `c[i] = a[i] + b[i]`:

1. Read built-ins `blockIdx`, `blockDim`, `threadIdx` and compute `i`.
2. Read arguments (`d_a`, `N`, ...) from constant memory where the launch placed them.
3. Load `a[i]` and `b[i]` from VRAM (through L2/L1). This takes hundreds of cycles.
4. While this warp waits, the scheduler switches to another ready warp at zero cost. This is **latency hiding**.
5. Add, then store `c[i]` back to VRAM.
6. When all warps of a block finish, the block retires and frees its SM resources.

The CPU is not involved at all here. It may be running other code, or waiting in a sync call (Step 8).

## Step 8 — Completion: how the CPU learns the GPU is done

The GPU signals completion by writing a counter value (a **fence** or semaphore) to memory the CPU can see, and optionally raising an interrupt. The CPU either keeps checking that value (polling) or sleeps until the interrupt wakes it.

```
  GPU                                              HOST RAM
  ---                                              --------
  last block of vecAdd finishes
        |
        v
  front end processes the next command in the queue:
  "SEMAPHORE RELEASE: write value 42 to address X"  ------>  [ fence @X = 42 ]
        |                                                          ^
        +-- (optional) raise INTERRUPT --> OS --> driver           |
                                                                   |
  CPU in cudaDeviceSynchronize() / cudaStreamSynchronize()         |
        |                                                          |
        +-- "is fence >= 42 yet?" -------------------------------- +
                 no  -> spin / yield / sleep, then check again
                 yes -> return to your code
```

The ways the CPU can wait (set with `cudaSetDeviceFlags`):

| Flag | How the CPU waits | Latency | CPU cost |
| --- | --- | --- | --- |
| `cudaDeviceScheduleSpin` | Busy-loops reading the fence | Lowest | Burns one core at 100% |
| `cudaDeviceScheduleYield` | Checks, then yields the core to other threads | Low | Moderate |
| `cudaDeviceScheduleBlockingSync` | Sleeps until the GPU interrupt wakes it | Higher | Near zero |
| `cudaDeviceScheduleAuto` (default) | Driver picks, based on cores vs active GPU contexts | Varies | Varies |

The sync calls, from widest to narrowest:

- `cudaDeviceSynchronize()` — wait for all work on the device.
- `cudaStreamSynchronize(s)` — wait for one stream.
- `cudaEventSynchronize(e)` — wait until one recorded point is reached. `cudaEventQuery(e)` checks without blocking.
- Implicit: a plain `cudaMemcpy` waits for earlier work in its stream before copying.

This is also when **kernel errors appear**: an illegal memory access inside the kernel is reported by the sync call (or the next CUDA call), not by the launch.

## Step 9 — Copy results back and clean up

The device-to-host copy is the mirror of Step 5, with one extra rule: it waits for the kernel first, because it sits after the kernel in the same stream.

```
  CPU: cudaMemcpy(h_c, d_c, bytes, cudaMemcpyDeviceToHost);

  Command queue (default stream), processed in order by the GPU:
  +---------+---------+---------+------------------+
  | copy    | copy    | LAUNCH  | copy D->H        |
  | H2D a   | H2D b   | vecAdd  | d_c -> h_c       |
  +---------+---------+---------+------------------+
     done      done      running   waits for vecAdd
                                   to finish first

  GPU VRAM                                      HOST RAM
  +---------+    DMA by copy engine             +-------------------+   CPU memcpy   +------+
  |  d_c    | ================================> | pinned staging    | -------------> | h_c  |
  +---------+    over PCIe                      | (if h_c pageable) |                +------+

  CPU blocks inside cudaMemcpy until h_c holds the final data, then continues.
```

Cleanup, in reverse order of setup:

```
  cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);
     -> driver unmaps GPU page-table entries, returns VRAM to its pool
        (cudaFree waits for any pending work that might still use the memory)

  free(h_a); ...            -> normal host memory freed
  cudaFreeHost(h_pinned);   -> pinned pages unlocked, given back to the OS

  program exits (or cudaDeviceReset())
     -> context destroyed: queues, modules, page tables released
     -> GPU is free for other processes
```

Tip: always check the return value of the final `cudaMemcpy` or sync. If the kernel crashed, this is usually where you find out.

## Step 10 — Going faster: streams, overlap and Unified Memory

**10a. Streams: keep CPU, copy engines and SMs busy at once**

A stream is an ordered queue of GPU work. Work in different streams can run at the same time, so one chunk can be copying while another is computing. This needs pinned host memory and `cudaMemcpyAsync`.

```
  ONE STREAM (serial):
  time -->
  Copy H2D : [==== all ====]
  Kernel   :                [==== all ====]
  Copy D2H :                               [==== all ====]

  FOUR STREAMS (data split into 4 chunks, pipelined):
  time -->
  Copy H2D : [ c0 ][ c1 ][ c2 ][ c3 ]
  Kernel   :       [ k0 ][ k1 ][ k2 ][ k3 ]
  Copy D2H :             [ d0 ][ d1 ][ d2 ][ d3 ]
                                              ^ finishes much earlier
  (GPUs with 2+ copy engines can do H2D and D2H at the same moment)
```

```cpp
for (int s = 0; s < 4; s++) {
    int off = s * chunk;
    cudaMemcpyAsync(d_a+off, h_a+off, chunkBytes, cudaMemcpyHostToDevice, stream[s]);
    vecAdd<<<blocks, threads, 0, stream[s]>>>(d_a+off, d_b+off, d_c+off, chunk);
    cudaMemcpyAsync(h_c+off, d_c+off, chunkBytes, cudaMemcpyDeviceToHost, stream[s]);
}
cudaDeviceSynchronize();   // CPU was free to do other work until here
```

While the GPU works through these queues, the CPU is free for other tasks: preparing the next batch, I/O, and so on. That CPU/GPU overlap is the real goal of asynchronous CUDA.

**10b. Unified Memory: one pointer, pages move on demand**

`cudaMallocManaged` returns a pointer valid on both CPU and GPU. There is no explicit `cudaMemcpy`; the driver migrates pages when a page fault happens (on Pascal and newer GPUs, on Linux).

```
  float *m; cudaMallocManaged(&m, bytes);

  (1) CPU writes m[0..N]      -> pages live in HOST RAM
  (2) kernel touches m[i]     -> GPU PAGE FAULT
                                  |
                                  v
                          driver migrates the page  HOST RAM ===> VRAM
                          over PCIe, GPU retries the access
  (3) CPU reads m[0] again    -> CPU page fault, page moves back VRAM ===> HOST RAM

  Easier code, but many small faults are slow. Fix:
  cudaMemPrefetchAsync(m, bytes, deviceId, stream);   // move pages in bulk, ahead of time
```

| Approach | Who moves data | Best for |
| --- | --- | --- |
| `cudaMalloc` + `cudaMemcpy` | You, explicitly | Maximum control and speed |
| Pinned + streams + `cudaMemcpyAsync` | You, overlapped | High-throughput pipelines |
| `cudaMallocManaged` | Driver, on page fault | Fast prototyping, complex data structures |

## Worked example — Loading an AI model onto the GPU

Loading a model is the same CPU-GPU dance at a bigger scale: the weights travel disk → host RAM → PCIe → VRAM, then every inference is a stream of kernel launches. The example uses PyTorch with a 7-billion-parameter language model in FP16 (2 bytes per parameter).

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

name = "some-org/some-7b-model"                     # any 7B causal LM
tok   = AutoTokenizer.from_pretrained(name)

# (A) weights: disk -> host RAM
model = AutoModelForCausalLM.from_pretrained(name, torch_dtype=torch.float16)

# (B) host RAM -> VRAM
model = model.to("cuda")
model.eval()

# (C) one inference
inputs = tok("What is CUDA?", return_tensors="pt").to("cuda")
with torch.no_grad():
    out = model.generate(**inputs, max_new_tokens=20)

# (D) result back to CPU
print(tok.decode(out[0].cpu()))
```

**First, the memory math**

```latex
7 \times 10^9 \text{ params} \times 2 \text{ bytes} \approx 14 \text{ GB of weights}
```

The GPU needs those 14 GB plus room for activations, the KV cache and the CUDA context (a few hundred MB). So a 7B FP16 model needs roughly a 16 GB+ GPU. At about 25 GB/s real PCIe speed, just moving the weights takes over half a second; reading them from disk is usually slower.

**Phase A — Disk to host RAM (CPU only, no GPU yet)**

```
  SSD / NVMe                           HOST RAM
  +-------------------------+          +-------------------------------+
  | model.safetensors       |  read /  | Python objects: model graph   |
  |  (14 GB of weights)     | =======> | CPU tensors: 14 GB of weights |
  +-------------------------+  mmap    +-------------------------------+
  GPU: idle, untouched.  No CUDA context exists yet.
```

**Phase B — `model.to("cuda")`: the big transfer (maps to Steps 3, 4, 5)**

```
  model.to("cuda")
     |
     |  first CUDA use in the process
     +--> [Step 3] driver creates CONTEXT, loads PyTorch's GPU kernels
     |
     |  for each of ~hundreds of weight tensors (q_proj, k_proj, mlp, ...):
     +--> [Step 4] PyTorch CACHING ALLOCATOR
     |        - grabs a large block with cudaMalloc once
     |        - hands out slices for each tensor (avoids slow cudaMalloc calls)
     |
     +--> [Step 5] cudaMemcpy H2D for that tensor
              HOST RAM (pageable) -> pinned staging -> PCIe -> copy engine -> VRAM

  After:   VRAM  [ctx ~0.5 GB][ weights 14 GB ...................... ][ free ]
           Host RAM copy can now be freed by Python
```

Check it from outside with `nvidia-smi`, or inside with `torch.cuda.memory_allocated()`.

**Phase C — Inference: thousands of small launches (maps to Steps 6, 7)**

```
  inputs.to("cuda")   -> tiny H2D copy (a few token IDs, bytes not GB)

  model.generate(...)  for each new token:
     CPU (Python)                               GPU
     ------------                               ---
     embedding    -> launch ----------------->  [embed kernel]
     layer 1 attn -> launch matmul (cuBLAS) -->  [GEMM on tensor cores]
                  -> launch softmax -------->    [softmax kernel]
     layer 1 mlp  -> launch GEMM, activation ->  [kernels...]
     ... x 32 layers ...                         (weights already in VRAM,
     lm_head      -> launch ----------------->    read at TB/s)
     pick token   -> needs result on CPU  <----  small D2H copy  = SYNC point

  Roughly hundreds of kernel launches per token. Each launch is async (Step 6),
  so the CPU queues ahead while the GPU runs. The "pick next token" check
  forces a sync each step (Step 8).
```

**Phase D — Result back (maps to Step 9)**

`out[0].cpu()` is a tiny D2H copy of token IDs. It waits for all queued GPU work in the stream before copying, just like Step 9.

**What this example teaches**

| Observation | Why (CPU-GPU interaction) | Common fix |
| --- | --- | --- |
| First `.to("cuda")` is slow | Context creation + kernel loading (Step 3) | Warm up once; keep the process alive (model server) |
| Loading 14 GB takes seconds | Disk read + PCIe transfer (Step 5) | Faster storage; load straight to GPU with `device_map="cuda"`; pinned memory |
| Weights copied once, reused forever | VRAM is 10-50x faster than PCIe (Step 1) | Never move weights back and forth per request |
| Small models are "CPU bound" | Launch overhead of many tiny kernels (Step 6) | CUDA Graphs (`torch.compile(mode="reduce-overhead")`), kernel fusion, batching |
| Out-of-memory error | Weights + KV cache + context exceed VRAM (Step 4) | FP16 → INT8/INT4 quantization, smaller batch, multi-GPU split |
| Timings look too fast | Launches return before work finishes (Step 6) | `torch.cuda.synchronize()` before stopping the timer |

Try it: run `nsys profile python load_model.py`. The timeline shows the long H2D copy block during `.to("cuda")`, then dense rows of short kernels for each generated token.

## Full timeline, cheat sheet and self-check

**The complete execution on one timeline** (simple synchronous program, default stream):

```
 time ----------------------------------------------------------------------------------->

 CPU     |init|ctx+load|malloc|memcpy H2D|launch|..wait(sync)..|memcpy D2H|free|exit|
         |    |  (slow |      | (CPU busy|(us)  | spin/sleep   | (waits,  |    |    |
         |    |  once) |      |  staging)|      | on fence     |  stages) |    |    |
                                   |        |                       ^
 PCIe    |                     [== H2D ==]  |door-               [== D2H ==]
                                            |bell
 Copy                              [ DMA ]  |                    [ DMA ]
 engine                                     v
 Front                                    [fetch+decode]
 end                                           |
 SMs                                           [==== vecAdd blocks/warps ====]
                                                                              |
 Fence                                                               [write value]
```

**Cheat sheet**

```
  +---------------------------------------------------------------------+
  |  CPU-GPU INTERACTION IN ONE PAGE                                    |
  +---------------------------------------------------------------------+
  |  Link       : PCIe (slow) between host RAM and VRAM (fast)          |
  |  Stack      : app -> cudart -> libcuda -> kernel driver -> GPU      |
  |  Setup path : ioctl system calls (context, memory, queues)          |
  |  Hot path   : command written to ring buffer + doorbell, no syscall |
  |  Context    : GPU "process" - address space, queues, modules        |
  |  cudaMalloc : VRAM pages + GPU page-table entries -> device pointer |
  |  Copy       : copy engine DMA; pageable = 2 hops, pinned = 1 hop    |
  |  Launch     : async, ~microseconds; params + grid in a command      |
  |  Execution  : front end -> work distributor -> SMs -> warps of 32   |
  |  Completion : GPU writes fence value (+ optional interrupt)         |
  |  Wait modes : spin | yield | blocking sync                          |
  |  Errors     : launch config -> cudaGetLastError; runtime -> at sync |
  |  Overlap    : pinned memory + streams + cudaMemcpyAsync             |
  |  Unified    : cudaMallocManaged, pages migrate on fault; prefetch   |
  +---------------------------------------------------------------------+
```

**Common misconceptions**

- "The CPU sends the data during the launch." No: only a small command is sent; data must already be in VRAM (or reachable via Unified/zero-copy memory).
- "`kernel<<<>>>` waits for the kernel to finish." No: it returns in microseconds. Timing it without a sync measures nothing useful.
- "Each launch is a system call." No: launches go through a user-space command queue and a doorbell write.
- "`cudaMemcpy` from `malloc` memory is as fast as it gets." No: pinned memory skips the staging copy.

**Self-check**

- [ ] Name the 5 software layers a CUDA call passes through.
- [ ] Why does the first CUDA call take much longer than later ones?
- [ ] What is a doorbell, and why does it let launches skip the OS?
- [ ] Why does pageable memory need a staging buffer for DMA?
- [ ] Which hardware unit assigns thread blocks to SMs?
- [ ] How does the CPU learn a kernel finished? Name the three main wait modes.
- [ ] Draw the 4-stream pipeline and explain why it finishes sooner.
- [ ] What triggers a page migration with `cudaMallocManaged`, and how do you avoid many small ones?

Go deeper: run your program under **Nsight Systems** (`nsys profile ./vec_add`) to see this exact CPU / copy-engine / kernel timeline drawn from your own run.
