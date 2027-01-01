# Image classification with VGG networks on CIFAR-10

Signal analysis coursework, completed in December 2026, with all experiments run again in January 2027. Two convolutional networks in Keras classify the 10 classes of CIFAR-10: a VGG-16 style network and the same network with residual connections in blocks 2 to 5.

## Contents
`vgg_cifar10_experiments.ipynb` runs the 14 training runs and keeps their curves and a final table:

- Choice of learning rate (0.01, 0.001 and 0.0001) for each network, with 10,000 images.
- Longer training and a 10 % reduction of the learning rate.
- Both networks trained with 1,000, 10,000 and 50,000 images.

The text and comments in the notebook are in Spanish.

## Results
Test accuracy with a learning rate of 0.01, the best for both networks. "Best epoch" is the one with the lowest validation loss.

| Training images | Plain: best epoch / last epoch | Residual: best epoch / last epoch |
|---|---|---|
| 1,000 (100 epochs) | 16.35 % / 10.00 % | 33.59 % / 35.09 % |
| 10,000 (40 epochs) | 54.52 % / 57.76 % | 50.35 % / 58.58 % |
| 50,000 (45 epochs) | 72.99 % / 77.73 % | 72.94 % / 78.67 % |

![Validation loss and accuracy of both networks with 50,000 images](images/comparison_50000.png)

*Both networks trained with 50,000 images: validation loss (left) and validation accuracy (right). "normal" is the plain network.*

- The residual network reaches its best epoch much sooner (epoch 6 against 23 with 50,000 images). With 10,000 and 50,000 images the accuracy of both is similar.
- With 1,000 images the plain network barely learns and ends at chance level.
- Reducing the learning rate by 10 % did not improve the result.

## Limitations
- Each configuration was trained only once, and results change between runs.
- The test set was also used for validation and to choose the learning rate and the best epoch, so these figures are optimistic.
- The networks overfit: training accuracy keeps rising after the validation loss stops improving.

## How to run
Open the notebook in Google Colab with a GPU and run all cells. It asks for access to Google Drive, where it saves each finished run so that it can resume if the session disconnects. CIFAR-10 is downloaded automatically by Keras.

Libraries: TensorFlow, Keras, NumPy, pandas, Matplotlib.
