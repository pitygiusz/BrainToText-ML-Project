# BrainToText

This project explores the intersection of computational neuroscience and deep learning to decode complex neural activity into text. It aims to develop advanced Brain-Computer Interfaces (BCIs) that restore communication for individuals with speech impairments.

More details about the project are available on Kaggle's [Brain-to-text '25](https://www.kaggle.com/competitions/brain-to-text-25) competition website.


# Goal

The primary goal was to develop a deep learning model that accurately maps high-dimensional neural signals to text sequences. By addressing the inherent noise in biological data, the project seeks to minimize the **Word Error Rate (WER)** and improve decoding stability.

## Key Features
- **Hybrid CNN-LSTM Architecture**: Combines Convolutional Neural Networks for feature extraction with BiLSTMs to capture the temporal and linguistic context of speech.

- **Neural SpecAugment**: Implements random time and feature masking during training to improve model generalization and prevent overfitting on small datasets.

- **CTC Decoding**: Utilizes Connectionist Temporal Classification loss to map asynchronous neural signals to character sequences without requiring manual time-alignment.

- **Adaptive Normalization**: Features dynamic Z-score preprocessing to handle fluctuations in signal intensity across different recording sessions.

## Note & Contribution
Base solution was copied with edits from [this notebook](https://www.kaggle.com/code/moshiurrahman00/bci-18-11-2025-s-t3-1) by Moshiur0000.

The notebook is designed to run in Kaggle's virtual environment, its runtime is over 2h on GPU T4 x2. 

Ready-to-run notebook is available [as a Kaggle project here](https://www.kaggle.com/code/piotrjurczyk/brain-to-text-baseline).


This project was developed by a 3-person team as a part of university coursework.
