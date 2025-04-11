
# Writing Custom Modules for LiftOCR

LiftOCR is built to be extended. This guide explains how to create your own modules to customize or enhance the OCR pipeline.

Custom modules can perform any task within the pipeline stages: preprocessing, segmenting, recognizing, postprocessing, or outputting.

---

## Where to Place Your Modules

Put your custom module code in:

```
ocr/plugins/
```

Example structure:
```
ocr/plugins/my_module/
├── __init__.py
└── my_preprocessor.py
```

---

## Base Classes to Inherit

Every module must inherit from its corresponding abstract base class (ABC) found in:

```
ocr/core/module_base.py
```

### Available Base Classes:

| Base Class | Purpose |
|------------|---------|
| BasePreprocessor | Image cleaning |
| BaseSegmenter | Line & character detection |
| BaseRecognizer | Character recognition |
| BasePostprocessor | Text corrections |
| BaseOutput | Output handling |

---

## Example: Creating a Custom Preprocessor

```
from ocr.core.module_base import BasePreprocessor

class MyCoolPreprocessor(BasePreprocessor):
    def process(self, image):
        # Your custom image processing here
        # Must return the processed image
        return image
```

Save as:
```
ocr/plugins/my_module/my_preprocessor.py
```

---

## Enabling Your Module

Edit:
```
config/config.yaml
```

Point the preprocessor to your new class:

```
preprocessor: ocr.plugins.my_module.my_preprocessor.MyCoolPreprocessor
```

---

## Important Rules

- Every module class must inherit from its Base Class
- Every module must implement all required methods (defined in the Base Class)
- Module paths in YAML must use full import paths

---

## Running LiftOCR with Your Module

Command Line:
```
python main.py --input path/to/image.jpg
```

Windows GUI:
```
python gui/app.py
```

Your custom module will now be used during the OCR process.

---

## Need Ideas?

You could create modules for:
- AI-powered preprocessors
- Domain-specific recognizers
- Custom output formats (CSV, JSONL, Database)
- Specialized postprocessors for specific languages or terms

---

## Next Steps

- [[Config Reference]]
- [[Architecture Overview]]
- [[Getting Started]]
