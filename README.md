# SummScribe
This AI tool takes a recording of a lecture or meeting, turns that speech into a written transcript, then produces a short summary. You upload an audio file in a simple web app and get back both. Our team uses Whisper (openai/whisper-small) for speech to text, and BART (facebook/bart-large-cnn) to summarize the transcript, even for long recordings.
