# SummScribe
This AI tool takes a recording of a lecture or meeting, turns that speech into a written transcript, then produces a short summary. You upload an audio file in a simple web app and get back both. Our team uses Whisper (openai/whisper-small) for speech to text, and BART (facebook/bart-large-cnn) to summarize the transcript, even for long recordings.

- **Speech to text:** Whisper (`openai/whisper-small`)
- **Summarization:** BART (`facebook/bart-large-cnn`)
- **App:** Gradio, running in Google Colab on a T4 GPU

> Application Running: <img width="350" height="200" alt="Screenshot 2026-12-05 230715" src="https://github.com/user-attachments/assets/f8fb4c86-f375-46cd-851d-2ff84ab0274b" />


## Instructions to run Application
> Link to the Google Colab: https://colab.research.google.com/drive/1VDiIfP37ie4OSFexwX_tAjtGrdwzFEBT?usp=sharing

1. Run the cells from top to bottom:
2. Run the final Gradio cell and open the public gradio.live link it prints.
3. In the web app, upload an audio file and read the transcript and summary.

*The Gradio share link is temporary and works only while the Colab cell is running.*

## Design of the neural network and software components
<img width="1512" height="982" alt="Screenshot 2026-12-06 at 8 07 00 PM" src="https://github.com/user-attachments/assets/fe7409af-6511-48e7-8326-6340d7cd5b92" />

1. **Audio input.** The user uploads or records English audio in Gradio. Gradio passes the audio file path to the Python function `sc_process_audio`. FFmpeg decodes and resamples the recording to a 16 kHz mono waveform.
2. **Transcription.** The Whisper processor converts the waveform into a log-Mel feature tensor. Whisper Small generates token IDs, which the processor decodes into transcript text. For audio over 30 seconds, Whisper uses timestamp-based decoding.
3. **Summarization.** The BART tokenizer converts the transcript into a tensor of token IDs. BART Large CNN generates summary token IDs, which the tokenizer decodes into summary text. If the transcript exceeds 384 tokens, the pipeline summarizes it in chunks and then summarizes the combined chunk summaries.
4. **Output.** `sc_process_audio` returns the transcript and summary as two strings, which Gradio displays side by side. If the audio cannot be decoded or the transcript is empty, the app displays a message and stops before summarization.
