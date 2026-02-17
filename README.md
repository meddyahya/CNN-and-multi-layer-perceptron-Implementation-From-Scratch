# Urban Sound Classification using Neural Networks & CNN

This project implements **Multi-Layer Perceptron (MLP)** and **Convolutional Neural Network (CNN)** architectures for urban sound classification. The models are trained on Mel-Spectrogram representations of audio signals and evaluated across multiple architectural and hyperparameter configurations.

## Dataset

UrbanSound8K Dataset:

https://www.kaggle.com/datasets/chrisfilo/urbansound8k

- 8732 labeled audio clips
- 10 sound classes:
  - air conditioner
  - car horn
  - children playing
  - dog bark
  - drilling
  - engine idling
  - gun shot
  - jackhammer
  - siren
  - street music

The dataset is split into:
- 80% Training
- 20% Testing

---

## Feature Extraction

Raw audio signals are converted into **Mel-Spectrogram representations** before training.

## Implemented Models

### Multi-Layer Neural Network (MLP)
- One or more hidden layers
- Forward & backward propagation implemented
- Gradient descent optimization
- Numerical gradient checking
- Learning rate decay

### Convolutional Neural Network (CNN)
- 1 or 2 convolutional layers
- 1 or 2 fully connected layers
- Activation functions (ReLU, Sigmoid, etc.)
- Cross-entropy loss
- Learning rate scheduling
- Model saving for test-time evaluation

## Training Details

- Mini-batch Gradient Descent
- Learning rates tested: 0.005 – 0.02
- Batch sizes tested: 16 – 128
- Loss curve visualization
- Training vs Testing comparison
- Parameter size comparison (MLP vs CNN)

## Evaluation

Models are evaluated using:

- Accuracy
- Training/Test Loss curves
- Parameter size comparison
- Architectural comparison (MLP vs CNN)

Experiments analyze:
- Effect of learning rate
- Effect of batch size
- Effect of network depth
- Effect of convolutional layers
- Overfitting behavior

## Key Insights

- CNN outperforms classical MLP in feature extraction tasks.
- Learning rate significantly affects convergence speed.
- Deeper networks improve accuracy but increase risk of overfitting.
- Spectrogram representation is highly effective for audio classification.

---

## License

This project is for educational and research purposes.
