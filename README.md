# Image classification with VGG networks on CIFAR-10

Signal analysis coursework, completed in December 2026. Two convolutional networks in Keras classify the 10 classes of CIFAR-10: a VGG-style network and the same network with residual connections.

## Contents

| File | What it does |
|---|---|
| `01_vgg_plain.ipynb` | VGG-style network without residual connections. |
| `02_vgg_residual.ipynb` | The same network with a residual connection in blocks 2 to 5. |
| `load_data.py` | Loads CIFAR-10 and keeps the requested number of training images. |

The comments in the notebooks are in Spanish.

## Results
Both networks were trained with 50,000 images for 45 epochs (SGD with momentum 0.9, learning rate 0.01, batch size 64).

| Network | Test accuracy |
|---|---|
| Without residual connections | 79.10 % |
| With residual connections | 80.57 % |

## Limitations
- Each network was trained only once, so a difference of 1.47 points does not show that the residual network is always better.
- Both overfit: the residual network ends with 99.7 % accuracy on the training set.
- The test set was also used to follow the training, as there is no separate validation set.

## How to run
Open the notebooks in Google Colab or Jupyter with a GPU, with `load_data.py` in the same folder. CIFAR-10 is downloaded automatically by Keras.

Libraries: TensorFlow, Keras, NumPy, pandas, Matplotlib.
