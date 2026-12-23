# Cat vs Dog Classifier

A browser interface for the exported Google Teachable Machine image model. Upload an image or use a webcam to view CAT and DOG prediction scores.

## Run locally

1. Install Python 3 if needed.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000` (or `py -m http.server 8000` on Windows).
4. Open http://localhost:8000 in your browser.
5. Upload an image or start the webcam and allow camera permission.

Internet access is required to load TensorFlow.js and Teachable Machine libraries from the CDN. Webcam access requires localhost or HTTPS. Keep model.json, metadata.json and weights.bin together with index.html. For GitHub Pages, publish these files in the same directory and serve over HTTPS.

## Files
- index.html: interface and prediction logic
- model.json: model architecture and weight manifest
- weights.bin: trained model weights
- metadata.json: class labels and model metadata

The model labels are CAT and DOG. Prediction scores are not an overall accuracy measurement.
