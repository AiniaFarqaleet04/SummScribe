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
