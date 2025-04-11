
# LiftOCR Architecture Overview

LiftOCR is designed from the ground up to be modular, clean, and easy to extend. This page explains how the system is structured and how each part interacts.

---

## Core Design Principles

- Modular by Design
- Easy to Extend with Custom Modules
- Clear and Consistent Pipeline Flow
- Supports both CLI and GUI usage
- Configuration-driven (YAML)

---

## High-Level Pipeline Flow

```
Input Image → Preprocess → Segment → Recognize → Postprocess → Output
```

Each of these stages is handled by a dedicated module.

---

## Directory Structure

```
LiftOCR/
├── ocr/               Core OCR logic
│   ├── core/          Pipeline, Base Classes (ABC)
│   ├── modules/       Official LiftOCR modules
│   └── plugins/       User-created custom modules
│
├── gui/               Tkinter Windows GUI
├── config/            Configuration files (.yaml)
├── tests/             Unit tests for every module
├── main.py            Entry point for CLI and GUI
├── requirements.txt   Python dependencies
└── setup.py           Installation file
```

---

## Module Responsibilities

| Module | Purpose |
|--------|---------|
| Preprocessor | Clean and prepare the image |
| Segmenter | Split image into lines, words, and characters |
| Recognizer | Identify each character (ML or template) |
| Postprocessor | Correct errors, spellcheck, formatting |
| Output | Save or display the final result |

All modules inherit from abstract base classes defined in:
```
ocr/core/module_base.py
```

---

## Configurable Pipeline

Module selection happens in:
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

Change these paths to swap in your own modules.

---

## Plugin Architecture

Create your own modules in:
```
ocr/plugins/
```

LiftOCR will load them automatically if configured in the YAML.

See: [[Writing Custom Modules]] for details.

---

## Running LiftOCR

Command Line:
```
python main.py --input path/to/image.jpg
```

Windows GUI:
```
python gui/app.py
```

---

## Next Steps

- [[Writing Custom Modules]]
- [[Config Reference]]
- [[Getting Started]]
