
# LiftOCR Config Reference

This page explains every available option in LiftOCR's configuration file and how to use them.

LiftOCR uses a YAML-based configuration file to control which modules are used in the OCR pipeline.

---

## Location of Config File

```
config/config.yaml
```

---

## Example Config File

```
preprocessor: ocr.modules.preprocess.basic.BasicPreprocessor
segmenter: ocr.modules.segment.default.DefaultSegmenter
recognizer: ocr.modules.recognize.knn.KNNRecognizer
postprocessor: ocr.modules.postprocess.basic.BasicPostprocessor
output: ocr.modules.output.text.TextOutput
```

---

## Configuration Keys

| Key | Description | Example Value |
|-----|-------------|----------------|
| preprocessor | Which preprocessor class to use | ocr.modules.preprocess.basic.BasicPreprocessor |
| segmenter | Which segmenter class to use | ocr.modules.segment.default.DefaultSegmenter |
| recognizer | Which recognizer class to use | ocr.modules.recognize.knn.KNNRecognizer |
| postprocessor | Which postprocessor class to use | ocr.modules.postprocess.basic.BasicPostprocessor |
| output | Which output class to use | ocr.modules.output.text.TextOutput |

---

## How To Use

1. Find the class you want to use (built-in or your own)
2. Use the full Python import path in `config.yaml`
3. Save and run LiftOCR

---

## Built-In Modules

| Stage | Available Options |
|-------|------------------|
| Preprocessor | BasicPreprocessor |
| Segmenter | DefaultSegmenter |
| Recognizer | KNNRecognizer, TemplateRecognizer |
| Postprocessor | BasicPostprocessor |
| Output | TextOutput, JSONOutput |

---

## Using Custom Modules

If you've written a custom module (see [[Writing Custom Modules]]), add its full path.

Example:
```
preprocessor: ocr.plugins.my_module.my_preprocessor.MyCoolPreprocessor
```

---

## Running With Config

Command Line:
```
python main.py --input path/to/image.jpg
```

GUI:
```
python gui/app.py
```

LiftOCR automatically loads modules based on `config.yaml`.

---

## Next Steps

- [[Writing Custom Modules]]
- [[Architecture Overview]]
- [[Getting Started]]
