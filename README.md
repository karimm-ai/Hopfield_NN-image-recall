**Dataset**

Fashion MNIST: https://www.kaggle.com/datasets/zalando-research/fashionmnist

* Grayscale images
* Image size: **28x28 pixels**
* Randomly sampled 109 images from the training set
* Convert sampled images into bipolar patterns (-1 and +1)

---

## Hopfield Neural Network

* Using the [neurodynex3](https://neuronaldynamics-exercises.readthedocs.io/en/latest/modules/neurodynex3.html) Python library, the network is implemented to memorize a subset of the **Fashion-MNIST** dataset and recover original images from noisy inputs
* Total neurons in the network: **784**
* The theoretical storage capacity of a classical Hopfield Network is approximately **0.138N**, thus a network with 784 neurons can reliably store around **109 patterns**. Accordingly, **109 randomly selected images** were stored in the network.

---

## Moderate Noise Recovery

A randomly selected stored image is corrupted by flipping **150 pixels** before being presented to the network.

The network is then allowed to evolve for **10 asynchronous update iterations**, and its convergence toward the original stored pattern is monitored.

---

## Severe Noise Recovery

The same experiment is repeated with **392 flipped pixels**, corresponding to **50% of the image**.

---

## Performance Metrics

* **Pixel similarity:** How many pixels where the network able to call correctly compared to the original image **(Matching Pixels / Total Pixels)**
* **Overlap**:  Measures the correlation between the recalled state and the stored pattern where **(Matching Pixels - Non-Matching Pixels) / Total Pixels**
    - **1.0** --> Perfect recall
    - **0.0** --> No correlation
    - **-1.0** --> Inverse pattern

* Results are visualized in the notebook

---

## How to run

1. Create a new Python environment & activate it (optional but recommended)
2. Run: 
```bash 
pip install -r requirements.txt
```
3. Run Notebook cells (for experimentation)

---

## Future Improvements

* Evaluating recall performance for different numbers of stored patterns.
* Using adaptive thresholding methods for binarization.

---

This project is for educational and research purposes.

---