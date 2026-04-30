# Fashion-MNIST Clothing Classification
Pattern Recognition Course — Milestone 2

Classifies 28×28 clothing images into 10 categories using a CNN.

## Dataset
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) — 70,000 images, 10 classes, auto-downloaded by Keras.

## Results

| Model | Val Accuracy |
|-------|-------------|
| Majority Class | 10.0% |
| k-NN (k=5) | 85.4% |
| CNN | 92.7% |

## Files

```
├── fashion_mnist_pipeline.py        # Main script
├── requirements.txt                 # Dependencies
├── training_log.csv                 # Per-epoch metrics
├── notebooks/
│   └── Fashion_MNIST_Pipeline.ipynb
├── plots/
│   ├── training_curves.png
│   ├── confusion_matrix.png
│   └── model_comparison.png
└── checkpoints/
    └── best_model.keras             # Auto-generated on run
```

## How to Run

```bash
pip install -r requirements.txt
python fashion_mnist_pipeline.py
```

## Model Architecture

```
Conv2D(32) → MaxPool → Conv2D(64) → MaxPool → Dropout(0.25)
→ Flatten → Dense(128) → Dropout(0.5) → Dense(10, softmax)
```
