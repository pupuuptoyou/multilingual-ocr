# multilingual-ocr

End-to-end OCR service for **English and Thai**: text detection and recognition, fast ONNX inference, a FastAPI service on Google Cloud Run, PostgreSQL prediction logging, and an active learning loop that picks the most useful images to label next.

> Status: work in progress. The roadmap below shows what is done and what is next.

## Why this project

Reading text from real-world images (receipts, signs, documents) is a common business need, and non-Latin scripts like Thai are still under-served by many OCR tools. This project covers the full lifecycle of an ML system, not just the model:

- **Model:** detect text regions, then recognise the characters
- **Speed:** small models with ONNX and quantization for fast CPU inference
- **Deployment:** a containerised API anyone can call
- **Data:** every prediction logged to a database and analysed with SQL
- **Improvement:** active learning to reduce labelling effort

## Architecture

```
Image ──► Text detection (YOLO) ──► Text recognition (OCR model) ──► JSON result
                                          │
                     FastAPI service (Docker, Cloud Run)
                                          │
                 PostgreSQL: predictions, confidence, latency
                                          │
         SQL analytics + dashboard ──► low-confidence samples ──► labelling ──► retrain
```

## Roadmap

- [ ] 1. Dataset: collect and explore English and Thai text images
- [ ] 2. Baseline: text detection + recognition, evaluated with character error rate (CER)
- [ ] 3. Augmentation: blur, noise, rotation and lighting for robustness
- [ ] 4. Speed: export to ONNX, quantize, benchmark CPU latency
- [ ] 5. API: FastAPI service in Docker
- [ ] 6. Deploy: Google Cloud Run
- [ ] 7. Logging: store predictions, confidence and latency in PostgreSQL
- [ ] 8. Analytics: SQL queries and a dashboard for accuracy, latency and low-confidence cases
- [ ] 9. Active learning: label the least confident samples, retrain, compare against random sampling

## Results

| Version | CER (English) | CER (Thai) | CPU latency | Model size |
| --- | --- | --- | --- | --- |
| Baseline | TBD | TBD | TBD | TBD |
| ONNX + quantized | TBD | TBD | TBD | TBD |
| + Active learning | TBD | TBD | TBD | TBD |

## Tech stack

Python · PyTorch · YOLO · ONNX Runtime · FastAPI · Docker · Google Cloud Run · PostgreSQL · SQL

## Author

Nitchanan Sutthisopaarporn
