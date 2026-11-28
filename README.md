---
title: OmniSense
emoji: 🎞️
colorFrom: pink
colorTo: red
sdk: streamlit
python_version: "3.10"
app_file: app.py
pinned: false
---
 
# OmniSense: Video Question Answering
 
A transformer-based system that **watches** a video, **listens** to its audio and **answers a question about it**, with an evidence timestamp.
 
**Live app:** _paste your deployment link here_
 
## How it works
 
1. **Extract audio** from the uploaded video with ffmpeg.
2. **Transcribe** the audio with Whisper (base).
3. **Answer** the question with Qwen2-VL-2B-Instruct, using the video frames plus the transcript in a grounded prompt.
4. **Locate evidence**: the Whisper segment that best matches the question gives the evidence timestamp.
## Dataset and evaluation
 
- **Dataset:** QIVD (`Qualcomm-AI-Research/QIVD`), 2,900 questions; 2,856 have a short answer and were scored.
- **Method:** pre-trained transformers, zero-shot (no fine-tuning).
- **Split:** 80/20 train-test, seed 42 (571 test questions).
- **Metrics:** Exact Match, Contains Match, Token F1, ROUGE-L, average time per answer.
| Model (571 test rows) | Exact Match | Contains | Token F1 | ROUGE-L | Time (s) |
|---|---|---|---|---|---|
| Qwen2-VL baseline | 0.000 | 0.401 | 0.100 | 0.103 | 1.029 |
| **Qwen2-VL enhanced** | **0.420** | **0.504** | **0.479** | **0.472** | 0.680 |
| SmolVLM2-500M (same prompt) | 0.336 | 0.396 | 0.382 | 0.386 | **0.520** |
 
"Enhanced" combines a grounded short-answer prompt, the Whisper transcript and 2 fps frame sampling. Evidence timestamps were found for 2,855 of 2,856 clips, with a mean absolute error of 1.08 s.
 
## Files
 
| File | Purpose |
|---|---|
| `app.py` | Streamlit web app |
| `.streamlit/config.toml` | Theme and upload settings |
| `requirements.txt` | Python packages (full, with GPU libraries) |
| `packages.txt` | System packages (ffmpeg) |
| `omnisense_model_comparison.csv` | Model comparison table |
| `omnisense_results_with_split.csv` | Per-question predictions |
 
## Run it yourself
 
```bash
pip install -r requirements.txt
streamlit run app.py
```
 
Live inference needs a GPU. On a CPU-only machine set `OMNISENSE_FORCE_CPU=1` to allow slow CPU runs.
 
## Limitations
 
- A 2B model is weak at counting and fine detail.
- Works best on short clips (under about 30 seconds).
- Short-answer ground truths in QIVD do not always match the question form, so strict Exact Match under-rates correct answers.
 