# MRI Reconstruction, Denoising & Segmentation on GPU

End-to-end GPU-accelerated medical imaging pipeline implemented with custom Numba CUDA kernels for synthetic scanner-noise simulation, reconstruction, edge-preserving denoising, and segmentation.

## Key Components
- **Synthetic Data & Noise Simulation**: Loads sample MRI scans (`get_mri_image`) and applies simulated scanner noise (`simulate_scanner_noise`).
- **CUDA Processing Kernels**:
  - `reconstruction_kernel` — Parallel image reconstruction on GPU.
  - `bilateral_filter_gpu` — Edge-preserving spatial/range bilateral denoising kernel.
  - `normalize_kernel` — GPU intensity normalization.
  - `segmentation_kernel` — Parallel region segmentation over denoised MRI slices.

## Tech Stack
- Python, Numba CUDA, NumPy, Scikit-Image, Matplotlib

## How to Run
Open [`mri_gpu_pipeline.ipynb`](./mri_gpu_pipeline.ipynb) in a CUDA-enabled GPU environment and execute cells sequentially.
