# Welcome to LiftOCR  
*Recover the story. Lift the words.*

## What is LiftOCR?

LiftOCR is a modular, Python-based OCR (Optical Character Recognition) framework designed to extract text from images and scanned documents.

Built for:
- Writers
- Researchers
- Developers
- Hobbyists
- Anyone wanting full control over their OCR pipeline.

### Features:
- Extract text from scanned images
- Customize every step of the OCR process
- Extend or replace any module with your own logic
- Run via Command Line *or* Windows GUI

---

## Why Was LiftOCR Created?

This project was born out of a personal need:
> *"LiftOCR began because I once helped a stranger in medical distress at an airport — not for recognition, just because it was the right thing to do. That moment turned into an autobiographical story published in a literary journal. Years later, without a digital copy, I built LiftOCR to recover those words — and to help others recover theirs."*

Most OCR tools are:
- Black-box
- Hard to customize
- Overkill for personal projects
- Or locked behind commercial licenses

LiftOCR is:
- Open
- Clean
- Modular
- Yours to shape.

---

## Quick Start

1. Clone the repository  
2. Install requirements:

```
pip install -r requirements.txt
```

3. Run from the command line:

```
python main.py --input path/to/image.jpg
```

Or use the Windows GUI:

```
python gui/app.py
```

---

## Architecture Overview

OCR Pipeline:
```
Preprocess → Segment → Recognize → Postprocess → Output
```

Each step is modular. Swap modules in `config/config.yaml` to change behavior.

---

## Project Management

All planning and development activity is tracked in the GitHub Project board:

[LiftOCR Development Roadmap](https://github.com/MathieuSanders/LiftOCR/projects)

This public project board tracks:

- Features
- Architecture decisions
- Active module development
- Testing and documentation goals

It reflects the same discipline used in professional software teams.

---

## Documentation & Resources

| Resource | Link |
|----------|------|
| Repository | https://github.com/MathieuSanders/LiftOCR |
| Wiki Documentation | https://github.com/MathieuSanders/LiftOCR/wiki |
| Project Board | https://github.com/MathieuSanders/LiftOCR/projects |
| User Guide | Coming Soon |
| Developer Guide | Coming Soon |
| API Reference | Coming Soon |
| Contributing | Coming Soon |

---

## The Vision

LiftOCR isn't just a tool — it's a platform.

Your stories, notes, and words should never be locked away or lost.

LiftOCR helps bring them back.

---

## Ready to Lift Words?

Stay tuned for more docs coming soon!