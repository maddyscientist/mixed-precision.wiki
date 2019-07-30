# Mixed Precision on GPUs Wiki #

Not much to report here for now.  Just a collection of references and papers about mixed-precision algorithms and reduced precision functionality on GPUs.

## Tensor Cores for matrix multiplication ##

[CUTLASS repository](https://github.com/NVIDIA/cutlass): CUTLASS is best described as CUB for GEMMs, a collection of C++ primitives that can be used to generate arbitrary GEMM-like operations.  Most up to date presentation / slides about CUTLASS is [here](https://developer.nvidia.com/gtc/2019/video/S9593).

[Extreme Signal-Processing Performance Using Tensor Cores Astronomical Imaging on GPUs](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9306-extreme-signal-processing-performance-using-tensor-cores-and-astronomical-imaging-on-gpus.pdf): using tensor cores to accelerate radio astronomy signal processing, which is essentially a batch CHERK operation.

## Mixed-Precision Dense Linear Solvers ## 

[Mixed Precision Methods](https://www.sciencesmaths-paris.fr/upload/Contenu/HM2012/07-dongarra_part2.pdf): overview of mixed precision in dense linear solvers by Dongarra.

[Harnessing GPU Tensor Cores for Fast FP16 Arithmetic to Speed up Mixed-Precision Iterative Refinement Solvers](http://www.netlib.org/utk/people/JackDongarra/PAPERS/haidar_fp16_sc18.pdf): this is UTK's paper regarding the acceleration of LU solvers using tensor cores.  See also a recorded presentation [here](http://on-demand.gputechconf.com/supercomputing/2018/video/sc1826-harnessing-tensor-cores-fp16-arithmetic-accelerate-linear-solvers-hpc-scientific-applications.html).

[Investigating Half Precision Arithmetic to Accelerate Dense Linear System Solvers](https://www.icl.utk.edu/files/publications/2017/icl-utk-985-2017.pdf): this is the prior work done by UTK, primarily on Pascal, prior to tensor cores.

## Mixed-Precision Sparse Linear Solvers ##

[Mixed precision pipelined CG algorithm by Strzodka and Gödekke](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.71.1466&rep=rep1&type=pdf): a variation of this algorithm is used [QUDA](http://lattice.github.io/quda).

[Solving Lattice QCD systems of equations using mixed precision solvers on GPUs](https://arxiv.org/abs/0911.3191).  This is the first QUDA paper, outlining the use of _reliable updates_ to improve mixed-precision solver stability.

[Pushing Memory Bandwidth Limitations Through Efficient Implementations of Block-Krylov Space Solvers on GPUs](https://arxiv.org/abs/1710.09745): this is the block CG solver user in QUDA, demonstrating the use of mixed-precision block CG in action.  At present a mixed double-single algorithm is stable, but double-half is not.

[Lattice QCD with Tensor cores](https://developer.nvidia.com/gtc/2019/video/S9330): work done by Jiqun Tu to accelerate the CG solver with a block preconditioner using tensor cores.  Example of shifting balance between communication and computation.

[A fast scalable implicit solver for nonlinear time-evolution earthquake city problem on low-ordered unstructured finite elements with artificial intelligence and transprecision computing](https://dl.acm.org/citation.cfm?id=3291722): a mixed-precision solver using FP16-FP21-FP32-FP64 computing resulting in a large speedup on Summit.

## Non-solver Algorithms with Tensor cores ##

[Accelerating 2D FFT: Exploit GPU Tensor Cores through Mixed-Precision](https://sc18.supercomputing.org/proceedings/src_poster/poster_files/spost111s2-file2.pdf): SC18 poster describing using tensor cores to accelerate the 2-d FFT.

[Accelerating Reduction and Scan Using Tensor Core Units](https://arxiv.org/abs/1811.09736): paper utilizing the tensor core unit to accelerate reduction and scan operations.

[Accelerating High-Resolution Weather Models with Deep-Learning Hardware](https://dl.acm.org/citation.cfm?doid=3324989.3325711): paper presented at PASC 2019 on whether low-precision tensor cores can be used for accelerating Legendre transforms in weather models.

## Implementing Mixed-Precision Algorithms in CUDA ##

[Volta & Turing: Architecture and Performance optimization](https://developer.nvidia.com/gtc/2019/video/S9234): presentation by Guillaume Guillaume Thomas-Collignon on Volta and Turing optimization.  Includes examples of where and how to use half precision can benefit (from a roofline perspective).

[Programming Tensor Cores](https://developer.nvidia.com/gtc/2019/video/S9593): second half of the CUTENSOR talk at GTC, which describes the low-level interface to the tensor cores introduced with CUDA 10.1

[NVIDIA Tensor Core Programmability, Performance & Precision](https://arxiv.org/abs/1803.04014): paper from KTH and ORNL regarding the programmability and precision of tensor cores.  Using CUDA 9.0, so a bit out of date.

[NVIDIA block post about programming tensor cores](https://devblogs.nvidia.com/programming-tensor-cores-cuda-9)

## Tensor Cores in General ##

[NVIDIA blog post about using tensor cores for scientific computing](https://devblogs.nvidia.com/tensor-cores-mixed-precision-scientific-computing)

[NVIDIA blog post about Volta architecture](https://devblogs.nvidia.com/inside-volta)

[NVIDIA white paper about Turing](https://www.nvidia.com/content/dam/en-zz/Solutions/design-visualization/technologies/turing-architecture/NVIDIA-Turing-Architecture-Whitepaper.pdf)

## Precision Studies ##

[ADAPT: algorithmic differentiation applied to floating-point precision tuning](https://dl.acm.org/citation.cfm?id=3291720)

## Floating Point and Real Number Representation ## 

[Leveraging the bfloat16 Artificial Intelligence Datatype For Higher-Precision Computations](https://arxiv.org/pdf/1904.06376.pdf)