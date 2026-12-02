# GradeValidator - OCR packs

This repository holds the **downloadable packs** of *GradeValidator*
(مساعد ملف الحجز والتقديرات). It contains **no source code** - only the
release assets that the application downloads on demand.

| Release | What it is | Size |
|---|---|---|
| `ocr-1.0.0` | `GradeValidatorOCR-1.0.0.zip` - the handwriting scanner (RapidOCR / ONNX Runtime) | ~112 MB |
| `tesseract-1.0.0` | `GradeValidatorTesseract-1.0.0.zip` - the optional Tesseract engine (reads Arabic names) | ~60 MB |

## How the app gets them

The application never talks to GitHub directly. It asks the license server,
which checks that the machine is activated and then streams the file:

`
app  ->  /ocr_pack          (signed manifest, activated machines only)
app  ->  /ocr_pack/download (the pack itself, SHA-256 checked locally)
`

The packs are **private**: only activated machines can download them, and
every download is verified against the SHA-256 fingerprint of the signed
manifest before a single byte is unpacked.

Everything is local afterwards: the scanning runs entirely on the teacher's
machine - no image, no name and no mark ever leaves it.