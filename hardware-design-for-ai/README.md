# Hardware Design for AI: CUDA Kernel & Metrics Benchmark

Hardware-software co-design benchmark for gradient-boosted tree histogram construction, pairing custom Numba CUDA kernels with analytical hardware performance modeling over 10M-row workloads.

## Key Components
- **CUDA Histogram Kernel (`histogram_kernel`)**: Parallel GPU histogram aggregation kernel designed for tree-based split finding on large tabular arrays (`N_ROWS = 10_000_000`).
- **Hardware Metrics Calculator (`hardware_architectural_analysis`)**: Analytical model evaluating throughput, memory-bandwidth utilization, and compute efficiency across hardware design choices.
- **Benchmarking Pipeline (`run_assignment`)**: End-to-end timing and hardware metric comparison across CPU and GPU execution.

## Tech Stack
- Python, Numba CUDA, NumPy, Scikit-Learn

## How to Run
Open [`cuda_hardware_metrics_benchmark.ipynb`](./cuda_hardware_metrics_benchmark.ipynb) in a CUDA-enabled GPU environment and run all cells.
