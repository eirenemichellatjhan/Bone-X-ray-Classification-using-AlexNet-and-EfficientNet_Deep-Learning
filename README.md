# Bone-X-ray-Classification-using-AlexNet-and-EfficientNet_Deep-Learning

This project focused on classifying bone X-ray images into five categories: Normal, Doubtful, Mild, Moderate, and Severe osteoarthritis. The dataset consisted of labeled medical images, aiming to automate diagnosis through deep learning.

**Tools**: Python, TensorFlow, Keras, NumPy, Matplotlib, Scikit-learn

**Approach**: Built and compared multiple CNN architectures: Baseline AlexNet, Modified AlexNet (BatchNorm + Dropout + Adam), and EfficientNet. Hyperparameter tuning was applied (optimizer, dropout rate, and learning rate). Models were evaluated using accuracy and loss.

**Results**: The EfficientNet model achieved the best accuracy at 25.6%, outperforming the AlexNet variants (≈20%). However, class imbalance led to bias toward “Moderate” and “Severe” categories.

**Key Insight**: Architectural improvements and fine-tuning didn’t guarantee better performance. Future improvement should focus on balancing classes and improving feature representation rather than deeper models.
