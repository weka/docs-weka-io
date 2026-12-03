---
description: >-
  Review the throughput that GDS and the standard WEKA client path reached with
  a KubeVirt VM in one test setup.
---

# GDS performance results

The results are from the setup in [.](./ "mention"): one H100 GPU and one ConnectX-7 NIC passed through to a KubeVirt VM, with the WEKA client using four cores. Your results depend on the hardware, the cluster load, and the PCIe topology.

## Test modes

The tests ran in the same VM, on the same mount, with the same files.

| Mode                        | Data path                                                                                                                          |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| A: GDS                      | `gdsio -x 0` with the default `/etc/cufile.json` (compatibility mode off). The NIC transfers data directly to the GPU.             |
| B: WEKA POSIX to RAM to GPU | `gdsio -x 0` with `CUFILE_ENV_PATH_JSON=/etc/cufile-compat.json`. The WEKA client copies data to host memory, and then to the GPU. |
| C: CPU only                 | `gdsio -x 1`. The WEKA client copies data to host memory only.                                                                     |

## Test parameters

* I/O sizes: 4K, 64K, 1M, and 16M. Sequential write, and then read. 16 threads, one file per thread.
* Data per thread: 128 MB for 4K, 512 MB for 64K, and 2 GB for 1M and 16M. Each point is a single pass.
* Each point ran three times. The tables show the median.
* Cold reads: files are written in one pass, then `sync` and `echo 3 > /proc/sys/vm/drop_caches` run before every read pass.

## Results (median, GiB/s)

**Writes**

| I/O size | A: GDS | B: WEKA POSIX to RAM to GPU | C: CPU only |
| -------- | ------ | --------------------------- | ----------- |
| 4K       | 0.15   | 0.16                        | 0.22        |
| 64K      | 2.09   | 2.00                        | 2.25        |
| 1M       | 10.1   | 7.9                         | 8.1         |
| 16M      | 11.8   | 7.1                         | 7.5         |

**Reads (cold)**

| I/O size | A: GDS | B: WEKA POSIX to RAM to GPU | C: CPU only |
| -------- | ------ | --------------------------- | ----------- |
| 4K       | 0.15   | 0.13                        | 0.15        |
| 64K      | 2.01   | 1.88                        | 2.12        |
| 1M       | 12.9   | 17.9                        | 19.7        |
| 16M      | 13.8   | 34.4                        | 38.0        |

GDS writes reached 1.27 times the throughput of mode B at 1M and 1.67 times at 16M, with lower latency and lower CPU use. GDS reads stayed at about 13 GiB/s, and the other modes reached 34 to 38 GiB/s at 16M.

**Related topics**

[configure-and-verify-dgs.md](configure-and-verify-dgs.md "mention")
