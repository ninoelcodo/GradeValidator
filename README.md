# GradeValidator - OCR packs

This repository holds the **downloadable packs** of *GradeValidator*
(مساعد ملف الحجز والتقديرات). It contains **no source code** - only the
release assets that the application downloads on demand.

| Release | What it is | Size |
|---|---|---|
| `ocr-1.0.0` | `GradeValidatorOCR-1.0.0.zip` - the handwriting scanner (RapidOCR / ONNX Runtime) | ~112 MB |
| `tesseract-1.0.0` | `GradeValidatorTesseract-1.0.0.zip` - the optional Tesseract engine (reads Arabic names) | ~60 MB |

## How the app gets them

The application knows the download links itself - there is no server and no
account in between:

```
app  ->  https://github.com/ninoelcodo/GradeValidator/releases/download/...zip
```

The link is built into the app (`ocr_pack.py` / `tesseract_pack.py`), so the
download works the same way as in the *sell books* app. Every download is
checked against the SHA-256 fingerprint of the manifest before a single byte
is unpacked.

Everything is local afterwards: the scanning runs entirely on the teacher's
machine - no image, no name and no mark ever leaves it.

## Notes

- The **OCR pack** is required for the scan feature. It is downloaded once
  (about 112 MB) and then works completely offline.
- The **Tesseract pack** is optional. It is only needed by teachers who want
  the Tesseract engine (it reads Arabic names); most machines already have
  Tesseract installed.
