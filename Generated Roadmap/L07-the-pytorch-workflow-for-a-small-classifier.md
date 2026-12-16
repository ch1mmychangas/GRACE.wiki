---
key: L07
title: "Learn: the PyTorch workflow for a small classifier (dataset, model, training loop, save)"
parent: T05
labels: learning, track:ai, start-now
blocked_by:
---
**Feeds:** {{T05}} Landmark model | **Can start:** now

### Why this matters
Our model is small and its inputs are numbers, not images. You need the core of PyTorch, not the computer-vision extras.

### Questions to answer (read with these open)
- [ ] If one sample is 21 landmarks x 3 values, what tensor shape is a batch of 32?
- [ ] How does a custom `Dataset` turn rows of a CSV into (features, label) pairs? What do `__len__` and `__getitem__` do?
- [ ] What does an `nn.Module` with a few `nn.Linear` layers look like, and where does the forward pass live?
- [ ] What does `CrossEntropyLoss` expect as labels, and why shouldn't the model apply softmax before it?
- [ ] What changes between training and evaluation (`model.train()`, `model.eval()`, `torch.no_grad()`)?
- [ ] What's the difference between saving a `state_dict` and saving the whole model?

### Where to look
| Resource | Read | Pull out |
|---|---|---|
| [Tensors](https://docs.pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html) | Skim | Shapes, dtypes, converting to and from numpy |
| [Datasets & DataLoaders](https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html) | The custom `Dataset` section | The three methods a Dataset needs; batching |
| [Build the Neural Network](https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html) | Whole page | `nn.Module`, `nn.Linear`, `forward` |
| [Optimizing Model Parameters](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html) | The full train/test loop at the end | The loop you'll reuse |
| [Save and Load the Model](https://docs.pytorch.org/tutorials/beginner/basics/saveloadrun_tutorial.html) | Whole page | `state_dict` vs the whole model |

### Skip for now
Transforms (image-specific), autograd internals, FashionMNIST and TorchVision details, GPU setup.

### Try it (throwaway)
Record a tiny CSV of two gestures yourself and train on it, just to watch the loop run.

### Done when
- [ ] Answers posted as a comment here.
