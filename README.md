**University of Pennsylvania, CIS 5650: GPU Programming and Architecture,
Project 1 - Flocking**

* Zhiyao Luo
  * [LinkedIn](https://www.linkedin.com/in/leoluozy)
* Tested on: Windows 11 Education, i7-12700 32GB, NVIDIA T1000 4GB (CETS Virtual Lab)

![Boids flocking animation](images/boids.gif)

![Boids flocking screenshot](images/boids.png)

## Overview

This project simulates flocking on the GPU with CUDA. Each boid follows three rules:
cohesion, separation, and alignment. Color shows the direction of travel, so a flock
moving together has one color. There are three versions of the neighbor search:

* **Naive:** every boid checks every other boid.
* **Scattered uniform grid:** boids are sorted by grid cell, so each boid only checks
  nearby cells. Positions and velocities are still read through an index array.
* **Coherent uniform grid:** positions and velocities are also reordered to match the
  sorted cells, so neighbor data is contiguous and needs no index lookup.

## Performance Analysis

### Methodology

* Release build, V-sync off.
* FPS was read from the window title. Most configurations were measured once, so small
  differences should be read with caution. Where I took two readings (coherent at 5k,
  10k, and 100k, and scattered at 100k), I report the average.
* With visualization off, the program still maps and unmaps the OpenGL buffers each
  frame, so the FPS includes some overhead beyond the simulation kernels.
* Unless noted: no visualization, block size 128, cell width 10 (8 cells checked).

### Number of boids

![FPS vs boid count](images/fps_boids.png)

FPS without visualization:

| Boids | Naive | Scattered | Coherent |
|---|---:|---:|---:|
| 5k | 884.2 | 2375 | 2461 |
| 10k | 297.7 | 1965.3 | 2503 |
| 20k | 79.0 | 1301.1 | 2252.3 |
| 50k | 14.1 | 386.1 | 1311.1 |
| 100k | 3.5 | 102.9 | 778.7 |

FPS with visualization:

| Boids | Naive | Scattered | Coherent |
|---|---:|---:|---:|
| 5k | 704.2 | 1348.4 | 1415.6 |
| 20k | 77.6 | 865.8 | 1242.4 |
| 100k | 3.6 | 97.5 | 620.7 |

**How does changing the number of boids affect performance?**

* **Naive:** the work is O(N²). Going from 50k to 100k boids drops the FPS from 14.1
  to 3.5, about 4x slower for 2x the boids.
* **Scattered grid:** much faster than naive, because each boid only checks nearby
  cells. The scene volume is fixed, so more boids also means more boids per cell. From
  50k to 100k it slows down about 3.8x.
* **Coherent grid:** nearly flat up to 20k boids, probably because fixed per-frame
  costs (the window loop, buffer mapping, sorting) dominate. From 50k to 100k it only
  slows down about 1.7x.
* **Visualization:** for the coherent grid, drawing adds roughly 0.3-0.4 ms per frame,
  so it matters most when the simulation itself is fast.

### Block size

![FPS vs block size](images/fps_blocksize.png)

Measured with 50k boids.

**How does changing the block count and block size affect performance?**

Each boid uses one thread, so the block count is N / blockSize, rounded up. With 50k
boids, going from a block size of 32 to 256 reduces the count from 1,563 to 196. A
block size of 32 was about 10% slower for naive and 13% slower for coherent, while 64
and above were about the same. A likely reason is that a Turing SM holds at most 16
blocks, so 16 x 32 = 512 threads fill only half of its 1024 thread slots. The
scattered grid changed by only about 5%, which is close to noise. My guess is that
memory access limits it instead. I did not profile either explanation.

### Coherent vs. scattered grid

**Did the coherent uniform grid improve performance? Was this expected?**

Yes, and the gain grows with the number of boids: no clear difference at 5k, 3.4x
faster at 50k, and 7.6x faster at 100k. Reordering adds an extra pass, but boids in
the same cell become contiguous in memory. This removes the index lookup and makes
better use of the cache.

This was not what I expected at first. I thought the extra reordering pass would add
overhead and cancel out the benefit. In practice, each boid is copied only once per
step, but its data is read many times by its neighbors, so making those reads faster
saves much more than the copy costs. At 5k boids there are few neighbors to read, so
the two versions perform about the same.

### Cell width: 8 vs. 27 cells

![FPS vs cell width](images/fps_cellwidth.png)

| Boids | Scattered, 8 cells | Scattered, 27 cells | Coherent, 8 cells | Coherent, 27 cells |
|---|---:|---:|---:|---:|
| 5k | 2375 | 2502.1 | 2461 | 2407.4 |
| 10k | 1965.3 | 2192.2 | 2503 | 2558.6 |
| 20k | 1301.1 | 1170.7 | 2252.3 | 1609.2 |
| 50k | 386.1 | 393.8 | 1311.1 | 1421.1 |
| 100k | 102.9 | 99.5 | 778.7 | 1129.7 |

**Did changing cell width and checking 27 vs. 8 neighboring cells affect performance?**

Yes, but the effect depends on the number of boids. Cell width and cell count change
together: with search radius R = 5, a cell width of 2R needs 8 cells, while a cell
width of R needs 27 cells to avoid missing neighbors.

* **Benefit of smaller cells:** 27 cells of width R cover 27R³, while 8 cells of width
  2R cover 64R³. If boids were spread evenly, that would mean about 58% fewer
  candidates to check. The real saving depends on how tightly they cluster.
* **Cost of smaller cells:** each boid does more cell lookups, and the grid grows from
  22³ to 42³ cells, which all have to be reset every step.

For the coherent grid, 27 cells made little difference at 5k-10k, was 29% slower at
20k, and was 45% faster at 100k. The gain at 100k fits the smaller search volume. The
drop at 20k may mean the extra lookups cost more than they save, but I did not profile
it, and this does not explain why 10k was unaffected. Timing each kernel and the sort
separately would show where the extra time goes. The scattered grid also dropped at
20k (10%), but showed no clear gain at 50k or 100k.

### Limitations

Each frame runs one simulation step, so a faster version has run more steps by the time
I read its FPS. Its flocks may be more clustered, so the comparison is not perfectly
even. Measuring after a fixed number of steps would be fairer.

## Conclusion

The uniform grid greatly reduced the cost of neighbor search, and making the boid data
contiguous improved it further. At 50k boids, the coherent grid ran at 1311 FPS compared
with 14.1 FPS for the naive version, about 93x faster. Block size had a small effect
from 64 up, while the best cell width depended on the number of boids.
