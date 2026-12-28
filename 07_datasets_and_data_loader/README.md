# Flower photos with a custom Dataset

A PyTorch `Dataset` written by hand for 3,670 photos of 5 flowers, loaded in batches with `DataLoader` and used to train a simple neural network.

**What is inside**

- `MyDataset`: opens one photo when it is asked for, resizes it to 128x128 and returns it as a tensor with its label
- A split into 2,936 training and 734 validation photos, with the same share of each flower in both
- A network with three linear layers, a training loop, and a confusion matrix

## How I thought it through

Before writing the code, I talked the problem through with Claude, asking for hints instead of solutions. These are the questions I had and where I ended up.

**If I list all the files first, why do I need a Dataset class?**
Because the lists hold paths, not photos. Listing 3,670 paths is quick. The photos are opened later, one by one, in `__getitem__`.

**How do folder names become labels?**
My first idea was to number the folders from 1. Cross-entropy needs labels that start at 0, and the folder order has to be the same every time, so I sort the names first.

**How do I split the data?**
My first idea was one long list, with training photos first and validation photos after them. But the photos are grouped by flower, so validation would have got only the last flowers. My next idea was to split inside each folder. That is a stratified split, and `train_test_split` does it with `stratify`.

**Should the class know if it is the training or validation set?**
My first version had a `split` parameter and used lists from outside the class. Now the class just receives its own photos and labels. It is shorter, and it works for any set.

**When do I resize the photos?**
They all have different sizes, so they cannot go into one batch as they are. Resizing everything at the start would take long, so each photo is resized when it is loaded.

**Why use batches for validation, if nothing is learned there?**
For memory and speed. The two sets do not need the same number of batches.

**A bug I almost missed**
`__getitem__` returned `self.y[0]` instead of `self.y[index]`, so every photo got the first label. There was no error, and my test looked fine because I only checked photo 0.

## Result

The model gets 46% of the validation photos right. Always answering "dandelion", the biggest class, would give 24%.

| Flower | Found |
| --- | --- |
| Sunflowers | 70% |
| Tulips | 59% |
| Dandelion | 53% |
| Roses | 29% |
| Daisy | 14% |

The most common mistake is calling a rose a tulip: 67 of 128 roses. I had the same doubt myself when the first photo I plotted was labelled as roses and looked like tulips to me.

**Limits**

- The model starts to memorise early: training loss keeps falling, but validation loss stops improving after the second epoch.
- Flattening a photo loses its 2D layout. Next I want to try random flips, dropout and convolutional layers.

The code is mine, except the confusion matrix cell, which Claude wrote.

**To run it**, put the `flower_photos` folder in `data/`, with only the 5 flower folders inside (remove `LICENSE.txt`). The photos are not in this repository.

Code: [main.ipynb](main.ipynb). Assignment: [task.md](task.md). My notes: [notes.md](notes.md).
