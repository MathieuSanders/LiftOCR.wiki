
# Getting Started with LiftOCR

Welcome to LiftOCR — a modular Python OCR framework built for flexibility, clarity, and control.

This guide walks you through installing and running LiftOCR on your machine.

---

## 1. Requirements

- Python 3.12+ (https://www.python.org/downloads/)
- Git (https://git-scm.com/downloads)
- Windows recommended (GUI ready)

Python libraries (installed automatically):
- opencv-python
- numpy
- scikit-learn
- pillow
- pyyaml
- pytest (for testing)

---

## 2. Installation

Clone the LiftOCR repository:

```
cd C:\Code\git
git clone https://github.com/MathieuSanders/LiftOCR.git
```

Navigate into the folder:

```
cd C:\Code\git\LiftOCR
```

Install required Python libraries:

```
pip install -r requirements.txt
```

---

## 3. Running from the Command Line

Basic usage:

```
python main.py --input path\to\your\image.jpg
```

Output will be saved as a text file in the output directory.

---

## 4. Running the Windows GUI

Launch the GUI:

```
python gui/app.py
```

- Select your image
- Run OCR
- View and save extracted text

---

## 5. Configuring Modules

LiftOCR uses a YAML configuration file to control which modules run the OCR pipeline.

Edit:
```
config/config.yaml
```

Example:
```
preprocessor: ocr.modules.preprocess.basic.BasicPreprocessor
segmenter: ocr.modules.segment.default.DefaultSegmenter
recognizer: ocr.modules.recognize.knn.KNNRecognizer
postprocessor: ocr.modules.postprocess.basic.BasicPostprocessor
output: ocr.modules.output.text.TextOutput
```

---

## 6. Directory Structure Overview

```
LiftOCR/
├── ocr/               Core modules
├── gui/               Windows GUI code
├── config/            Config files (YAML)
├── tests/             Unit tests
├── main.py            Command Line Runner
└── requirements.txt   Python libraries
```

---

## 7. Next Steps

Explore the Wiki for more information:

- [[Architecture Overview]]
- [[Writing Custom Modules]]
- [[Config Reference]]

Lift your words. Lift your story.

---
