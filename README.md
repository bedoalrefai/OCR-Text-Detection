# OCR Text Detection and Engine Comparison

## Overview

This project extracts **written text from images** and compares three OCR (Optical Character Recognition) engines:

- **Tesseract** through Pytesseract
- **EasyOCR**
- **AWS Textract**

It is an image-to-text project, not speech recognition or speech-to-text.

## How It Works

1. Load the image dataset.
2. Send each image to Tesseract, EasyOCR, and AWS Textract.
3. Normalize the extracted text by converting it to lowercase and cleaning punctuation and extra whitespace.
4. Use the image filename (without its extension) as the expected text, with underscores replaced by spaces, when the dataset follows that naming convention.
5. Compare each OCR result with the expected text using Jaccard similarity.
6. Calculate and print the average score for each engine.

## Technologies

- Python
- Pillow
- Pytesseract / Tesseract OCR
- EasyOCR
- AWS Textract
- Boto3

## Concepts Practiced

- Optical Character Recognition (OCR)
- Text extraction from images
- Text normalization and preprocessing
- Ground-truth text
- Jaccard similarity
- Comparing machine-learning and cloud OCR services

## Python Requirements

```bash
pip install pillow pytesseract easyocr boto3
```

Additional setup is required:

- **Tesseract:** Install the Tesseract OCR application separately and make sure Pytesseract can locate its executable.
- **AWS Textract:** Configure AWS credentials, permissions, and a supported region. AWS service usage may incur charges; check your AWS account settings before running requests.
- **EasyOCR:** The first run may download model files. It can run on CPU; a compatible GPU can improve performance when available.

## Dataset

The notebook expects images under:

```text
/content/data/
```

For the sample dataset used with this project, the expected text is derived from each image filename. For example:

```text
the_quick_brown_fox_jumps_over_the_lazy_dog.png
```

is interpreted as:

```text
The quick brown fox jumps over the lazy dog
```

Make sure your dataset follows this filename convention if you use the filename as ground truth. If your dataset stores labels in a CSV or another annotation file, update the ground-truth loading code accordingly.

## Run in Google Colab

1. Open the notebook in Google Colab.
2. Run the setup and dependency-installation cells.
3. Upload or mount the dataset and make sure the images are extracted into `/content/data/`.
4. Run the OCR text-detection functions.
5. Run the performance-comparison cell.

## Evaluation

The project uses **Jaccard similarity** over sets of words:

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

A score closer to `1.0` indicates greater word-set overlap between the expected text and the OCR output. This is a simple comparison metric: it does not measure word order, and it is not a complete character-level OCR accuracy metric. Results depend on the dataset and its ground-truth labels.

## Troubleshooting

- **Dataset not found:** Confirm that images have been extracted into `/content/data/` and that the folder contains image files.
- **EasyOCR input error:** Pass the image path as a string to `reader.readtext()`, for example `reader.readtext(str(image_path), detail=0)`.
- **Tesseract executable error:** Install Tesseract OCR separately and configure its executable path if necessary.
- **AWS credentials error:** Configure AWS credentials and verify that Textract is enabled for the selected region.
- **PyTorch `pin_memory` warning:** This is normally a warning that no accelerator is available. EasyOCR can still run on CPU.

## Results

The notebook prints the number of processed images and the average Jaccard similarity for each OCR engine. Compare scores only when the engines were evaluated on the same images; if an engine fails on some images, report its evaluated image count as well.
