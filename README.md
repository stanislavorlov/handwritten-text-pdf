# Handwritten Text Recognition in Scanned PDF Documents

Code for a compact CRNN recognizer and a classical page-segmentation pipeline that together read
handwritten text out of scanned PDF pages, evaluated writer-independently on IAM forms. This
repository holds the code behind the paper *"Handwritten Text Recognition in Scanned PDF
Documents with a Compact CRNN: Page Segmentation and Writer-Independent Evaluation on IAM
Forms"* (Orlov, Khlamov, Deineko, Tabakova, Frolov, Trunova).

## Layout

- `Tutorials/03_handwriting_recognition/` — the CRNN word recognizer (`model.py`, `train.py`,
  `inferenceModel.py`, `configs.py`) and its training run log (`training/`).
- `Tutorials/03_handwriting_recognition/pdf_recognition/` — the page pipeline: segmentation,
  ONNX export, inference, baselines (Kraken, Tesseract) and the IAM-forms evaluation. See its own
  [README](Tutorials/03_handwriting_recognition/pdf_recognition/README.md) for usage and results.
- `pdfhtr/` — the training/inference utilities the recognizer is built on (data providers,
  augmentors, TensorFlow and ONNX model helpers, CTC decoding and CER/WER metrics). This is a
  vendored, renamed and partly modified copy of the **MLTU** library — see Attribution below.
- `Datasets/` — IAM word and form archives used for training and evaluation.
- `Models/` — trained recognizer weights and configs, including the exported ONNX model
  (`Models/pdf_htr/`) used by the page pipeline.
- `Tests/` — unit tests for the CER/WER and edit-distance utilities the paper's metrics rely on.

## Installation

```bash
pip install -r requirements.txt
pip install -e .
```

The page pipeline has its own, narrower requirements file:
`Tutorials/03_handwriting_recognition/pdf_recognition/requirements.txt`.

## Attribution

The recognizer and training utilities in `pdfhtr/` started from **MLTU (Machine Learning
Training Utilities)** by Rokas Liuberskis (PyLessons), MIT licensed —
<https://github.com/pythonlessons/mltu>. This fork vendors a modified copy of that library,
renamed from `mltu` to `pdfhtr` for this project, and adds the PDF page-segmentation and
evaluation pipeline on top of it. The original MIT license and copyright notice are kept in
[LICENSE](LICENSE). MLTU is a dependency this work builds on, not part of the paper's own
contribution; see the paper and
[`pdf_recognition/README.md`](Tutorials/03_handwriting_recognition/pdf_recognition/README.md)
for what was added for this work.
