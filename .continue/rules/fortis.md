
Project: Fortis, a local AI cybersecurity advisor (Python 3.14, FastAPI, llama-cpp-python, Windows 11).
Hardware: NVIDIA RTX 5080 16 GB, driver reports CUDA 13.4. CPU has no AVX-512.

Facts:
- llama-cpp-python is pinned to 0.3.36. 0.3.38 crashes with 0xc000001d on CPUs without AVX-512.
- GPU build: the 0.3.36-cu130 wheel. It needs cublas64_13.dll, cublasLt64_13.dll and cudart64_13.dll from the pip packages nvidia-cublas==13.0.2.14 and nvidia-cuda-runtime==13.0.96, copied into .venv\Lib\site-packages\llama_cpp\lib.
- PyTorch is the CPU-only build. Only llama.cpp uses the GPU.
- The file .llama-cuda-ok tells the app the llama.cpp build supports CUDA.

Rules: keep Windows PowerShell 5.1 compatibility. Don't invent command-line options; say if unsure. Return complete code for the section you change. Explain changes briefly afterwards.
Do not use non-ASCII characters (emoji, en dash, non-breaking hyphen).