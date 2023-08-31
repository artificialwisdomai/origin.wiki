# Overview

- [Comparing long-range context attention](https://github.com/google-research/long-range-arena)
- [NVIDIA CUDA Performance](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html#understand-perf)
- [NVIDIA Matrix Multiplication Background User's Guide
](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html)
- [NVIDIA GPU Performance Background User's Guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html)
- [Guide](https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html)
- [CUDA](https://pytorch.org/docs/stable/notes/cuda.html)


## CUDA Threading Model:

[1] GPU Performance Background User's Guide

## Inference

- Knowledge Distillation
  - [Pytorch](https://github.com/pytorch/vision/blob/master/torchvision/models/distillation.py)
  - [Arxiv](https://arxiv.org/abs/1503.02531)
- Transfer Learning
  - [Pytorch](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)
  - [Pytroch](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html#load-data)
- Batch Normalization
  - [Pytorch](https://pytorch.org/docs/stable/nn.html#batchnorm)
- Attention
  - [einsum](https://theaisummer.com/einsum-attention/)
  - [Linformer](https://github.com/tatp22/linformer-pytorch)
  - [Linformer](https://paperswithcode.com/paper/linformer-self-attention-with-linear)
- Deterministic approximations using unsupervised domain adaptation
  - [Arxiv - paper may be coming]
  - [Arxiv](https://arxiv.org/abs/2212.07585)
- Asynchronous inferencing / preemption
  - [Reddit](https://www.reddit.com/r/rust/comments/m1083p/processing_a_batch_of_requests_for_deep_learning/
)
  - [Medium](https://medium.com/@ngoodger_7766/fast-gpu-based-pytorch-model-serving-in-100-lines-of-python-9ad3ebd0a1d9)

- Property Distillation
- Geometry Distillation
  - [Arxiv](https://arxiv.org/abs/1905.04538)
- Future
  - [ACM](https://dl.acm.org/doi/abs/10.1145/3373376.3378514)
  - [Arxiv](https://arxiv.org/abs/2303.07669) 
  - [Arxiv](https://arxiv.org/abs/2303.07666)
  - [Arxiv](https://arxiv.org/abs/1711.08683)
  - [ACM](https://dl.acm.org/doi/abs/10.1145/3297858.3304014)
  - [Arxiv: Bridge Sampling](https://arxiv.org/abs/1707.07971)
  - [Google Scolar](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=4Zw1PJ8AAAAJ&cstart=20&pagesize=80&citation_for_view=4Zw1PJ8AAAAJ:9ZlFYXVOiuMC)

# Measurement

To improve performance, you need to prove it.

## Tools

Currently, our recommendation is to use `Kineto` to profile `Pytorch` based ML/AI implementations, `Tensorboard` to analyze performance with visualization, and the `tensorboard profiler plugin` as integration glue. `Kineto` profiles `CUDA` and `CPU` well enough. `perf` is superior, although i am unaware of any `perf` integration with `CUDA` or `PyTorch`.

- [Holistic trace analysis - looks very well done, a must to eval](https://hta.readthedocs.io/en/latest/)
- [Perf is always exceptional and improves, like a fine wine, with age](https://en.wikipedia.org/wiki/Perf_(Linux))
- [TensorBoard Visualization](https://www.tensorflow.org/tensorboard/get_started)
- [Pytorch Tensorboard profiler](https://github.com/pytorch/tutorials/blob/main/intermediate_source/tensorboard_profiler_tutorial.py#L38)
- [Pytorch Profiler](https://github.com/pytorch/pytorch/blob/main/torch/profiler/profiler.py#L94)

## Profile requirements.txt

```
ubuntu@20230828-gpudev:~/profile$ cat requirements.txt
tensorboard
torch_tb_profiler
vllm
tensorboard-plugin-profile
--extra-index-url https://download.pytorch.org/whl/nightly/cu118
torch
```

## Results
