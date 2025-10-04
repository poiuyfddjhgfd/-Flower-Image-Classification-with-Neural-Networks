🌸 Flower Image Classification with Neural Networks
This project demonstrates how to build and train a neural network to classify images of five different flower types using TensorFlow and Keras.

📋 Project Overview
Objective: Create a neural network model that can classify images into 5 flower categories

Dataset: Flower photos from Google Cloud Storage (gs://cloud-ml-data/img/flower_photos/)

Image Size: 16×16 pixels, 3 color channels (RGB)

Flower Types: ["daisy", "dandelion", "roses", "sunflower", "tulip"]

Environment: Google Colab with GPU acceleration (T4)

🛠 Technical Implementation
Data Pipeline
Images are loaded from CSV files containing file paths and labels

Automatic label mapping from flower names to integers using tf.lookup.StaticHashTable

Batch processing with 64 images per batch

Prefetching for optimized performance

Model Architecture
python
model = keras.Sequential([
    keras.layers.Flatten(input_shape=(16, 16, 3)),  # Input layer
    keras.layers.Dense(128, activation='relu'),     # Hidden layer
    keras.layers.Dense(5, activation='softmax')     # Output layer
])
Training Configuration
Optimizer: Adam

Loss Function: Sparse Categorical Crossentropy

Metrics: Accuracy

Epochs: 10

Batch Size: 64

📊 Training Results
Performance Metrics
Training Accuracy: Improved from 63% to 77%

Validation Accuracy: Stabilized around 60-64%

Training Loss: Decreased consistently

Validation Loss: Showed some fluctuation

Key Observations
Model shows signs of overfitting (training accuracy > validation accuracy)

Simple architecture limits maximum performance

Small image size (16×16) may be restricting feature learning

🎯 Model Predictions
The notebook includes visualization of model predictions on validation images, showing both correct and incorrect classifications with confidence scores.

🚀 How to Run
Open the notebook in Google Colab

Ensure GPU runtime is enabled (Runtime → Change runtime type → T4 GPU)

Execute all cells sequentially

Monitor training progress and view results

💡 Potential Improvements
Architecture: Use Convolutional Neural Networks (CNNs) for better image recognition

Data Augmentation: Apply rotations, flips, and brightness adjustments

Image Size: Increase resolution to 32×32 or 64×64 pixels

Regularization: Add dropout layers or L2 regularization

Training: Implement early stopping and learning rate scheduling

Transfer Learning: Use pre-trained models like MobileNet or ResNet

📈 Conclusion
This project successfully demonstrates a basic neural network for flower classification. While the model achieves reasonable performance, there is significant room for improvement through more advanced architectures and training techniques commonly used in computer vision tasks.

The code provides a solid foundation for understanding image classification workflows with TensorFlow and can be extended for more complex computer vision applications.

