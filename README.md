# Brain tumor classification from MRI images

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Krish26-st/AIML_Macro_Project/blob/main/Brain_Tumor_Detection.ipynb)

This project classifies a brain MRI slice as glioma, meningioma, pituitary tumor or no tumor. It uses a U-Net, a network usually used for segmentation, with its output replaced by a classification layer.

It is a student project and is not meant for diagnosis.

## Results

On 1,311 test images the model reached 92.98% accuracy.

| Class | Precision | Recall | F1 | Images |
|---|---|---|---|---|
| Glioma | 0.96 | 0.94 | 0.95 | 300 |
| Meningioma | 0.96 | 0.78 | 0.86 | 306 |
| No tumor | 0.90 | 1.00 | 0.95 | 405 |
| Pituitary | 0.92 | 0.99 | 0.95 | 300 |

The test set was also used as the validation set during training, to choose which weights to keep. These scores are therefore likely higher than the model would get on unseen data.

![Confusion matrix](assets/confusion_matrix.png)

Meningioma is the hardest class. Of its 306 images, 38 were predicted as no tumor, 19 as pituitary and 11 as glioma.

![Training and validation curves](assets/training_curves.png)

## Data

The [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) by Masoud Nickparvar on Kaggle. The notebook uses 5,712 training images and 1,311 test images. The data is not included in this repository.

## Method

1. Resize each image to 128x128 grayscale and scale pixel values to [0, 1].
2. Augment the training images with rotation (up to 15 degrees), shifts and zoom, and horizontal flips.
3. Train a U-Net with four encoder and four decoder blocks, batch normalization and dropout. It has about 7.8 million parameters.
4. Train for up to 30 epochs with Adam (learning rate 0.0005, batch size 64), lowering the learning rate when the validation loss stops improving.

## How to run

The notebook was written for Google Colab with a GPU.

1. Open it with the badge above and select a GPU runtime.
2. Download the dataset from Kaggle and unzip it to `/content/archive/`, so that it contains `Training/` and `Testing/`.
3. Run all cells.

To run it elsewhere, install the packages with `pip install -r requirements.txt` and change the dataset paths near the top of the notebook. The model diagram cell also needs Graphviz.

## Files

| File | Contents |
|---|---|
| [`Brain_Tumor_Detection.ipynb`](Brain_Tumor_Detection.ipynb) | Data loading, training and evaluation |
| [`AIML_SLA_research_paper.pdf`](AIML_SLA_research_paper.pdf) | IEEE-format paper |
| [`Automated-Brain-Tumor-Classification-Using-U-Net.pdf`](Automated-Brain-Tumor-Classification-Using-U-Net.pdf) | Presentation slides |
| [`report/`](report) | LaTeX source for the paper and slides |
| [`assets/`](assets) | Figures from the notebook |

## Authors

Anish Ravi Nadar and Krish Nisar, Shah & Anchor Kutchhi Engineering College, Mumbai. Honours in AIML in Healthcare.
