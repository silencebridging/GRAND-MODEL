# Bridging Silence — Tanzanian Sign Language ↔ Swahili Real‑time Platform

## Project overview

Bridging Silence is a research & engineering platform that converts Tanzanian Sign Language (TSL) into spoken Swahili and conversely converts Swahili speech/text into sign output — with the goal of enabling near-real-time, bidirectional communication between signing and speaking communities.

Key goals

- Real-time sign-to-speech: capture signer video, extract hand/face/body landmarks, recognize the signed words/phrases, and synthesize Swahili speech.
- Real-time speech-to-sign: transcribe spoken Swahili, map words/phrases to sign units, and render sign output (video or avatar) for the viewer.
- Build an open, well-labeled dataset of Tanzanian sign-language vocabulary with aligned Swahili gloss/meanings to train recognition and generation models.

## Main components

- Data: videos recorded and organized under `DATA/RAW VIDEOS/` (letters, cropped, words). Final labeled dataset lives in `DATA/RAW VIDEOS/WORDS/` with `metadata.csv` describing filename, label, and meaning.
- Preprocessing:
  - Sorting utility: `sorting.ipynb` (scan and sort raw files into `LETTERS/`).
  - Cropping pipeline: `ffmpeg` batch commands used to crop fixed borders and produce `CROPPED/` (intermediate).
  - Labeling script: moves cropped files into `WORDS/<LABEL>/sample_###.mp4` and generates `metadata.csv`.
- Model pipeline (research scope):
  - Landmark extraction: e.g. MediaPipe, OpenPose to extract hands/face/body keypoints.
  - Recognition model: sequence model (CNN+LSTM/Transformer) mapping keypoint sequences or video frames to sign labels (word-level / phrase-level).
  - Language model & post-processing: map predicted labels to Swahili text, handle disambiguation and grammar.
  - TTS: convert Swahili text to spoken audio (e.g. open-source TTS or cloud TTS engines).
  - Sign generation (speech-to-sign): map transcribed text sequences to sign units and render video/animation.

## Dataset and metadata

- Layout:
  - `DATA/RAW VIDEOS/LETTERS/` — original raw files organized by starting letter.
  - `DATA/RAW VIDEOS/CROPPED/` — intermediate, cropped videos.
  - `DATA/RAW VIDEOS/WORDS/` — final per-label folders with `sample_XXX.mp4` files.
  - `DATA/RAW VIDEOS/WORDS/metadata.csv` — CSV with columns: `filename,label,meaning`.

- Labeling convention: the dataset labelling used the text before the first ` - ` in filenames as the label; label strings were normalized to uppercase with non-alphanumeric characters replaced by underscores. Meanings are taken from the text after ` - `.

## Quickstart (developer)

1) Install prerequisites (Ubuntu/Debian):

   sudo apt update && sudo apt install -y ffmpeg python3 python3-venv python3-pip git

2) Crop videos (example single file):

   ffmpeg -i "/path/to/input.mp4" -vf "crop=iw-790:ih:100:0" -c:v libx264 -preset fast -crf 18 -c:a copy "/path/to/output.mp4"

3) Batch crop (safe for spaces):

   See the `README` batch example or run the supplied cropping script (if added).

4) Generate labeled dataset and metadata:

   A Python script was used to move files from `CROPPED/` into `WORDS/` and create `metadata.csv`. If you want a reproducible script added to the repo, I can add a `scripts/label_dataset.py` that recreates this step and optionally includes extra fields (duration, fps, sha256, original_filename).

## Development & training notes

- Data quality: ensure consistent framing and signer centering. Cropping is a simple heuristic; consider automated deskew and stabilization if variability is high.
- Augmentation: temporal cropping, horizontal flip (careful for sign handedness), brightness/contrast jitter, and mixup for robustness.
- Evaluation: split dataset by signer to avoid identity leakage. Track per-class recall/precision and confusion matrices.

## Real-time considerations

- Use lightweight landmark extractors (MediaPipe Hands/Face/BlazePose) for low-latency keypoint extraction.
- Perform frame buffering + sliding-window inference with a small sequence model for streaming recognition.
- TTS: choose a low-latency Swahili TTS or edge TTS model; pre-generate frequent phrases when possible.
- For speech-to-sign, prioritize clarity over fluidity if using pre-recorded videos; for avatar solutions investigate mocap-driven rendering.

## License & ethics

- License: specify an appropriate license for data and code (e.g., CC BY-SA for dataset, Apache-2.0 for code) — I can add LICENSE files.
- Privacy & consent: ensure all recorded participants gave informed consent for data collection and sharing. Remove or anonymize any personal information.

## Next steps I can help with

- Add reproducible scripts: `scripts/crop_videos.sh`, `scripts/label_dataset.py`, `scripts/compute_metadata_extras.py` (duration, checksum).
- Add a small demo app (Flask/Streamlit) showing sign-to-text and text-to-sign pipeline using a few test clips.
- Add license and contributor guidance.

If you want, I will update the repository now with: (1) a reusable labeling script that includes `original_filename`, `duration` and `sha256` in `metadata.csv`, and (2) a `scripts/` folder with the crop/label utilities. Tell me which optional metadata fields you prefer and I will commit them.
