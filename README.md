# Gradient Descent Workshop

This workshop explores how gradient descent trains a model by reducing prediction error. It starts with a simple mathematical example and then shows how to calculate gradients and update model parameters using PyTorch, TensorFlow, and Keras.

## Team Members

| Full Name | Student ID |
| --- | --- |
| Asangika Hettiarachchi | 7461502 |
| Preethi Vasudevan Nair | 9125985 |
| Arya Vinodbhai Patel | 9084843 |
| Alamir Ibrahim | 9104960 |

## Project Files

| File | Description |
| --- | --- |
| [GradientDescent_Workshop.ipynb](GradientDescent_Workshop.ipynb) | Completed notebook with code, explanations, training outputs, and reflection answers |
| [requirements.txt](requirements.txt) | Python packages needed to run the notebook |

## Workshop Activities

| Activity | What We Completed |
| --- | --- |
| **Guided examples** | Worked through gradient descent by hand, explored how learning rate affects convergence, and inspected gradients in PyTorch. |
| **Challenge A — PyTorch** | Used `loss.backward()` to calculate the gradient and manually updated the weight for a model that learns `y = 2x`. |
| **Challenge B — TensorFlow** | Used `tf.GradientTape()` to calculate gradients and update the weight and bias for `y = 2x + 1`. |
| **TensorFlow extension** | Added noise to the training data, trained with mini-batches using `tf.data.Dataset`, and plotted the loss across epochs. |
| **Challenge C1 — Keras `model.fit()`** | Trained a single-neuron model using stochastic gradient descent (SGD) and mean squared error (MSE). |
| **Challenge C2 — Keras custom loop** | Trained a neural network with a hidden layer and wrote out the prediction, loss, gradient calculation, and parameter update steps. |
| **Reflection** | Answered all 15 questions about gradient descent, backpropagation, learning rates, mini-batches, and framework differences. |

## Selected Results

| Experiment | Result |
| --- | --- |
| **PyTorch manual gradient descent** | Learned a weight of **1.9999996**, close to the target of **2**. |
| **TensorFlow mini-batch training** | Learned a weight of **2.0107** and a bias of **0.9634** from noisy data. |
| **Keras `model.fit()`** | Training MSE decreased from **39.120510** to **0.004626**. |
| **Keras custom training loop** | Training MSE decreased from **50.768467** to **0.000225**. |

The two Keras exercises used different model architectures. The reported MSE values show how closely each model fit the four training examples.

## How to Run the Notebook

1. Clone the repository and open the project folder in VS Code.

   ```powershell
   git clone https://github.com/AlamirConestoga/Gradient_Descent_Workshop.git
   cd Gradient_Descent_Workshop
   ```

2. Create a virtual environment and install the dependencies. These commands are for Windows PowerShell.

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Open `GradientDescent_Workshop.ipynb`.
4. Choose `.venv` from **Select Kernel**.
5. Select **Run All** to generate the training outputs and plots.

The notebook generates its training data, so no separate dataset download is required.

## What We Learned

The gradient tells us how the loss changes when the model parameters change. Gradient descent moves the parameters in the opposite direction of the gradient, and the learning rate controls the size of each step. Writing the training loops in PyTorch and TensorFlow made it easier to see when gradients were calculated and when the parameters changed. Keras `model.fit()` handled those steps with less code, while the Keras custom loop gave us direct control over each update.

## Reference

- [Instructor’s Gradient Descent Workshop](https://github.com/ProfEspinosaAIML/GradientDescent_Workshop)