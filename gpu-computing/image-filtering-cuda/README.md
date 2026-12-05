# Image Filtering & GPU Acceleration (CUDA / Numba)

Performance benchmarking study comparing sequential CPU 2D image convolution against parallel CUDA GPU kernel execution implemented with Numba.

## Key Components
- **System Diagnostics (`print_system_details`)**: Inspects host CPU, Python environment, and CUDA device capabilities.
- **CPU Baseline (`cpu_convolution`, `run_cpu_version`)**: Reference 2D convolution filtering over image arrays.
- **CUDA Kernel (`gpu_convolution_kernel`, `run_gpu_version`)**: Thread-indexed GPU convolution kernel measuring speedup and memory-transfer overhead against the CPU baseline.

## Tech Stack
- Python, Numba CUDA, NumPy, Scikit-Image, Pillow

## How to Run
Open [`image_filtering_cuda.ipynb`](./image_filtering_cuda.ipynb) in a CUDA-enabled environment (e.g., Google Colab GPU runtime) and run cells sequentially.
