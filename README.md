# ClipAsk: Summary & Chat for YouTube

A Chrome side-panel extension that summarises a YouTube video and lets you ask questions about it using Retrieval-Augmented Generation (RAG).

## Features
- Summary first, then chat
- Embeddings run in the browser, with no embedding API key
- Answers come from the 2 most relevant transcript chunks
- "How this was answered" shows the question vector, chunks and similarity scores
- Per-video cache for summaries, chats and embeddings
- Keyword search fallback if embeddings fail

## How it works
1. Reads the video's captions
2. Splits them into 150-word chunks with 25 words of overlap
3. Embeds each chunk with all-MiniLM-L6-v2 (Transformers.js, Web Worker)
4. Picks the top 2 chunks for a question by cosine similarity
5. Sends those chunks to Groq to generate the answer

## Tech stack
JavaScript · Chrome Manifest V3 · Transformers.js · Groq SDK · IndexedDB · esbuild

## Setup
    npm install --ignore-scripts
    npm run build

1. Open `chrome://extensions` and turn on Developer mode
2. Click **Load unpacked** and select the `dist` folder
3. Open a YouTube video and click the extension icon
4. Add your free Groq API key from console.groq.com

## Limitations
- Needs videos with captions; works best in English
- Each question is answered independently
- Long videos are summarised from sampled sections

## Disclaimer
Independent project, not affiliated with Google or YouTube.
